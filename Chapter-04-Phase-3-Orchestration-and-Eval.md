# Chapter 4 — Phase 3: Orchestration + Eval Harness

> **Goal:** ab tak system "lagta hai sahi chal raha hai" pe khada tha. Phase 3 mein hum **prove** karenge: **Langfuse** se har agent-step ka trace, **MCP** se real tools (Chapter 3 ka web_search stub retire), ek **multi-step workflow** (single-shot Q&A se aage), aur **Ragas** se quality ke numbers — faithfulness, context precision, answer relevancy.
>
> **Ye chapter aapka differentiator hai.** RAG bahut log bana lete hain; **measured + observable** RAG bahut kam log. Interview mein "mere faithfulness ka score 0.87 hai aur main har regression eval se pakadta hoon" bolna aapko seedha alag bracket mein daal deta hai.

---

## 4.1 Phase 3 ka scope + order

Char kaam, is order mein (order matter karta hai):

1. **Langfuse tracing** — sabse pehle, kyunki baaki teeno kaam iske traces ke upar debug honge.
2. **MCP tools** — web_search stub ko real MCP-based tool se replace + ek internal tool.
3. **Multi-step orchestration** — comparison/summary jaise multi-part sawaalon ke liye plan → execute → combine.
4. **Ragas eval harness** — golden dataset + script jo numbers deta hai.

| ✅ Phase 3 mein | ❌ Nahi (kab) |
|---|---|
| Langfuse traces (har node + LLM call) | Docker/K8s (Phase 4) |
| MCP server + client, 2 real tools | Human-in-the-loop approval (mention karenge, build nahi) |
| Plan-execute multi-step workflow | Full multi-agent swarm (overkill — neeche kyun) |
| Ragas: 3 metrics + golden dataset | CI mein eval gate (Phase 4 ke CI/CD ke saath) |

Files jo banenge/badlenge (nested layout, Chapter 2–3 jaisa hi):

```
apps/worker/worker/
├── tracing.py            # NEW  — Langfuse init
├── llm.py                # UPDATE — 1 line ka import swap (magic yahin hai)
├── mcp_server/           # NEW  — MCP tools ka server
│   ├── __init__.py
│   └── server.py
├── mcp_client.py         # NEW  — worker se tools call karna
├── agent/
│   ├── nodes.py          # UPDATE — real web_search + @observe + plan/execute nodes
│   ├── graph.py          # UPDATE — multi-step branch
│   └── state.py          # UPDATE — 2 naye fields
└── evals/                # NEW
    ├── __init__.py
    ├── golden.jsonl      # test questions + expected behavior
    └── run_eval.py       # Ragas runner
```

---

## 4.2 Step 1 — Langfuse tracing (sabse asaan, sabse pehle)

### Observability kyun (2-min version)

Agent ek **multi-step, non-deterministic** system hai. Jab galat answer aaye to sawaal ye hota hai: *route galat tha? retrieval kharab? grader ne galat bola? ya generation ne context ignore kiya?* Bina tracing ke ye guessing game hai; tracing ke saath ye 30-second ka lookup hai. Langfuse har request ka **trace** banata hai — andar har node ka input/output, har LLM call ke tokens + cost + latency.

### Setup

[cloud.langfuse.com](https://cloud.langfuse.com) pe free account → new project → API keys copy karo.

```bash
cd apps/worker && source .venv/bin/activate
pip install langfuse
# requirements.txt mein add: langfuse
```

`apps/worker/.env` mein add:

```bash
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_HOST=https://cloud.langfuse.com
```

### `tracing.py` (NEW)

```python
from langfuse import get_client

langfuse = get_client()   # env vars se khud configure ho jaata hai
```

### `llm.py` — ek line ka jaadu

Langfuse ka OpenAI **drop-in wrapper** hai — sirf import badlo, baaki sab code same:

```python
# PEHLE:
# from openai import OpenAI

# AB:
from langfuse.openai import OpenAI      # <- bas itna. har LLM call ab auto-traced.
from .config import settings

_client = OpenAI(api_key=settings.llm_api_key, base_url=settings.llm_base_url)
# ... generate_answer / complete / stream_answer sab waise ke waise
```

### Nodes pe `@observe` — graph structure trace mein dikhe

`agent/nodes.py` mein har node function ke upar decorator (imports mein `from langfuse import observe` add karke):

```python
from langfuse import observe

@observe()
def route(state: AgentState) -> AgentState:
    ...

@observe()
def retrieve(state: AgentState) -> AgentState:
    ...
# grade, rewrite, generate, direct_answer — sab pe @observe()
```

Aur `api.py` mein request-level trace ke liye top-level function pe bhi `@observe()` laga do (ya jaisa hai waise chalne do — nested calls khud parent trace mein jud jaate hain).

**Test:** ek query bhejo, Langfuse dashboard kholo → trace dikhega:

```
query
├── route        (LLM call: 45 tokens, $0.00002, 320ms)
├── retrieve     (input: query · output: 5 chunks)
├── grade        (LLM call · verdict: yes)
└── generate     (LLM call: 1,240 tokens, streamed)
```

> **Ye moment screenshot karo — README ke liye gold hai.** Aur interview mein: *"main har production query ka full trace dekh sakta hoon — kaunsa node kitna time/token/paisa kha raha hai."* Cost-per-query ka data hona (e.g. "avg ₹0.4/query, 60% generation mein") bahut rare aur bahut impressive signal hai.

---

## 4.3 Step 2 — MCP tools (stub ka retirement)

### MCP kya hai — aur kyun (2-min version)

**MCP = Model Context Protocol** — ek open standard jo AI agents ko tools/data sources se jodne ka **standardized tarika** deta hai. Analogy jo interview mein bolo: *"MCP tools ke liye wahi hai jo REST APIs services ke liye — ek common contract, taaki har agent-tool pair ke liye custom glue code na likhna pade."*

Bina MCP: har tool ka apna function signature, apna error handling, agent code se tightly coupled. MCP ke saath: tools ek **MCP server** mein rehte hain (alag process), agent ek **MCP client** se unhe discover + call karta hai. Tool badla to agent code nahi badalta — **decoupling**, wahi principle jo RabbitMQ ne Node↔Python ke beech kiya, MCP agent↔tools ke beech karta hai. Ye parallel interview mein bolna bahut strong hai.

```bash
pip install "mcp[cli]" tavily-python
# requirements.txt mein add: mcp[cli], tavily-python
```

Web search ke liye [tavily.com](https://tavily.com) ka free API key lo (ya koi bhi search API — code isolate hai). `.env` mein:

```bash
TAVILY_API_KEY=tvly-...
```

### `mcp_server/server.py` (NEW) — do tools

```python
import os
import json
from mcp.server.fastmcp import FastMCP
from tavily import TavilyClient
import psycopg2

mcp = FastMCP("doc-intel-tools")

@mcp.tool()
def web_search(query: str, max_results: int = 3) -> str:
    """Search the public web for current information. Returns JSON list of
    {title, url, content} results."""
    client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])
    resp = client.search(query=query, max_results=max_results)
    results = [
        {"title": r["title"], "url": r["url"], "content": r["content"][:800]}
        for r in resp.get("results", [])
    ]
    return json.dumps(results)

@mcp.tool()
def get_job_status(job_id: str) -> str:
    """Look up the ingestion status of a document job by its job id.
    Returns JSON {status, filename, error}."""
    conn = psycopg2.connect(os.environ["DATABASE_URL"])
    with conn, conn.cursor() as cur:
        cur.execute("SELECT status, filename, error FROM jobs WHERE id = %s", (job_id,))
        row = cur.fetchone()
    conn.close()
    if not row:
        return json.dumps({"error": "job not found"})
    return json.dumps({"status": row[0], "filename": row[1], "error": row[2]})

if __name__ == "__main__":
    mcp.run()          # default: stdio transport
```

> **Do tools kyun, sirf web_search kyun nahi?** `get_job_status` dikhata hai ki MCP **internal** systems ke liye bhi hai, sirf internet ke liye nahi — "documents process hua kya?" jaisa sawaal agent khud DB se check kar sakta hai. Ek external + ek internal tool = pattern samajh aata hai, list nahi ratayi.
>
> **Docstrings dhyaan se likho** — LLM inhi descriptions ko padh ke decide karta hai kaunsa tool kab call karna hai. Docstring hi tool ka "resume" hai.

### `mcp_client.py` (NEW) — worker se tool call

MCP client async hai; hamare LangGraph nodes sync hain. Simplest bridge — per-call session with `asyncio.run`:

```python
import asyncio
import json
import sys
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

SERVER = StdioServerParameters(
    command=sys.executable,               # wahi python jo .venv ka hai
    args=["-m", "worker.mcp_server.server"],
)

async def _call(tool: str, arguments: dict) -> str:
    async with stdio_client(SERVER) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool(tool, arguments=arguments)
            return result.content[0].text if result.content else ""

def call_tool(tool: str, arguments: dict) -> str:
    """Sync wrapper — LangGraph nodes ke liye."""
    return asyncio.run(_call(tool, arguments))
```

> **Honest trade-off (khud bolo, poochne se pehle):** per-call ek naya server process spawn hota hai — dev ke liye theek, production mein wasteful. Production fix: server ko **HTTP transport** pe long-running chalao (K8s mein apna Deployment — Phase 4 theme se fit) aur client persistent connection rakhe. *"Maine stdio se start kiya simplicity ke liye; scale karna ho to transport swap hai, code nahi"* — ye MCP ke decoupling ka hi proof hai.

### `agent/nodes.py` — stub replace

```python
from ..mcp_client import call_tool
import json

@observe()
def web_search(state: AgentState) -> AgentState:
    raw = call_tool("web_search", {"query": state["query"], "max_results": 3})
    results = json.loads(raw)
    contexts = [
        {
            "text":        r["content"],
            "filename":    r["url"],          # citation = URL
            "chunk_index": i,
            "document_id": "web",
            "score":       0.0,
        }
        for i, r in enumerate(results)
    ]
    return {"contexts": contexts}
```

Ab `route` jab "web" bole, agent **sach mein** internet search karta hai — aur citations mein URLs aate hain. Stub officially retired. 🎉

---

## 4.4 Step 3 — Multi-step orchestration (plan → execute → combine)

### Problem

Abhi ka agent **single-shot** hai: ek retrieval, ek answer. Par real sawaal aise aate hain:

> *"Q1 aur Q2 ke invoices mein total amount compare karo aur difference batao."*

Ek retrieval isko theek se serve nahi karta — Q1 aur Q2 ke chunks alag-alag retrieve karke *phir* compare karna chahiye. Iske liye **plan-execute pattern**: pehle sawaal ko sub-questions mein todo (plan), har ek ke liye retrieval chalao (execute), phir sab results se final answer banao (combine).

> **"Multi-agent" claim pe imaandaari:** hum ek **supervisor-style multi-step workflow** bana rahe hain — ek planner jo kaam todta hai, execution loop jo har hissa chalata hai. Full "multi-agent swarm" (kai independent agents ek doosre se negotiate karte hue) is use-case ke liye **overkill** hai aur maintainability ghataata hai. Resume pe "multi-step agent orchestration (plan-execute)" likho, "multi-agent system" tab tak nahi jab tak wo sach na ho. Interview mein ye distinction khud explain karna plus point hai.

### `agent/state.py` — do naye fields

```python
class AgentState(TypedDict, total=False):
    # ... (purane sab waise ke waise)
    sub_questions: list[str]      # planner ka output
    sub_results:   list[dict]     # har sub-question ka {question, contexts}
```

### `agent/nodes.py` — teen naye nodes

```python
# ---------- 7. PLAN ----------
PLAN_SYSTEM = (
    "Decide if the question needs to be broken into sub-questions "
    "(e.g. comparisons, multi-part questions). If it is simple, return a JSON "
    'array with the question as-is: ["<question>"]. If complex, return 2-4 '
    "self-contained sub-questions as a JSON array. Return ONLY the JSON array."
)

@observe()
def plan(state: AgentState) -> AgentState:
    raw = complete(PLAN_SYSTEM, state["question"])
    try:
        subs = json.loads(raw)
        assert isinstance(subs, list) and all(isinstance(s, str) for s in subs)
    except Exception:
        subs = [state["question"]]        # parse fail -> single-shot fallback
    return {"sub_questions": subs[:4], "sub_results": []}

# ---------- 8. EXECUTE (ek sub-question per pass — loop graph karega) ----------
@observe()
def execute_sub(state: AgentState) -> AgentState:
    done = len(state["sub_results"])
    sub_q = state["sub_questions"][done]
    qvec = embed_query(sub_q)
    hits = search(qvec, state.get("top_k", 5), state.get("document_id"))
    contexts = [
        {"text": h.payload["text"], "filename": h.payload.get("filename"),
         "chunk_index": h.payload.get("chunk_index"),
         "document_id": h.payload["document_id"], "score": h.score}
        for h in hits
    ]
    return {"sub_results": state["sub_results"] + [{"question": sub_q,
                                                    "contexts": contexts}]}

# ---------- 9. COMBINE ----------
@observe()
def combine(state: AgentState) -> AgentState:
    all_contexts = []
    for r in state["sub_results"]:
        all_contexts.extend(r["contexts"])
    # dedupe (same chunk do sub-questions se aa sakta hai)
    seen, unique = set(), []
    for c in all_contexts:
        key = (c["document_id"], c["chunk_index"])
        if key not in seen:
            seen.add(key)
            unique.append(c)
    answer = generate_answer(state["question"], unique[:10])
    return {"answer": answer, "contexts": unique[:10]}
```

### `agent/graph.py` — naya branch

Route ab 4 options dega — `ROUTE_SYSTEM` prompt mein ek line add karo:

```
complex - comparison or multi-part question needing multiple lookups
```

aur `route` node ke valid labels mein `"complex"` (fallback ab bhi `rag`). Graph mein:

```python
g.add_node("plan",        nodes.plan)
g.add_node("execute_sub", nodes.execute_sub)
g.add_node("combine",     nodes.combine)

g.add_conditional_edges("route", _after_route, {
    "rag":     "retrieve",
    "web":     "web_search",
    "direct":  "direct_answer",
    "complex": "plan",             # <- naya branch
})

def _after_execute(state) -> str:
    if len(state["sub_results"]) < len(state["sub_questions"]):
        return "execute_sub"       # agla sub-question (loop)
    return "combine"

g.add_edge("plan", "execute_sub")
g.add_conditional_edges("execute_sub", _after_execute, {
    "execute_sub": "execute_sub",
    "combine":     "combine",
})
g.add_edge("combine", END)
```

> Planner **max 4** sub-questions pe capped hai (`subs[:4]`) — wahi bounded-loop discipline jo rewrite mein thi. Aur JSON parse fail hone pe single-shot fallback — LLM-output parsing pe kabhi bhi blind trust nahi. Test: *"Compare the payment terms of invoice A and invoice B"* bhejo aur Langfuse mein plan → execute × 2 → combine ka trace dekho.

---

## 4.5 Step 4 — Ragas eval harness (numbers, vibes nahi)

### Eval kyun — the pitch

Bina evals ke har change ("chunk_size 512→256 karun? top_k 5→8?") **andaaza** hai. Eval harness ke saath wahi change ek **experiment** ban jaata hai: change karo → script chalao → numbers compare karo. Ye "vibes-driven" se "eval-driven" development ka jump hai — 2026 mein AI engineering ka sabse maanga gaya maturity signal.

**Teen metrics (सब 0–1, LLM-as-judge se compute hote hain):**

| Metric | Sawaal jo ye poochta hai | Kya pakadta hai |
|---|---|---|
| **Faithfulness** | Answer ke claims context se supported hain? | **Hallucination** (generation problem) |
| **Context precision** | Retrieved chunks mein se relevant kitne + top pe hain? | **Retrieval quality** (top_k/chunking problem) |
| **Answer relevancy** | Answer sawaal ka hi hai ya idhar-udhar? | **Drift** (prompt problem) |

Ye mapping yaad rakho — score girne pe *kahan* fix karna hai, metric khud bata deta hai. Yahi inki asli value hai.

### Golden dataset — `evals/golden.jsonl`

Apne test documents pe **10–15 sawaal** khud likho (quality > quantity; 10 curated sawaal 100 auto-generated se behtar):

```json
{"question": "What is the total invoice amount?", "expected_hint": "84,500"}
{"question": "What are the payment terms?", "expected_hint": "30 days"}
{"question": "Who is the vendor on the invoice?", "expected_hint": "vendor name"}
```

`expected_hint` Ragas ke liye nahi (hamare chosen metrics reference-free hain) — ye **aapke** liye hai, results manually saniti-check karne ko.

### `evals/run_eval.py`

```bash
pip install ragas
# requirements.txt mein add: ragas
```

```python
"""Run: python -m worker.evals.run_eval   (apps/worker/ se)"""
import json
import pathlib
import requests

from ragas import evaluate, EvaluationDataset
from ragas.metrics import (
    Faithfulness,
    ResponseRelevancy,
    LLMContextPrecisionWithoutReference,
)

GATEWAY = "http://localhost:3000"
GOLDEN = pathlib.Path(__file__).parent / "golden.jsonl"

def load_golden():
    return [json.loads(l) for l in GOLDEN.read_text().splitlines() if l.strip()]

def run_system(question: str) -> dict:
    r = requests.post(f"{GATEWAY}/query", json={"question": question}, timeout=120)
    r.raise_for_status()
    return r.json()

def main():
    rows = []
    for item in load_golden():
        out = run_system(item["question"])
        rows.append({
            "user_input":         item["question"],
            "response":           out["answer"],
            "retrieved_contexts": [c["text"] for c in out.get("citations", [])],
        })
        print(f"  ran: {item['question'][:60]}")

    ds = EvaluationDataset.from_list(rows)
    result = evaluate(ds, metrics=[
        Faithfulness(),
        ResponseRelevancy(),
        LLMContextPrecisionWithoutReference(),
    ])
    print("\n=== RAGAS RESULTS ===")
    print(result)
    df = result.to_pandas()
    df.to_csv(pathlib.Path(__file__).parent / "last_run.csv", index=False)
    print("per-question scores -> evals/last_run.csv")

if __name__ == "__main__":
    main()
```

> **Note:** Ragas khud LLM-as-judge use karta hai — env mein `OPENAI_API_KEY` set hona chahiye (ya Ragas ko custom LLM wrapper do). Judge calls ka bhi cost hota hai — isliye eval **on-demand** chalate hain, har query pe nahi.
>
> **Cache ka dhyan:** eval chalane se pehle same-question cache entries clear karo (ya eval ke liye cache bypass flag), warna aap cache ko measure kar rahe ho, system ko nahi.

### Eval-driven loop — asli istemaal

```bash
# 1) Baseline
python -m worker.evals.run_eval          # e.g. faithfulness 0.83, precision 0.71

# 2) Ek change karo (sirf EK)   e.g. chunk_size 512 -> 256, re-ingest docs

# 3) Dobara
python -m worker.evals.run_eval          # precision 0.79? -> change acha tha. gira? -> revert.
```

**Apne numbers README mein table bana ke daalo** (baseline vs tuned). Interview mein: *"maine chunking 512 se 256 kiya to context precision 0.71 → 0.79 gaya par faithfulness stable raha — isliye 256 rakha."* Aisi ek line poore project ko engineer-grade bana deti hai. (Numbers aapke apne honge — jo aaye wahi bolo, yahi to imaandaari hai.)

---

## 4.6 "Kyun" cheat-sheet (Phase 3)

| Decision | 1-line defense |
|---|---|
| Langfuse pehle, baaki baad | Multi-step non-deterministic system bina traces ke debug = guessing |
| Drop-in OpenAI wrapper | 1-line change, har call auto-traced with tokens/cost/latency |
| MCP (direct function calls nahi) | Tools agent se decoupled — standard contract, tool badle to agent nahi (jaise RabbitMQ ne Node↔Python decouple kiya) |
| Ek external + ek internal tool | MCP ka full pattern dikhta hai, sirf "web search wrapper" nahi |
| stdio ab, HTTP production mein | Simple start; transport swap hai, code rewrite nahi — decoupling ka proof |
| Plan-execute (multi-agent swarm nahi) | Use-case ko supervisor-style workflow chahiye; swarm complexity bina value ke |
| Planner cap = 4, JSON-parse fallback | Bounded cost + LLM output pe kabhi blind trust nahi |
| 3 reference-free Ragas metrics | Ground-truth answers likhe bina chal jaate hain — pragmatic start |
| 10–15 curated golden questions | Quality > quantity; har question ek regression test hai |
| Eval on-demand, per-query nahi | LLM-as-judge ka cost — measurement free nahi hota |

---

## 4.7 Phase 3 ko interview mein kaise bechein

**One-liner (Phase 3 version):**
> *"Mera agent fully observable aur measured hai — Langfuse har node ka trace, token aur cost deta hai; tools MCP se decoupled hain; complex sawaalon ke liye plan-execute workflow hai; aur Ragas ka eval harness har change pe faithfulness/context-precision numbers deta hai, to main tuning eval-driven karta hoon, vibes-driven nahi."*

**Follow-ups + crisp jawab:**
- **"Faithfulness 0.85 ka matlab kya hai?"** → *Answer ke ~85% claims retrieved context se supported the — 15% unsupported, yaani potential hallucination. Ye LLM-as-judge se compute hota hai: answer ko claims mein tod ke har claim context se verify.*
- **"LLM-as-judge pe bharosa kaise?"** → *Perfect nahi hai — par consistent hai, isliye relative comparison (change se pehle vs baad) ke liye reliable. Absolute number se zyada delta pe dhyaan deta hoon, aur golden set ke sample manually bhi check karta hoon.*
- **"MCP overkill nahi 2 tools ke liye?"** → *2 tools ke liye haan, hota. Value contract mein hai: naya tool = server mein function + docstring, agent code untouched. Aur ye 2026 ka industry standard hai — main standard ke saath build karta hoon.*
- **"Multi-agent hai ye?"** → *Nahi — multi-step supervisor workflow hai (plan-execute). Independent negotiating agents is problem ke liye overkill hote; maine deliberately simple rakha.* (Ye jawab hi aapko un candidates se alag karta hai jo har cheez ko "multi-agent" bolte hain.)
- **"Evals CI mein kyun nahi?"** → *Plan hai — Phase 4 mein GitHub Actions ke saath eval-gate: PR pe golden set chale, faithfulness threshold se girey to fail. Abhi on-demand hai kyunki judge-calls ka cost hai.*

---

## 4.8 Checklist + aage kya

**Phase 3 checklist:**
- ☐ Langfuse dashboard pe full trace dikh raha (route → retrieve → grade → generate)
- ☐ `web` route pe real search results + URL citations aa rahe
- ☐ `get_job_status` tool MCP se call ho raha
- ☐ Comparison question pe plan → execute×N → combine trace
- ☐ `run_eval` se 3 metrics ke numbers + `last_run.csv`
- ☐ README: trace screenshot + eval numbers ki table

**Resume bullets ab unlock:**
- *Instrumented full agent observability with Langfuse — per-node traces, token usage, and cost per query*
- *Built MCP-based tool layer (external web search + internal DB tools), decoupling agent logic from tool implementations*
- *Implemented plan-execute orchestration for multi-part queries with bounded sub-question decomposition*
- *Set up a Ragas evaluation harness (faithfulness, context precision, answer relevancy) over a curated golden dataset, enabling eval-driven tuning*

**Aage — Chapter 5: Phase 4 — Productionize.** Ab sab kuch Docker mein pack hoga, Kubernetes pe chadhega (Deployments vs StatefulSets — Chapter 1 ka deployment diagram ab code banega), AI worker **queue depth pe HPA auto-scale**, aur GitHub Actions ka CI/CD (eval-gate ke saath). Ye chapter aapke "senior SDE" wale आधे resume ka proof hai — aur isi ke baad title officially *"Full-Stack SDE-II & AI"*.

> **Continue:** naya chat (zaroorat ho to), brief paste karo, bolo *"Chapter 5 likho"*.
