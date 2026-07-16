# Chapter 3 — Phase 2: Agentic Layer

> **Goal:** Chapter 2 wali seedhi RAG pipeline ko ek **LangGraph agent** mein badalna. Ab system har query pe blindly "retrieve → generate" nahi karega — wo **sochega**: kahan se data laana hai (routing), jo mila wo kaafi hai ya nahi (grading), na ho to query **rewrite** karke dobara try (loop), aur answer **live stream** hoke dashboard tak. Saath mein **caching** aur **token optimization**.
>
> **Milestone:** is chapter ke end mein project **resume-ready** hai — title mein "& AI" append karne ka haq yahin milta hai.

---

## 3.1 "Agentic" ka matlab kya hai — buzzword se aage (interview-ready)

Chapter 2 ka system ek **fixed pipeline** tha:

```
question → embed → search → LLM → answer     (hamesha, bina soche)
```

Isme teen problems hain:
1. **Har sawaal RAG-layak nahi hota.** "Hello, kaise ho?" ke liye vector search karna waste hai; "aaj ka USD rate kya hai?" documents mein hai hi nahi.
2. **Retrieval fail ho sakta hai.** Galat/irrelevant chunks aaye to pipeline ko pata hi nahi chalta — wo unhi se answer bana deta hai (garbage in, garbage out).
3. **Koi self-correction nahi.** Ek shot, ek result. Insaan ko kuch na mile to wo search *dobara, alag shabdon mein* karta hai — pipeline nahi karti.

**Agent = decision-making + loop.** Formal definition jo interview mein bolo:

> *"Agentic system wo hai jahan LLM sirf answer generate nahi karta, balki **control flow ke decisions** bhi leta hai — kaunsa tool/step next chalega, result acceptable hai ya retry karna hai. Pipeline ka path fixed hota hai; agent ka path runtime pe decide hota hai."*

Hamara Phase 2 agent teen decisions lega:
- **Route:** ye query RAG hai, web-search hai, ya direct chit-chat?
- **Grade:** retrieved chunks sawaal ke liye kaafi relevant hain?
- **Retry:** nahi hain to query rewrite karke dobara retrieve (max 2 baar — infinite loop nahi).

---

## 3.2 LangGraph kyun (aur "khud loop kyun nahi likha")

Ye sawaal interview mein *zaroor* aayega: *"ye to if-else + while loop se bhi ho jaata, LangGraph kyun?"* Jawab:

1. **State management free milta hai.** Graph ka ek typed **state** hota hai jo har node se hoke behta hai — khud dict pass karte-karte code spaghetti ban jaata hai.
2. **Checkpointing.** Har step ke baad state save — crash pe resume, ya **human-in-the-loop** pause (Phase 3 material). Khud banana non-trivial hai.
3. **Cycles first-class hain.** "Grade fail → rewrite → retrieve dobara" wala loop LangGraph mein ek `add_conditional_edges` hai; DAG-based tools (ya plain chains) mein ye awkward hai.
4. **Observability hook.** Har node ek discrete unit hai — Langfuse (Phase 3) har node ko alag trace karega. If-else soup mein ye visibility nahi milti.
5. **Market reality:** LangGraph is waqt agent-orchestration ka sabse in-demand keyword hai. Par point 1–4 ke bina ye akela reason kaafi nahi hota — *tool justify engineering se hota hai, popularity se nahi.*

> **Honesty note:** hamara Phase 2 graph chhota hai (4–5 nodes). Itne mein LangGraph *technically* overkill lag sakta hai — ye baat khud interview mein bolo: *"Phase 2 mein graph simple hai, par Phase 3 ke multi-step workflows aur checkpoint/HITL ke liye foundation yahi hai — isliye abhi se structure liya."* Self-aware trade-off > defensive hand-waving.

---

## 3.3 Agent graph ka naqsha

```
                        START
                          │
                       [route]  ← LLM classify: rag | web | direct
              ┌───────────┼──────────────┐
              ▼           ▼              ▼
         [retrieve]   [web_search]   [direct_answer]
              │           │              │
           [grade]        │              │
        ┌─────┴─────┐     │              │
   relevant?    not relevant            │
        │       (attempts < 2)          │
        ▼           ▼                   │
    [generate]  [rewrite] ──► retrieve (loop!)
        │           
        ▼           
       END  ◄───────┴────────────────────┘
```

- **route** — pehla LLM call: query ko `rag` / `web` / `direct` mein classify karta hai.
- **retrieve** — Chapter 2 wala Qdrant search (reuse!).
- **grade** — LLM se poochte hain: "ye chunks is sawaal ke liye relevant hain? yes/no".
- **rewrite** — "no" aaya to query ko behtar shabdon mein likhwao, dobara retrieve. **Max 2 attempts** — uske baad jo hai usi se (ya "not enough info" ke saath) generate.
- **web_search** — documents se bahar ke sawaal ke liye tool (abhi ek stub/simple API; **MCP-based proper tools Phase 3** mein).
- **generate / direct_answer** — final answer.

> Ye pattern industry mein **Corrective / Self-RAG** family se aata hai — "retrieval ko grade karo, kharab ho to correct karo". Naam yaad rakho, interview mein weight rakhta hai.

---

## 3.4 Setup

```bash
cd apps/worker && source .venv/bin/activate
pip install langgraph
# requirements.txt mein bhi add karo: langgraph
```

Files jo is chapter mein banengi/badlengi:

```
apps/worker/worker/
├── agent/
│   ├── __init__.py
│   ├── state.py        # graph ka typed state
│   ├── nodes.py        # route, retrieve, grade, rewrite, web_search, generate
│   └── graph.py        # nodes ko jodna + compile
├── cache.py            # exact + semantic cache
├── llm.py              # (update) chhota helper + streaming
└── api.py              # (update) /query ab agent chalayega + /query/stream (SSE)
```

---

## 3.5 Step 1 — State (`agent/state.py`)

```python
from typing import TypedDict, Literal

class AgentState(TypedDict, total=False):
    question:  str                              # original sawaal
    query:     str                              # current search query (rewrite ho sakti hai)
    route:     Literal["rag", "web", "direct"]
    contexts:  list[dict]                       # retrieved chunks (payload dicts)
    relevant:  bool                             # grade ka verdict
    attempts:  int                              # kitni baar retrieve kiya
    answer:    str
    document_id: str | None
    top_k:     int
```

> **State hi agent ki "memory" hai** ek run ke andar. Har node state padhta hai aur **sirf apna delta return** karta hai (pura state nahi) — LangGraph merge kar deta hai. `question` vs `query` alag rakhe hain: original sawaal kabhi kho na jaaye, rewrite sirf *search query* pe ho.

---

## 3.6 Step 2 — Nodes (`agent/nodes.py`)

Pehle `llm.py` mein ek chhota generic helper add karo (Chapter 2 ke `generate_answer` ke saath):

```python
# llm.py mein add:
def complete(system: str, user: str, temperature: float = 0.0) -> str:
    resp = _client.chat.completions.create(
        model=settings.chat_model,
        messages=[
            {"role": "system", "content": system},
            {"role": "user",   "content": user},
        ],
        temperature=temperature,
    )
    return resp.choices[0].message.content.strip()
```

Ab nodes:

```python
# agent/nodes.py
from ..embeddings import embed_query
from ..vectorstore import search
from ..llm import complete, generate_answer
from .state import AgentState

MAX_ATTEMPTS = 2

# ---------- 1. ROUTE ----------
ROUTE_SYSTEM = (
    "Classify the user question into exactly one word:\n"
    "rag    - answerable from the user's uploaded documents (invoices, reports, contracts, data)\n"
    "web    - needs current/external information not in private documents\n"
    "direct - greeting, chit-chat, or about this assistant itself\n"
    "Reply with only the single word."
)

def route(state: AgentState) -> AgentState:
    label = complete(ROUTE_SYSTEM, state["question"]).lower()
    if label not in ("rag", "web", "direct"):
        label = "rag"   # unsure? documents pehle try karo — safe default
    return {"route": label, "query": state["question"], "attempts": 0}

# ---------- 2. RETRIEVE (Chapter 2 reuse) ----------
def retrieve(state: AgentState) -> AgentState:
    qvec = embed_query(state["query"])
    hits = search(qvec, state.get("top_k", 5), state.get("document_id"))
    contexts = [
        {
            "text":        h.payload["text"],
            "filename":    h.payload.get("filename"),
            "chunk_index": h.payload.get("chunk_index"),
            "document_id": h.payload["document_id"],
            "score":       h.score,
        }
        for h in hits
    ]
    return {"contexts": contexts, "attempts": state.get("attempts", 0) + 1}

# ---------- 3. GRADE ----------
GRADE_SYSTEM = (
    "You are a strict relevance grader. Given a question and retrieved snippets, "
    "answer 'yes' if the snippets contain enough information to answer the question, "
    "otherwise 'no'. Reply with only yes or no."
)

def grade(state: AgentState) -> AgentState:
    snippets = "\n---\n".join(c["text"][:500] for c in state["contexts"][:5])
    verdict = complete(GRADE_SYSTEM,
                       f"Question: {state['question']}\n\nSnippets:\n{snippets}")
    return {"relevant": verdict.lower().startswith("y")}

# ---------- 4. REWRITE ----------
REWRITE_SYSTEM = (
    "Rewrite the search query to better match how the information would be phrased "
    "inside business documents. Keep it short. Reply with only the rewritten query."
)

def rewrite(state: AgentState) -> AgentState:
    new_q = complete(REWRITE_SYSTEM,
                     f"Original question: {state['question']}\n"
                     f"Previous query that failed: {state['query']}")
    return {"query": new_q}

# ---------- 5. WEB SEARCH (Phase 2 stub -> Phase 3 mein MCP tool) ----------
def web_search(state: AgentState) -> AgentState:
    # Yahan koi bhi search API laga sakte ho (Tavily / Brave / SerpAPI).
    # Phase 2 mein hum ise saaf-saaf stub rakhte hain; MCP-based tool Phase 3 mein.
    return {"contexts": [{
        "text": "(web search tool not configured yet - Phase 3)",
        "filename": "web", "chunk_index": 0, "document_id": "web", "score": 0.0,
    }]}

# ---------- 6. GENERATE / DIRECT ----------
def generate(state: AgentState) -> AgentState:
    answer = generate_answer(state["question"], state["contexts"])  # Chapter 2 reuse
    return {"answer": answer}

def direct_answer(state: AgentState) -> AgentState:
    answer = complete(
        "You are a helpful document-intelligence assistant. Answer briefly.",
        state["question"], temperature=0.5,
    )
    return {"answer": answer, "contexts": []}
```

> **Teen design notes (kyun):**
> - **Router ka fallback `rag` hai** — agar classification garbled aaye, documents check karna safest hai. Fail-safe defaults senior engineering ki nishani hai.
> - **Grader ko truncated snippets (500 chars × 5)** dete hain, pure chunks nahi — grading ek *cheap* decision hai, uspe tokens phoonkna nahi (token optimization yahin se shuru).
> - **Rewrite node ko original question + failed query dono** milte hain — taaki wo drift na kare, sawaal ka matlab na badle.

---

## 3.7 Step 3 — Graph assembly (`agent/graph.py`)

```python
from langgraph.graph import StateGraph, START, END
from .state import AgentState
from . import nodes

def _after_route(state: AgentState) -> str:
    return state["route"]                       # "rag" | "web" | "direct"

def _after_grade(state: AgentState) -> str:
    if state["relevant"]:
        return "generate"
    if state["attempts"] >= nodes.MAX_ATTEMPTS:
        return "generate"    # jo hai usi se; prompt "not enough info" bol dega
    return "rewrite"

def build_graph():
    g = StateGraph(AgentState)

    g.add_node("route",         nodes.route)
    g.add_node("retrieve",      nodes.retrieve)
    g.add_node("grade",         nodes.grade)
    g.add_node("rewrite",       nodes.rewrite)
    g.add_node("web_search",    nodes.web_search)
    g.add_node("generate",      nodes.generate)
    g.add_node("direct_answer", nodes.direct_answer)

    g.add_edge(START, "route")
    g.add_conditional_edges("route", _after_route, {
        "rag":    "retrieve",
        "web":    "web_search",
        "direct": "direct_answer",
    })
    g.add_edge("retrieve", "grade")
    g.add_conditional_edges("grade", _after_grade, {
        "generate": "generate",
        "rewrite":  "rewrite",
    })
    g.add_edge("rewrite", "retrieve")        # <-- YAHI loop hai (cycle)
    g.add_edge("web_search", "generate")
    g.add_edge("generate", END)
    g.add_edge("direct_answer", END)

    return g.compile()

agent = build_graph()
```

Bas. **`add_edge("rewrite", "retrieve")` wali ek line hi "agent" ko pipeline se alag karti hai** — ye cycle plain DAG/chain mein nahi ho sakta tha. Interview mein whiteboard pe yahi graph banao.

> **Checkpointing (jaan lo, abhi zaroorat nahi):** `g.compile(checkpointer=...)` (e.g. in-memory saver ya Postgres-backed) dene se har step ke baad state persist hoti hai — resume, time-travel debugging, human-in-the-loop pause sab isi se aata hai. Hamare single-shot query flow mein abhi nahi chahiye; Phase 3 ke multi-step workflows mein use karenge. Interview mein itna bolna hi kaafi hai ki *concept aur use-case pata hai.*

---

## 3.8 Step 4 — Caching (`cache.py`)

**Problem:** LLM + embedding calls = paisa + latency. Same/milta-julta sawaal dobara aaye to pura agent kyun chalana?

**Do level ki cache:**

1. **Exact cache** — bilkul same (normalized) question → stored answer, zero API calls.
2. **Semantic cache** — *milta-julta* question ("invoice total kitna hai" ≈ "total amount of the invoice?") → question ke embedding ko Qdrant ke ek alag collection mein store karo; naya sawaal aaye to wahan search; similarity **0.95+** ho to cached answer.

```python
# cache.py
import hashlib
import uuid
from qdrant_client import models
from .vectorstore import client          # wahi Qdrant client reuse
from .embeddings import embed_query
from .config import settings

CACHE_COLLECTION = "query_cache"
SIM_THRESHOLD = 0.95      # bahut high rakha hai — galat cache hit poison hota hai

_exact: dict[str, dict] = {}              # in-process exact cache

def _norm(q: str) -> str:
    return " ".join(q.lower().split())

def _key(q: str, document_id: str | None) -> str:
    return hashlib.sha256(f"{_norm(q)}|{document_id}".encode()).hexdigest()

def ensure_cache_collection():
    names = [c.name for c in client.get_collections().collections]
    if CACHE_COLLECTION not in names:
        client.create_collection(
            collection_name=CACHE_COLLECTION,
            vectors_config=models.VectorParams(
                size=settings.embed_dim, distance=models.Distance.COSINE),
        )

def get(question: str, document_id: str | None):
    # L1: exact
    hit = _exact.get(_key(question, document_id))
    if hit:
        return {**hit, "cache": "exact"}
    # L2: semantic
    ensure_cache_collection()
    qvec = embed_query(question)           # NOTE: ye 1 embedding call kharch hota hai
    res = client.query_points(
        collection_name=CACHE_COLLECTION, query=qvec, limit=1, with_payload=True)
    if res.points and res.points[0].score >= SIM_THRESHOLD:
        p = res.points[0].payload
        if p.get("document_id") == document_id:      # doc-scope match zaroori
            return {"answer": p["answer"], "citations": p.get("citations", []),
                    "cache": "semantic"}
    return None

def put(question: str, document_id: str | None, answer: str, citations: list):
    entry = {"answer": answer, "citations": citations}
    _exact[_key(question, document_id)] = entry
    qvec = embed_query(question)
    client.upsert(collection_name=CACHE_COLLECTION, points=[
        models.PointStruct(id=str(uuid.uuid4()), vector=qvec, payload={
            "question": question, "document_id": document_id,
            "answer": answer, "citations": citations,
        })
    ])
```

> **Kyun-notes (interview gold):**
> - **Threshold 0.95** deliberately conservative — cache ka **galat hit** cache-miss se bahut zyada mehnga hai (user ko *galat* answer chala jaata hai). Precision > hit-rate.
> - **`document_id` scope check** — "invoice total" doc A ka cached answer doc B ke sawal pe kabhi na jaaye.
> - **Invalidation (classic hard problem):** naya document ingest ho to us `document_id` ki cache entries stale ho jaati hain. Simple policy: ingest complete hone pe us doc ki entries delete (ya TTL). Ye interviewer ko *khud* bolo — cache invalidation ka awareness senior signal hai.
> - **Trade-off imaandaari se:** semantic-cache lookup khud 1 embedding call kharch karta hai. Bachat generation-call (jo kahin zyada mehngi hai) + retrieval + grading pe hoti hai. Exact-hit pe to sab kuch zero.

---

## 3.9 Step 5 — Token optimization (jo already ho chuka + 3 aur)

"Token optimization" koi ek switch nahi, chhote-chhote decisions ka jod hai. Resume pe likhne se pehle gin lo humne kya-kya kiya:

| Technique | Kahan | Bachat |
|---|---|---|
| **Cheap model for control-flow** | route/grade/rewrite chhote calls hain — inke liye alag sasta model use kar sakte ho (env var `CHAT_MODEL_SMALL` bana ke `complete()` mein pass karo) | Control-flow calls answer-quality ko touch nahi karte, sasta model kaafi hai |
| **Truncated grading input** | `grade` node (500 chars × 5 snippets) | Grading ek yes/no hai — full chunks bhejna waste |
| **Context trimming** | `generate_answer` mein sirf top-k=5 chunks | Zyada context ≠ behtar answer; noise + cost badhta hai |
| **Caching (exact + semantic)** | `cache.py` | Repeat queries pe generation cost ~zero |
| **Short, pinned prompts** | Saare system prompts chhote aur fixed hain | Har call pe base cost kam |

> Ek aur jo *nahi* kiya (aur kyun): prompt/context compression libraries (jaise LLMLingua-type). Complexity vs benefit abhi justify nahi hota; pehle Phase 3 mein **Ragas se measure** karenge, phir optimize. **"Measure first, optimize second"** — ye line interview mein sona hai.

---

## 3.10 Step 6 — API update + streaming (SSE)

### `/query` (non-streaming) — ab agent + cache ke saath

```python
# api.py (update)
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
import json

from .agent.graph import agent
from . import cache

app = FastAPI()

class QueryIn(BaseModel):
    question: str
    document_id: str | None = None
    top_k: int = 5

@app.post("/query")
def query(body: QueryIn):
    cached = cache.get(body.question, body.document_id)
    if cached:
        return cached

    result = agent.invoke({
        "question": body.question,
        "document_id": body.document_id,
        "top_k": body.top_k,
    })
    out = {"answer": result["answer"],
           "citations": result.get("contexts", []),
           "route": result.get("route")}
    cache.put(body.question, body.document_id, out["answer"], out["citations"])
    return out
```

### `/query/stream` — live progress + token streaming

**SSE (Server-Sent Events) kyun, WebSocket kyun nahi (abhi):** hamara flow **one-way** hai — server se browser ki taraf events. SSE plain HTTP hai: koi upgrade handshake nahi, proxies/load-balancers se aram se guzarta hai, browser mein built-in `EventSource` + auto-reconnect. WebSocket **two-way** ke liye hai (chat typing indicators, collaborative editing) — wo complexity abhi kharidne ki zaroorat nahi. *Ye distinction interview mein clearly bolna bahut acha lagta hai.*

Do cheezein stream karenge:
1. **Stage events** — "routing...", "retrieving...", "grading..." (LangGraph ke node-by-node stream se)
2. **Answer tokens** — final generation live, ChatGPT-style

Pehle `llm.py` mein streaming generator:

```python
# llm.py mein add:
def stream_answer(question: str, contexts: list[dict]):
    blocks = [
        f"[{i}] (from {c.get('filename')}, chunk {c.get('chunk_index')}):\n{c['text']}"
        for i, c in enumerate(contexts, start=1)
    ]
    user = (f"Context:\n" + "\n\n".join(blocks) +
            f"\n\nQuestion: {question}\n\nAnswer with inline [n] citations.")
    stream = _client.chat.completions.create(
        model=settings.chat_model,
        messages=[{"role": "system", "content": SYSTEM},
                  {"role": "user",   "content": user}],
        temperature=0.1,
        stream=True,                      # <-- token-by-token
    )
    for chunk in stream:
        delta = chunk.choices[0].delta.content
        if delta:
            yield delta
```

Ab endpoint — **trick ye hai:** agent ko `generate` se *pehle* tak chalao (LangGraph ka node-stream), phir generation ko manually stream karo:

```python
# api.py mein add:
@app.post("/query/stream")
def query_stream(body: QueryIn):
    def event_gen():
        def sse(event: str, data) -> str:
            return f"event: {event}\ndata: {json.dumps(data)}\n\n"

        cached = cache.get(body.question, body.document_id)
        if cached:
            yield sse("stage", {"node": "cache_hit"})
            yield sse("citations", cached["citations"])
            yield sse("token", {"t": cached["answer"]})
            yield sse("done", {})
            return

        state = {"question": body.question,
                 "document_id": body.document_id, "top_k": body.top_k}

        final_state = {}
        # LangGraph stream: har node complete hone pe {node_name: delta} milta hai
        for update in agent.stream(state, stream_mode="updates"):
            for node_name, delta in update.items():
                final_state.update(delta)
                if node_name == "generate":
                    continue   # generate ko hum neeche khud token-stream karenge
                yield sse("stage", {"node": node_name})

        contexts = final_state.get("contexts", [])
        yield sse("citations", contexts)

        # NOTE: simplicity ke liye generate yahan dobara chalta hai (agent ne bhi
        # generate node chalaya tha). Clean fix: graph END ko generate se pehle
        # rakho aur generation hamesha bahar karo — reader exercise / refactor.
        from .llm import stream_answer
        parts = []
        for token in stream_answer(body.question, contexts):
            parts.append(token)
            yield sse("token", {"t": token})

        cache.put(body.question, body.document_id, "".join(parts), contexts)
        yield sse("done", {})

    return StreamingResponse(event_gen(), media_type="text/event-stream",
                             headers={"Cache-Control": "no-cache",
                                      "X-Accel-Buffering": "no"})
```

> **Double-generation flag (honesty):** upar wale simple version mein `generate` node agent ke andar bhi chalta hai aur bahar stream bhi hota hai — ek LLM call waste. Production refactor: graph mein `generate` ko hata ke END grading ke baad rakho, generation *hamesha* endpoint pe stream karo. Maine ise deliberately visible chhoda hai kyunki ye ek perfect *"is design mein kya improve karoge?"* interview answer hai — aur aap khud hi bata paoge.

### Gateway pe SSE proxy (NestJS)

```typescript
// query/query.controller.ts mein add:
import { Controller, Post, Body, Res } from '@nestjs/common';
import type { Response } from 'express';

@Post('query/stream')
async stream(
  @Body() body: { question: string; documentId?: string; topK?: number },
  @Res() res: Response,
) {
  const upstream = await fetch(`${process.env.WORKER_URL}/query/stream`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      question: body.question,
      document_id: body.documentId,
      top_k: body.topK ?? 5,
    }),
  });

  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  const reader = upstream.body!.getReader();
  const pump = async () => {
    const { done, value } = await reader.read();
    if (done) return res.end();
    res.write(Buffer.from(value));
    return pump();
  };
  await pump().catch(() => res.end());
}
```

Frontend (Next.js) side ye stream `fetch` + `ReadableStream` se consume hota hai — dashboard chapter alag nahi hai, par core loop bas itna hai: response body reader se chunks padho, `event:`/`data:` lines parse karo, `token` events ko answer box mein append karte jao, `stage` events ko "Retrieving… Grading…" status pill mein dikhao. (Vercel AI SDK ye plumbing aur bhi easy kar deta hai.)

---

## 3.11 Test drive

```bash
# Worker restart (agent ke saath)
uvicorn worker.api:app --port 8000 --reload

# 1) Direct route test
curl -X POST localhost:3000/query -H "Content-Type: application/json" \
  -d '{"question":"hello, what can you do?"}'
# -> route: "direct", koi retrieval nahi hua

# 2) RAG route + grading
curl -X POST localhost:3000/query -H "Content-Type: application/json" \
  -d '{"question":"what is the total invoice amount?"}'
# -> route: "rag", cited answer

# 3) Cache test — SAME question dobara
#    (turant answer, LLM logs mein koi generation call nahi)

# 4) Streaming
curl -N -X POST localhost:3000/query/stream -H "Content-Type: application/json" \
  -d '{"question":"summarize the payment terms"}'
# -> event: stage {"node":"route"} ... stage retrieve ... stage grade ...
#    event: citations [...] ... token token token ... event: done
```

`stage` events ko terminal pe aate dekhna — *ye moment hai jab "agent" abstract se real ho jaata hai.* Rewrite-loop test karne ke liye jaan-boojh ke ajeeb phrasing wala sawaal poocho jo docs mein alag shabdon mein ho.

---

## 3.12 "Kyun" cheat-sheet (Phase 2)

| Decision | 1-line defense |
|---|---|
| LangGraph (hand-rolled loop nahi) | Typed state, checkpointing, first-class cycles, per-node observability — aur Phase 3 ka foundation |
| Router fallback = `rag` | Unsure ho to private docs check karna safest default |
| Grade ko truncated snippets | Yes/no decision pe full-context tokens phoonkna waste |
| Rewrite loop **max 2** | Self-correction chahiye, infinite loop + unbounded cost nahi |
| Semantic cache threshold **0.95** | Galat cache-hit (galat answer) cache-miss se zyada mehnga — precision > hit-rate |
| Cache mein `document_id` scope | Cross-document answer leak na ho |
| **SSE** (WebSocket nahi) | One-way server→browser stream; plain HTTP, auto-reconnect; two-way ki complexity ki zaroorat hi nahi |
| Cheap model control-flow ke liye | Route/grade/rewrite answer-quality touch nahi karte |
| "Measure first, optimize second" | Aggressive compression Phase 3 ke Ragas numbers ke baad |

---

## 3.13 Phase 2 ko interview mein kaise bechein

**One-liner (Phase 2 version):**
> *"Maine apni RAG pipeline ko LangGraph agent mein convert kiya — ek router query ko RAG/web/direct mein classify karta hai, ek grader retrieval quality check karta hai, aur fail hone pe query rewrite hoke bounded loop mein dobara retrieve hoti hai — Corrective-RAG pattern. Upar semantic caching aur SSE token-streaming hai."*

**Follow-ups + crisp jawab:**
- **"Agent aur pipeline mein farq?"** → *Pipeline ka path compile-time fixed; agent ka path runtime pe LLM ke decisions se banta hai. Mere graph mein do decision points hain — route aur grade — aur ek cycle.*
- **"Grader galat bola to?"** → *False-yes → kamzor answer, par generation prompt "not enough info" bolne ko bound hai. False-no → ek extra rewrite-retrieve, jo bounded hai (max 2). Dono failure modes graceful hain; Phase 3 mein Ragas se grader ki accuracy khud measure karunga.*
- **"Cache stale ho jaaye to?"** → *Ingest complete hone pe us document ki cache entries invalidate (delete/TTL). Cache invalidation hard problem hai — isliye threshold conservative aur scope document-level rakha.*
- **"Latency to badh gayi hogi — 3-4 LLM calls?"** → *Haan, direct pipeline se zyada calls hain — isi liye (a) control-flow ke liye sasta/chhota model, (b) caching, (c) SSE se perceived latency kam: user ko stages + tokens turant dikhte hain. Trade-off quality ka hai: blind retrieval ka galat answer, 2 second slow par sahi answer se mehnga padta hai.*
- **"SSE vs WebSocket kyun?"** → *(Section 3.10 wala jawab — one-way vs two-way.)*

---

## 3.14 Checklist + aage kya

**Resume-ready checklist:**
- ☐ `route` teeno branches sahi chal rahe (direct/rag test)
- ☐ Rewrite-loop trigger hoke max-2 pe rukta hai
- ☐ Same question dobara = cache hit (logs verify)
- ☐ `/query/stream` pe stage + token events aa rahe
- ☐ README update: agent graph ka diagram + "agentic features" section

**Resume bullets ab unlock (defend kar sakte ho tabhi likhna):**
- *Built an agentic RAG system with LangGraph — LLM-based query routing, retrieval grading, and bounded self-corrective rewrite loops (Corrective-RAG pattern)*
- *Cut LLM cost/latency via two-tier caching (exact + semantic with Qdrant) and model-tiering for control-flow calls*
- *Streamed agent progress and answer tokens to the dashboard over SSE*

**Aage — Chapter 4: Phase 3 — Orchestration + Eval Harness.** Ab tak sab kuch "lagta hai sahi chal raha hai" pe hai. Phase 3 mein hum **prove** karenge: **Ragas** se faithfulness/context-precision numbers, **Langfuse** se har node ka trace, **MCP** se proper tools (web search stub ki jagah real), aur multi-step workflows. Yahi wo rare skill-layer hai jo aapko baaki candidates se alag karti hai.

> **Continue:** naya chat (zaroorat ho to), brief paste karo, bolo *"Chapter 4 likho"*.
