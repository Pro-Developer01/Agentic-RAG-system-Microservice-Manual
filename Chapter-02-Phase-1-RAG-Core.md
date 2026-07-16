# Chapter 2 — Phase 1: RAG Core

> **Goal:** is chapter ke end mein aapke paas ek **deployable** system hoga — document upload karo → background mein async ingest ho (chunk → embed → Qdrant mein store) → phir sawaal pooche → **cited** answer mile. Yahi wo milestone hai jiske baad aap job applications start kar sakte ho.
>
> **Stack jo aaj khada hoga:** NestJS gateway · RabbitMQ · Python worker · Qdrant · Postgres (job status). LangGraph/agent **abhi nahi** — wo Chapter 3 (Phase 2) mein.

---

## 2.1 Phase 1 ka scope — kya banega, kya jaan-boojh ke chhodenge

| ✅ Phase 1 mein hai | ❌ Phase 1 mein NAHI (baad mein) |
|---|---|
| File upload → async ingestion (RabbitMQ) | LangGraph agent loop (Phase 2) |
| Chunking (LlamaIndex) + embeddings | Query routing RAG vs web search (Phase 2) |
| Qdrant mein vectors store | Token optimization / caching (Phase 2) |
| Basic RAG query + **citations** | MCP tools, Ragas/Langfuse (Phase 3) |
| Job status tracking (Postgres) | Docker/K8s, full containerization (Phase 4) |
| Clean Node↔Python contract over queue | Live token streaming / WebSocket (Phase 2) |

> **Kyun itna kam?** "Deployable in Week 1–2" tabhi hoga jab scope tight rahe. Pehle ek patli, working **vertical slice** — upload se answer tak — phir har phase use mota karega. Ye discipline interview mein bhi achi lagti hai: *"main ne ek thin working core pehle ship kiya, phir layer-by-layer build kiya."*

---

## 2.2 RAG kya hai — 2-minute mental model (interview-ready)

**RAG = Retrieval-Augmented Generation.** LLM ka apna knowledge fixed aur stale hota hai, aur aapki company ke private docs to usme hote hi nahi. RAG isse fix karta hai:

> Pehle sawaal se related **relevant text dhoondo** (retrieval), phir LLM ko *wahi context* dekar answer **generate** karao.

Teen step (yaad rakho, ye poora chapter inhi teen pe khada hai):

1. **Index (ingestion):** document ko chhote **chunks** mein todo → har chunk ka **embedding** (vector) banao → Qdrant mein store.
2. **Retrieve:** sawaal ka bhi embedding banao → Qdrant mein **similar** chunks dhoondo (vector search).
3. **Generate:** retrieved chunks + sawaal → LLM → answer **+ citations**.

**Fayde (interview mein bolo):** private/up-to-date data use hota hai, hallucination kam hota hai kyunki answer grounded hai, aur **citations** possible hote hain (answer kis source se aaya, dikha sakte ho).

---

## 2.3 Phase 1 ka data flow (sirf aaj wale boxes)

```
INGESTION (async):
  Dashboard/curl ──upload──> NestJS gateway
        │ 1) file save (shared uploads dir)
        │ 2) Postgres mein job row banao (status=processing)
        │ 3) RabbitMQ "ingestion" queue mein job daalo
        └─> turant return {jobId, status: processing}

  Python worker ──consume──> ingestion job
        chunk → embed → Qdrant upsert → Postgres status=done

QUERY (sync REST):
  curl ──question──> NestJS gateway ──proxy──> Python worker /query
        embed question → Qdrant search top-k → prompt + LLM → {answer, citations}
```

> Dhyaan do: **ingestion async** hai (bhaari, queue se), par **query synchronous** hai (REST). Ye Chapter 1 wale "REST quick calls ke liye, queue heavy async ke liye" rule ka direct application hai. Streaming Phase 2 mein add karenge.

---

## 2.4 Repo structure (Phase 1 ke files)

Chapter 1 wale skeleton ke andar aaj ye files banenge:

```
agentic-doc-intelligence/
├── infra/
│   ├── compose/docker-compose.yml      # rabbitmq + qdrant + postgres
│   └── db/init.sql                     # jobs table
├── apps/
│   ├── gateway/   (NestJS — Node/TS)
│   │   └── src/
│   │       ├── queue/queue.service.ts
│   │       ├── jobs/jobs.service.ts
│   │       ├── documents/documents.controller.ts
│   │       ├── query/query.controller.ts
│   │       └── app.module.ts
│   └── worker/    (Python)
│       └── worker/
│           ├── __init__.py
│           ├── config.py
│           ├── chunking.py
│           ├── embeddings.py
│           ├── vectorstore.py
│           ├── llm.py
│           ├── db.py
│           ├── ingest.py
│           ├── consumer.py      # RabbitMQ consumer (ingestion)
│           └── api.py           # FastAPI (query)
└── data/uploads/                # gateway yahan file likhega, worker yahan se padhega
```

**Dev model (Phase 1):** sirf **infra (rabbitmq/qdrant/postgres) docker-compose mein** chalega; gateway aur worker abhi **host pe** chalenge (fast dev loop). Sab kuch containerize karna Phase 4 ka kaam hai.

---

## 2.5 Step 1 — Infra up karo (docker-compose)

`infra/compose/docker-compose.yml`:

```yaml
services:
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"     # AMQP (app connect karega)
      - "15672:15672"   # management UI (browser: localhost:15672, guest/guest)
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq

  qdrant:
    image: qdrant/qdrant
    ports:
      - "6333:6333"     # REST + dashboard: localhost:6333/dashboard
    volumes:
      - qdrant_data:/qdrant/storage

  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: docs
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ../db/init.sql:/docker-entrypoint-initdb.d/init.sql   # first boot pe run hota hai

volumes:
  rabbitmq_data:
  qdrant_data:
  postgres_data:
```

`infra/db/init.sql`:

```sql
-- gen_random_uuid() Postgres 13+ mein core mein available hai
CREATE TABLE IF NOT EXISTS jobs (
  id          UUID PRIMARY KEY,
  document_id UUID NOT NULL,
  filename    TEXT,
  status      TEXT NOT NULL DEFAULT 'processing',  -- processing | done | failed
  error       TEXT,
  created_at  TIMESTAMPTZ DEFAULT now(),
  updated_at  TIMESTAMPTZ DEFAULT now()
);
```

Chala do:

```bash
cd infra/compose
docker compose up -d
# check: docker compose ps
# RabbitMQ UI  -> http://localhost:15672  (guest / guest)
# Qdrant UI    -> http://localhost:6333/dashboard
```

> **Kyun ye teen alag containers?** Yahi aapka **stateful tier** hai (Chapter 1 ka StatefulSet wala part). Abhi compose mein, Phase 4 mein ye exact teen Kubernetes StatefulSets ban jaayenge — **+ PVC** ke saath, taaki data restart pe bache. Volumes (`rabbitmq_data` etc.) abhi wahi kaam local pe kar rahe hain.

---

## 2.6 Step 2 — Python worker ka core (chunk, embed, store)

Pehle setup:

```bash
cd apps/worker
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

`apps/worker/requirements.txt`:

```
fastapi
uvicorn[standard]
pika
qdrant-client
openai
psycopg2-binary
llama-index-core
llama-index-readers-file
pandas
openpyxl
pydantic
python-dotenv
```

```bash
pip install -r requirements.txt
```

`apps/worker/.env`:

```bash
QDRANT_URL=http://localhost:6333
RABBITMQ_URL=amqp://guest:guest@localhost:5672/
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/docs
LLM_API_KEY=sk-...your-key...
LLM_BASE_URL=https://api.openai.com/v1   # koi bhi OpenAI-compatible endpoint chalega
EMBED_MODEL=text-embedding-3-small        # 1536 dims
CHAT_MODEL=gpt-4o-mini                     # example — apne provider ka current chhota model daalo
EMBED_DIM=1536
```

> **Kyun OpenAI-compatible `base_url`?** Hum kisi ek vendor se shaadi nahi kar rahe. `OpenAI(base_url=...)` interface ko bahut providers expose karte hain, to LLM/embedding provider badalna sirf 2 env vars ki baat reh jaati hai. Ye **vendor lock-in avoid** karta hai — ek mature design choice, interview mein bolne layak.

### `config.py` — saari settings ek jagah

```python
import os
from dataclasses import dataclass
from dotenv import load_dotenv

load_dotenv()

@dataclass
class Settings:
    qdrant_url:   str = os.getenv("QDRANT_URL", "http://localhost:6333")
    rabbitmq_url: str = os.getenv("RABBITMQ_URL", "amqp://guest:guest@localhost:5672/")
    database_url: str = os.getenv("DATABASE_URL", "postgresql://postgres:postgres@localhost:5432/docs")
    llm_api_key:  str = os.getenv("LLM_API_KEY", "")
    llm_base_url: str = os.getenv("LLM_BASE_URL", "https://api.openai.com/v1")
    embed_model:  str = os.getenv("EMBED_MODEL", "text-embedding-3-small")
    chat_model:   str = os.getenv("CHAT_MODEL", "gpt-4o-mini")
    embed_dim:    int = int(os.getenv("EMBED_DIM", "1536"))

settings = Settings()
```

### `chunking.py` — document load + chunk (LlamaIndex)

```python
from llama_index.core import SimpleDirectoryReader
from llama_index.core.node_parser import SentenceSplitter

# chunk_size = ek chunk mein approx kitne tokens; overlap = lage hue chunks ka shared hissa
splitter = SentenceSplitter(chunk_size=512, chunk_overlap=64)

def load_and_chunk(file_path: str):
    # SimpleDirectoryReader extension dekh ke sahi reader chunta hai (pdf/csv/xlsx/txt...)
    docs = SimpleDirectoryReader(input_files=[file_path]).load_data()
    nodes = splitter.get_nodes_from_documents(docs)
    return nodes   # har node: node.get_content(), node.metadata
```

> **Kyun chunking, aur kyun overlap?** Pura 200-page doc ek saath na LLM ke context mein aata, na retrieval precise rehta. Chote chunks = sharp retrieval. **Overlap (64)** isliye taaki ek important sentence do chunks ke *border* pe na kat jaaye — context continue rahe. `chunk_size`/`overlap` tune karne layak hain; ye Chapter 3 ke eval harness se data-driven ho jaayega.
>
> **PDF/CSV** to `llama-index-readers-file` ke saath out-of-the-box chalte hain; **Excel** ke liye `pandas` + `openpyxl` (requirements mein already add hain).

### `embeddings.py` — text → vector

```python
from openai import OpenAI
from .config import settings

_client = OpenAI(api_key=settings.llm_api_key, base_url=settings.llm_base_url)

def embed_texts(texts: list[str]) -> list[list[float]]:
    # batch mein bhejo — har chunk ke liye alag call mehnga aur slow hai
    resp = _client.embeddings.create(model=settings.embed_model, input=texts)
    return [d.embedding for d in resp.data]

def embed_query(text: str) -> list[float]:
    return embed_texts([text])[0]
```

> **Kyun embeddings?** Text ko numbers (vector) mein badalte hain jahan *similar meaning = paas-paas vectors*. "invoice ka total" aur "amount payable" alag shabd hain par meaning paas — embeddings yahi pakadte hain, plain keyword match nahi kar sakta. **Batching** isliye ki API calls kam ho (cost + speed).

### `vectorstore.py` — Qdrant (store + search)

```python
from qdrant_client import QdrantClient, models
from .config import settings

client = QdrantClient(url=settings.qdrant_url)
COLLECTION = "documents"

def ensure_collection():
    existing = [c.name for c in client.get_collections().collections]
    if COLLECTION not in existing:
        client.create_collection(
            collection_name=COLLECTION,
            vectors_config=models.VectorParams(
                size=settings.embed_dim,
                distance=models.Distance.COSINE,   # text embeddings ke liye standard
            ),
        )

def upsert_chunks(points: list[models.PointStruct]):
    client.upsert(collection_name=COLLECTION, points=points)

def search(query_vector, top_k: int, document_id: str | None = None):
    query_filter = None
    if document_id:
        # ek hi document ke andar dhoondhna ho to filter
        query_filter = models.Filter(must=[
            models.FieldCondition(key="document_id",
                                  match=models.MatchValue(value=document_id))
        ])
    res = client.query_points(            # NOTE: naya API. purana .search() legacy hai
        collection_name=COLLECTION,
        query=query_vector,
        limit=top_k,
        query_filter=query_filter,
        with_payload=True,
    )
    return res.points   # list[ScoredPoint] -> .id, .score, .payload
```

> **`query_points` vs `search`:** Qdrant ke naye client mein `query_points` recommended hai; `search` ab legacy hai. Result `res.points` mein aata hai, har point ka `.payload` aur `.score`.
> **Cosine distance kyun?** Text embeddings normalized direction-based hote hain, to cosine similarity inke liye natural fit hai (magnitude nahi, *angle/meaning* matter karta hai).

### `db.py` — job status update

```python
import psycopg2
from .config import settings

def update_job(job_id: str, status: str, error: str | None = None):
    with psycopg2.connect(settings.database_url) as conn:
        with conn.cursor() as cur:
            cur.execute(
                "UPDATE jobs SET status=%s, error=%s, updated_at=now() WHERE id=%s",
                (status, error, job_id),
            )
        conn.commit()
```

---

## 2.7 Step 3 — Ingestion logic + RabbitMQ consumer

### `ingest.py` — ek document process karna

```python
import uuid
from qdrant_client import models
from .chunking import load_and_chunk
from .embeddings import embed_texts
from .vectorstore import ensure_collection, upsert_chunks
from .db import update_job

def process_document(job: dict):
    job_id      = job["jobId"]
    document_id = job["documentId"]
    file_path   = job["filePath"]
    filename    = job.get("filename", "")

    try:
        ensure_collection()
        nodes  = load_and_chunk(file_path)
        texts  = [n.get_content() for n in nodes]
        vectors = embed_texts(texts)

        points = [
            models.PointStruct(
                id=str(uuid.uuid4()),
                vector=vec,
                payload={
                    "document_id": document_id,
                    "filename":    filename,
                    "chunk_index": i,
                    "text":        node.get_content(),     # citation ke liye original text
                    "page":        node.metadata.get("page_label"),
                },
            )
            for i, (node, vec) in enumerate(zip(nodes, vectors))
        ]

        upsert_chunks(points)
        update_job(job_id, "done")
        print(f"[worker] done: {filename} ({len(points)} chunks)")

    except Exception as e:
        update_job(job_id, "failed", str(e))
        print(f"[worker] FAILED {filename}: {e}")
        raise
```

> **Payload mein original `text` kyun store kar rahe hain?** Yahi **citation** ka raaz hai. Vector to sirf search ke liye hai; jab chunk match ho, to user ko *asli text + filename + chunk_index* dikhana hai. Isliye har point ke saath uska source metadata rakhte hain.

### `consumer.py` — RabbitMQ se job uthana

```python
import json
import pika
from .config import settings
from .ingest import process_document

QUEUE = "ingestion"

def main():
    conn = pika.BlockingConnection(pika.URLParameters(settings.rabbitmq_url))
    ch = conn.channel()
    ch.queue_declare(queue=QUEUE, durable=True)   # broker restart pe queue bache
    ch.basic_qos(prefetch_count=1)                # ek baar mein ek job (fair dispatch)

    def on_message(channel, method, properties, body):
        job = json.loads(body)
        print(f"[worker] got job {job.get('jobId')}")
        try:
            process_document(job)
            channel.basic_ack(delivery_tag=method.delivery_tag)
        except Exception:
            # poison message loop avoid: abhi requeue nahi. (Phase 2/3 mein DLQ + retry)
            channel.basic_nack(delivery_tag=method.delivery_tag, requeue=False)

    ch.basic_consume(queue=QUEUE, on_message_callback=on_message)
    print("[worker] waiting for ingestion jobs...  (Ctrl+C to stop)")
    ch.start_consuming()

if __name__ == "__main__":
    main()
```

> **Reliability ke teen knobs (interview gold):**
> - `durable=True` + message `persistent` → broker crash pe bhi job na khoye.
> - `prefetch_count=1` → ek worker ek hi job le, taaki ek slow job baaki workers ko block na kare (fair dispatch).
> - **manual `ack`/`nack`** → agar worker crash ho jaaye *bina ack kiye*, RabbitMQ wo job kisi aur worker ko de dega. **At-least-once delivery.**

---

## 2.8 Step 4 — Query API (FastAPI): retrieve → generate → cite

### `llm.py` — context se grounded answer

```python
from openai import OpenAI
from .config import settings

_client = OpenAI(api_key=settings.llm_api_key, base_url=settings.llm_base_url)

SYSTEM = (
    "You are a document assistant. Answer ONLY from the provided context. "
    "Cite sources inline as [n] using the given source numbers. "
    "If the answer is not in the context, say you don't have enough information."
)

def generate_answer(question: str, contexts: list[dict]) -> str:
    blocks = [
        f"[{i}] (from {c.get('filename')}, chunk {c.get('chunk_index')}):\n{c['text']}"
        for i, c in enumerate(contexts, start=1)
    ]
    context_text = "\n\n".join(blocks)
    user = (
        f"Context:\n{context_text}\n\n"
        f"Question: {question}\n\n"
        f"Answer with inline [n] citations."
    )
    resp = _client.chat.completions.create(
        model=settings.chat_model,
        messages=[
            {"role": "system", "content": SYSTEM},
            {"role": "user",   "content": user},
        ],
        temperature=0.1,   # factual Q&A ke liye low temperature
    )
    return resp.choices[0].message.content
```

> **System prompt ka "ONLY from context" + "don't have enough information" — ye hallucination ke against pehli line of defense hai.** LLM ko bola gaya hai ki context se bahar mat jao; na mile to saaf bol do. Ye honesty-first design hai.

### `api.py` — `/query` endpoint

```python
from fastapi import FastAPI
from pydantic import BaseModel
from .embeddings import embed_query
from .vectorstore import search
from .llm import generate_answer

app = FastAPI()

class QueryIn(BaseModel):
    question: str
    document_id: str | None = None
    top_k: int = 5

@app.get("/health")
def health():
    return {"ok": True}

@app.post("/query")
def query(body: QueryIn):
    qvec = embed_query(body.question)
    hits = search(qvec, body.top_k, body.document_id)

    citations = [
        {
            "text":        h.payload["text"],
            "document_id": h.payload["document_id"],
            "filename":    h.payload.get("filename"),
            "chunk_index": h.payload.get("chunk_index"),
            "score":       h.score,
        }
        for h in hits
    ]
    answer = generate_answer(body.question, citations)
    return {"answer": answer, "citations": citations}
```

> **`top_k = 5` kyun?** Trade-off hai: zyada chunks = zyada context but zyada noise + cost; kam = relevant cheez miss ho sakti. 5 ek sane default hai; Phase 3 mein Ragas se ise data ke saath tune karenge.

Run karo (do alag terminals — ek consumer, ek API):

```bash
# Terminal A — ingestion consumer
cd apps/worker && source .venv/bin/activate
python -m worker.consumer

# Terminal B — query API
cd apps/worker && source .venv/bin/activate
uvicorn worker.api:app --port 8000 --reload
```

---

## 2.9 Step 5 — NestJS gateway (upload, status, query-proxy)

Agar `apps/gateway` abhi nahi bana:

```bash
npx @nestjs/cli new gateway   # apps/gateway ke andar
cd apps/gateway
npm i amqplib pg
npm i -D @types/amqplib @types/pg @types/multer
```

`apps/gateway/.env` (ya environment se):

```bash
RABBITMQ_URL=amqp://guest:guest@localhost:5672/
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/docs
UPLOAD_DIR=../../data/uploads
WORKER_URL=http://localhost:8000
PORT=3000
```

### `queue/queue.service.ts` — RabbitMQ producer (amqplib)

```typescript
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import * as amqp from 'amqplib';

@Injectable()
export class QueueService implements OnModuleInit, OnModuleDestroy {
  private conn!: amqp.Connection;
  private channel!: amqp.Channel;
  private readonly queue = 'ingestion';

  async onModuleInit() {
    this.conn = await amqp.connect(process.env.RABBITMQ_URL!);
    this.channel = await this.conn.createChannel();
    await this.channel.assertQueue(this.queue, { durable: true });
  }

  async publishIngestion(job: Record<string, unknown>) {
    this.channel.sendToQueue(
      this.queue,
      Buffer.from(JSON.stringify(job)),
      { persistent: true },   // message disk pe likhega -> broker restart-safe
    );
  }

  async onModuleDestroy() {
    await this.channel?.close();
    await this.conn?.close();
  }
}
```

> **⭐ Sabse important "kyun" of this chapter — clean cross-language contract:**
> NestJS ka built-in RMQ transport (`@nestjs/microservices`) zabardast hai *jab dono taraf Nest ho*, kyunki wo message ko ek envelope `{ "pattern": ..., "data": ... }` mein wrap karta hai. Par hamara consumer **Python** hai — usse wo envelope parse karna padega, contract gandा ho jaata hai. Isliye hum gateway mein **raw `amqplib` se ek plain JSON message** publish karte hain — Python side `json.loads(body)` se seedha padh leta hai. **Ek saaf, language-agnostic contract.**
> Interview line: *"polyglot bridge pe maine deliberately framework-specific envelope avoid kiya aur ek explicit JSON contract define kiya, taaki Node aur Python loosely coupled rahein."*

### `jobs/jobs.service.ts` — Postgres job row

```typescript
import { Injectable } from '@nestjs/common';
import { Pool } from 'pg';

@Injectable()
export class JobsService {
  private pool = new Pool({ connectionString: process.env.DATABASE_URL });

  async createJob(documentId: string, filename: string): Promise<string> {
    const res = await this.pool.query(
      `INSERT INTO jobs (id, document_id, filename, status, created_at)
       VALUES (gen_random_uuid(), $1, $2, 'processing', now())
       RETURNING id`,
      [documentId, filename],
    );
    return res.rows[0].id;
  }

  async getJob(id: string) {
    const res = await this.pool.query('SELECT * FROM jobs WHERE id = $1', [id]);
    return res.rows[0] ?? null;
  }
}
```

### `documents/documents.controller.ts` — upload + status

```typescript
import {
  Controller, Post, Get, Param, UploadedFile, UseInterceptors,
} from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';
import { diskStorage } from 'multer';
import { randomUUID } from 'crypto';
import { extname } from 'path';
import { QueueService } from '../queue/queue.service';
import { JobsService } from '../jobs/jobs.service';

@Controller()
export class DocumentsController {
  constructor(
    private readonly queue: QueueService,
    private readonly jobs: JobsService,
  ) {}

  @Post('documents')
  @UseInterceptors(
    FileInterceptor('file', {
      storage: diskStorage({
        destination: process.env.UPLOAD_DIR || '/data/uploads',
        filename: (_req, file, cb) =>
          cb(null, `${randomUUID()}${extname(file.originalname)}`),
      }),
    }),
  )
  async upload(@UploadedFile() file: Express.Multer.File) {
    const documentId = randomUUID();
    const jobId = await this.jobs.createJob(documentId, file.originalname);

    // file ka path job message mein — worker shared dir se padhega
    await this.queue.publishIngestion({
      jobId,
      documentId,
      filePath: file.path,
      filename: file.originalname,
    });

    // turant return — bhaari kaam background mein
    return { jobId, documentId, status: 'processing' };
  }

  @Get('jobs/:id')
  async status(@Param('id') id: string) {
    return this.jobs.getJob(id);
  }
}
```

### `query/query.controller.ts` — query ko worker tak proxy

```typescript
import { Controller, Post, Body } from '@nestjs/common';

@Controller()
export class QueryController {
  @Post('query')
  async query(
    @Body() body: { question: string; documentId?: string; topK?: number },
  ) {
    const res = await fetch(`${process.env.WORKER_URL}/query`, {  // Node 18+ global fetch
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        question: body.question,
        document_id: body.documentId,
        top_k: body.topK ?? 5,
      }),
    });
    return res.json();
  }
}
```

### `app.module.ts` — sab wire karo

```typescript
import { Module } from '@nestjs/common';
import { QueueService } from './queue/queue.service';
import { JobsService } from './jobs/jobs.service';
import { DocumentsController } from './documents/documents.controller';
import { QueryController } from './query/query.controller';

@Module({
  controllers: [DocumentsController, QueryController],
  providers: [QueueService, JobsService],
})
export class AppModule {}
```

Run:

```bash
cd apps/gateway
npm run start:dev      # http://localhost:3000
```

> **Note (file sharing):** abhi gateway aur worker dono host pe hain, to dono `data/uploads` ko seedha padh/likh lete hain. Phase 4 mein jab dono container mein jaayenge, to yahi folder ek **shared volume** ban jaayega (ya file object storage like S3 use karenge). Abhi simple rakha hai.

---

## 2.10 Step 6 — End-to-end test

Ek sample PDF/CSV lo (`sample.pdf`), phir:

```bash
# 1) Upload  (async ingestion shuru)
curl -F "file=@sample.pdf" http://localhost:3000/documents
# -> {"jobId":"a1b2...","documentId":"c3d4...","status":"processing"}

# 2) Status check (thodi der baad)
curl http://localhost:3000/jobs/a1b2...
# -> { ..., "status":"done" }   (ya "processing" / "failed")

# 3) Query
curl -X POST http://localhost:3000/query \
  -H "Content-Type: application/json" \
  -d '{"question":"What is the total invoice amount?"}'
```

Expected query response (shape):

```json
{
  "answer": "The total invoice amount is ₹84,500 [1], due on 30 April [2].",
  "citations": [
    { "filename": "sample.pdf", "chunk_index": 4, "score": 0.82, "text": "Total: ₹84,500 ...", "document_id": "c3d4..." },
    { "filename": "sample.pdf", "chunk_index": 7, "score": 0.79, "text": "Due date: 30 April ...", "document_id": "c3d4..." }
  ]
}
```

Agar yahan tak pahunch gaye — **Phase 1 complete.** Aapke paas ek real, end-to-end, cited RAG system hai. Ye **deployable** hai aur resume pe daalne ki taraf pehla solid kadam.

---

## 2.11 "Kyun" decisions — ek jagah (interview cheat-sheet)

| Decision | Kyun (1-line defense) |
|---|---|
| Ingestion **async (queue)**, query **sync (REST)** | Embedding 100s of chunks slow + bursty → queue se decouple + buffer; query fast hota hai → REST |
| `chunk_size=512, overlap=64` | Sharp retrieval + sentence border pe context na toote |
| **Cosine** distance | Text embeddings direction-based → cosine natural fit |
| `top_k=5` | Context-richness vs noise/cost ka balance |
| Payload mein original `text` + metadata | **Citations** ke liye — answer traceable banta hai |
| `prefetch=1` + manual `ack/nack` + durable | At-least-once delivery, fair dispatch, crash-safe |
| Raw JSON over queue (NestJS envelope nahi) | Clean **language-agnostic** Node↔Python contract |
| `temperature=0.1` + "answer only from context" | Hallucination kam, factual Q&A |
| OpenAI-compatible `base_url` | Vendor lock-in avoid |

---

## 2.12 Phase 1 ko interview mein kaise bechein

**One-liner upgrade (Phase 1 version):**
> *"Maine ek RAG pipeline end-to-end khud banaya — NestJS gateway file upload leta hai, RabbitMQ pe ek Python worker ko async ingestion job deta hai (chunk → embed → Qdrant), aur query path embed → vector search → LLM se **cited** answer deta hai. Maine koi black-box framework nahi liya, isliye har step explain kar sakta hoon."*

**Common follow-ups + crisp jawab:**
- **"Embedding API beech mein fail ho gaya to?"** → Job `failed` mark hota hai, message `nack` (requeue=False) — poison-loop avoid. Proper retry + **Dead Letter Queue** Phase 2/3 mein add karunga.
- **"Same document do baar upload?"** → Abhi har upload naya `document_id` banata hai. Improvement: content hash se dedupe, ya `document_id` pe purane points delete-then-insert (idempotent re-ingest) — roadmap pe hai.
- **"Galat/irrelevant chunks aaye to kaise pata?"** → Yahi Phase 3 ka **Ragas** (context precision, faithfulness) measure karega; abhi `top_k` aur chunking manually tune karta hoon.
- **"Worker aur gateway dono Postgres likhte hain — shared DB anti-pattern nahi?"** → Sahi pakda. Phase 1 mein simplicity ke liye worker seedha `jobs` update karta hai. Stricter design: worker ek **result event** wapas queue pe bheje, gateway use consume karke DB update kare — taaki DB ka single owner rahe. Ye conscious trade-off hai. *(Ye jawab dena aapko senior dikhata hai — aapko pattern ka naam aur uska fix dono pata hai.)*
- **"Scale 1000 docs ek saath?"** → Gateway turant accept karke queue mein daalta hai (load leveling); N worker chala ke parallel process; Phase 4 mein queue-depth pe **HPA auto-scale**.

---

## 2.13 Phase 1 checklist + aage kya

**Deployable checklist:**
- ☐ `docker compose up` se rabbitmq + qdrant + postgres up
- ☐ Worker consumer + FastAPI dono chal rahe
- ☐ Gateway `start:dev` chal raha
- ☐ Upload → status `done` → query se cited answer
- ☐ README mein 3 curl commands + ek demo GIF/screenshot

> **Resume status:** Phase 1 ke baad project *deployable* hai. Lekin "& AI" title ke liye **Phase 2 (agentic layer)** zaroori hai — wahi project ko *resume-ready* banata hai. To ruko mat.

**Aage — Chapter 3: Phase 2 — Agentic Layer.** Hum is seedhe RAG pipeline ko ek **LangGraph agent loop** mein badlenge: query routing (kab RAG, kab web search), reasoning step, token optimization, caching, aur answer ka **live streaming** dashboard tak (WebSocket). Yahin se "RAG app" → "**agentic** AI system" wala jump aata hai.

> **Continue:** naya chat (zaroorat ho to), brief paste karo, bolo *"Chapter 3 likho"*.
