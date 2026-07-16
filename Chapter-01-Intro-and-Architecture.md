# Chapter 1 — Intro & Architecture

> **Agentic Document Intelligence Platform** — ek flagship project jo aapke resume ko *"Full-Stack SDE-II"* se *"Full-Stack SDE-II **& AI**"* banata hai. Ye chapter poore project ka *map* hai: hum kya bana rahe hain, kis cheez ke upar bana rahe hain, aur har badi decision ke peeche ka **kyun**.

---

## 1.1 Is ebook ka maqsad (aur is chapter ka)

Ye ebook ek *build manual* hai — ek hi deep, defendable project ko phase-by-phase khada karne ki guide. 10 shallow projects se behtar ek aisa project jise aap **interview mein 2 minute tak bina atke defend** kar sako. Yahi is poore plan ka core rule hai (Section 1.3).

Chapter 1 mein hum **code nahi likhenge**. Pehle *naqsha* clear karenge — kyunki agar architecture dimaag mein set ho gaya, to Chapter 2 se aage ka code khud-ba-khud samajh aayega. Is chapter ke baad aapko ye clear hoga:

- Hum exactly **kaunsa real problem** solve kar rahe hain, aur ye resume ke liye itna powerful kyun hai.
- Do architecture diagrams ka **har box kya kaam karta hai** — aur unhe *bolke* kaise samjhana hai.
- Pure tech stack ka **rationale** — har choice ka "ye hi kyun, koi aur kyun nahi".
- Project ka **4-phase journey** ek nazar mein.
- Sabse important: **"is project ko interview mein kaise bechna hai"** (Section 1.12).

---

## 1.2 Hum bana kya rahe hain (problem statement)

**Ek line mein:** ek aisा platform jahan company apne *apne documents* (PDF / Excel / CSV) upload kare, aur phir un documents se **sawaal pooche** — aur jawab mile **cited** (yaani "ye answer in documents ki in lines se aaya"), aur **agentic** (system khud decide kare ki kahan se data laana hai, kab tool use karna hai).

Iska technical naam: **Agentic RAG over enterprise documents.**

Ye problem 2026 ki **sabse zyada demanded enterprise AI use-cases** mein se ek hai. Har company ke paas invoices, contracts, reports, policy docs ka pahaad hai jise koi padhta nahi — aur "apne data se baat karo" wali zaroorat har jagah hai. Aapke liye ye aur bhi sahi fit hai kyunki:

- Aapne pehle **ERP invoice-sync system** ka full ownership liya hai → document/data pipelines ka real domain knowledge already hai.
- Aapka **Media Monitoring platform** (scrapers + Hugging Face sentiment) already prove karta hai ki aap AI ko production mein laga chuke ho.

Matlab ye project hawa mein nahi hai — ye aapke **already-real experience ke upar** khada hai. Interview mein jab poochenge "ye project kyun banaya", to jawab honesty se aata hai: *"mere ERP/document domain se naturally aaya, aur isne mere full-stack ko AI side se extend kiya."*

---

## 1.3 Sabse important rule: honesty > buzzwords

Ye line poore project ki **aatma** hai, isliye Chapter 1 mein hi pakka kar lo:

> **Sirf wahi claim karo jo aap 2 minute tak interview mein defend kar sako.**

Iska matlab:
- Resume pe "LangGraph" tabhi likhna jab aapne sach mein ek agent loop banaya ho aur bata sako ki *node kya tha, edge kya tha, state kaise flow hui*.
- "Kubernetes" tabhi jab aapne sach mein manifests likhe ho aur *Deployment vs StatefulSet ka farq* samjha sako.
- Koi bhi keyword jise aap reverse-explain nahi kar sakte = **resume se hata do**. Wo asset nahi, **landmine** hai.

Is project ka poora design isi rule ko serve karta hai: har phase ek skill-category ko **genuinely real** banata hai, faking ke through nahi.

---

## 1.4 Ek project, do skill-sets (ye project hi kyun)

Aapka target role saaf hai: **GenAI / AI Application Engineer** — yaani ek AI-capable full-stack engineer jo LLMs ke *upar* applications banata hai.

> ⚠️ Ye **ML Engineer track nahi hai.** Isliye PyTorch / TensorFlow / model training **skip** — un cheezon ki is profile mein zaroorat nahi. Hum model *train* nahi kar rahe, hum model ko *use* karke product bana rahe hain.

Is project ki sabse badi taqat: **ek hi project se aap dono skill-sets prove karte ho** —

| Skill-set | Is project mein kahan prove hota hai |
|---|---|
| **AI Engineer** | RAG, LangGraph agent loop, vector DB, embeddings, eval harness (Ragas + Langfuse), MCP tools |
| **Senior SDE** | Microservices, message queue, polyglot system, Docker → Kubernetes, HPA scaling, system design, CI/CD |

Yahi combination — *AI + senior backend/infra* — wo cheez hai jo **17 LPA se 22–24+ LPA** ki jump deta hai. Akela "AI" ya akela "full-stack" itna strong signal nahi deta; dono ek saath, ek defendable project mein, deta hai.

---

## 1.5 Architecture — do nazariye

Kisi bhi serious system ko hum **do alag lenses** se dekhte hain. Ye distinction interviews mein bhi bahut value karta hai, kyunki naye engineers dono ko mix kar dete hain:

1. **Logical / data-flow view** — *data kaise behta hai, kaun kis se baat karta hai.* (Diagram 1 / aapki Image 2)
2. **Deployment / runtime view** — *ye sab cheezein machine pe kaise chalti hain, scale aur survive kaise karti hain.* (Diagram 2 / aapki Image 1)

Ek hi system, do drawings. Pehle data-flow, phir deployment.

---

## 1.6 Diagram 1 — Logical / data-flow architecture

Ye diagram batata hai ki **ek request ka safar** kya hai. Sabse pehle yaad rakho ye **polyglot** system hai — teen logo ka theme:

> **Python = AI ka dimaag · Node/TypeScript = full-stack + infra ki reedh ki haddi · RabbitMQ = dono ke beech ka pul.**

Diagram ke colors bhi yahi bolte hain: **neela = Node/TypeScript**, **hara = Python**, **grey = infra/data**, **brown = external (paisa/internet)**.

Ab boxes:

- **Web dashboard (Next.js + AI SDK)** — user yahin se documents upload karta hai aur sawaal poochta hai. Vercel **AI SDK** isliye taaki LLM ka answer **stream** hoke aaye (ChatGPT jaisa token-by-token), pura answer aane ka wait na karna pade. Ye aapki *sabse badi real strength* hai.
- **API gateway (NestJS · auth, routing)** — ye **front door** hai. Authentication, request validation, routing — sab yahan. NestJS ek TypeScript framework hai jo **Node.js ke upar** chalta hai (Node = runtime, NestJS = uske upar ka opinionated framework — bilkul jaise FastAPI Python ke upar hai). Ye box aapki Node taqat ko resume ke center mein rakhta hai.
- **Postgres (app data + jobs)** — users, RBAC, document metadata, aur har **job ka status** ("processing / done / failed") yahan. Ye aapke pehle ke CRM experience se match karta hai.
- **RabbitMQ (message queue · async)** — **pul.** Gateway bhaari kaam khud nahi karta; wo ek *job* RabbitMQ mein daal deta hai aur user ko turant "processing" bol deta hai.
- **AI worker (LangGraph agent + RAG)** — ye **Python ka dimaag** hai (isliye hara). Queue se job uthata hai, document ko chunk karta hai, embeddings banata hai, retrieve karta hai, reason karta hai, aur answer banata hai.
- **Qdrant (Vector DB · embeddings)** — documents ke "meaning" yahan numbers (vectors) ki tarah store hote hain, taaki *similarity* se relevant chunks dhoonde ja sakein.
- **LLM API (external · embed + generate)** — actual embedding aur text-generation yahan se aata hai (brown = bahar, internet pe, paise wala).
- **Langfuse (tracing + evals)** — worker ka har step yahan trace hota hai (observability). Production-grade AI ka signal.

Ab **do flows** — yahi diagram ka asli content hai:

### Ingestion path (upload karna — async, bhaari kaam)
```
Dashboard upload
   → NestJS gateway job ko RabbitMQ mein push karta hai, aur turant "processing" return kar deta hai
      → Python AI worker job consume karta hai
         → document ko chunk karta hai
            → embeddings banata hai (LLM API)
               → Qdrant mein store
   (Postgres mein job status update hota rehta hai)
```
Iska fayda: 200-page PDF upload karne pe user ka browser **hang nahi hota**. Upload turant accept, processing background mein.

### Query path (sawaal poochna — agentic RAG)
```
Question → gateway → AI worker LangGraph agent loop chalata hai:
   retrieve (Qdrant se relevant chunks)
      → reason (kya ye kaafi hai? aur chahiye?)
         → optional tool call (MCP — jaise web search)
            → LLM se answer + citations generate
   → answer LIVE stream hoke dashboard pe wapas (WebSocket/SSE)
(Langfuse har step trace karta hai · Ragas quality measure karta hai)
```
Diagram mein wo upar ki **dashed line "live stream · WebSocket"** yahi hai — answer worker se seedha dashboard tak push hota hai.

### REST vs RabbitMQ vs WebSocket — teeno kyun? (⭐ favourite interview question)

Naye engineers sochte hain "ek hi to chahiye." Sach ye hai ki **teeno alag kaam karte hain**, aur teeno use hote hain:

| Protocol | Kaam | Kyun yahi |
|---|---|---|
| **REST** | Quick synchronous calls — upload submit karo, status check karo, chhota query | Simple, request-response, turant jawab chahiye wahan |
| **RabbitMQ** | Bhaari async pipeline | Node gateway ko Python worker se **decouple** karta hai; traffic spike **buffer** karta hai (load leveling); worker crash hone pe job **retry**; N workers laga ke **horizontal scale** |
| **WebSocket / SSE** | Live result / answer tokens browser tak **push** | Server ko client ko khud message bhejna hai (REST mein server bol nahi sakta) |

Ye ek line aapko bahut aage le jaati hai: *"REST request-response ke liye, queue heavy decoupled async ke liye, WebSocket server-push ke liye — main ne teeno isliye liye kyunki teeno alag problem solve karte hain."*

---

## 1.7 Diagram 2 — Deployment view (Docker → Kubernetes)

Ye doosra diagram **runtime** dikhata hai — wahi components, par ab "ye production mein kaise chalte aur scale karte hain" ke nazariye se. Sabse upar **Internet / users**, neeche **Kubernetes cluster** (dashed box). Cluster ke andar do tier:

### Stateless tier (Deployments)
Inka **apna koi permanent data nahi** hota, isliye inhe bina darr ke kill/scale/replace kar sakte ho:
- **Frontend — 1 replica**
- **API gateway — 2 replicas** (load baant-ne ke liye)
- **AI worker — HPA scaled** (Horizontal Pod Autoscaler) → queue mein jitne zyada jobs, utne zyada worker pods automatically. Spike aaya → workers badhe; quiet hua → workers ghate.

> **Kyun Deployment?** Stateless cheezein interchangeable hoti hain. Ek pod mar gaya, doosra utha do — kisi ko farq nahi padta.

### Stateful tier (StatefulSets + PVC)
Inka **data bachana zaroori** hai:
- **RabbitMQ + PVC**
- **Qdrant + PVC**
- **Postgres + PVC**

**PVC = Persistent Volume Claim** — ek disk jo pod ke restart/reschedule hone par bhi data ko **zinda rakhti hai**. Postgres ka pod mar ke wapas aaye to data gayab na ho — isiliye PVC.

> **StatefulSet vs Deployment** — ye exact difference interview mein zaroor poocha jaata hai. Short answer: *StatefulSet stable identity + apna persistent storage deta hai (databases, brokers ke liye); Deployment interchangeable stateless replicas ke liye.*

### Glue (cluster ko jodne wale parts)
- **Ingress controller** — cluster ka **single external entry point** + TLS. Bahar se aane wala traffic yahin land karta hai, phir sahi Service ko route hota hai.
- **Services** — internal **stable DNS + load balancing**. Gateway `rabbitmq-service` naam se baat karta hai, kisi badalte rehne wale IP se nahi.
- **External SaaS (cluster ke bahar):** **LLM API** aur **Langfuse** — ye aapke cluster mein nahi chalte, aap inke API call karte ho (diagram mein dashed/brown).

### Local → Cloud (zero rewrite)
Yahi K8s ka asli jaadू: **same YAML manifests** pehle locally **kind/minikube** (bilkul free) pe chalte hain, aur **same manifests** managed K8s (EKS/GKE) pe deploy ho jaate hain. Aapko paisa kharch kiye bina poori K8s skill prove karne deta hai.

---

## 1.8 Tech stack + har choice ka "kyun"

Stack **polyglot by design** hai. Har row ka "kyun" yaad rakho — wahi interview defense hai:

| Layer | Choice | Kyun (defense) |
|---|---|---|
| AI orchestration / agent loop | **Python + FastAPI + LangGraph** | LangGraph 2026 ka #1 in-demand keyword; stateful graph, checkpointing, looping, human-in-the-loop |
| Retrieval / document loaders | **LlamaIndex** | Sabse deep retrieval/ingestion module library (loaders, parsers) |
| Eval harness | **Ragas + Langfuse** | Ragas per-query metrics (faithfulness, relevancy, context precision); Langfuse har agent step trace. **Rare skill = differentiator** |
| Vector DB | **Qdrant** (primary) · pgvector (simple alt) | Qdrant: Rust speed, best filtering, 1 GB free, one `docker run`, K8s theme mein fit. pgvector tab valid jab ek system kam rakhna ho |
| Embeddings + LLM | **External LLM API** | embed + generate; model train karne ki zaroorat nahi |
| API / ingestion gateway | **Node/TS + NestJS** | Aapki strength; NestJS structure + built-in microservice transports (RabbitMQ/Kafka/gRPC) deta hai |
| Message broker | **RabbitMQ** | Cross-language (Python + Node) dono ke first-class clients; classic system-design component |
| Frontend dashboard | **Next.js + Vercel AI SDK** | Aapki sabse badi real strength; AI SDK se streaming UI |
| App data / metadata / RBAC / job status | **Postgres** | Aapke pehle ke CRM experience se match |
| Agent tool surface | **MCP (Model Context Protocol)** | Anthropic ka introduce kiya open standard; 2025 mein industry-wide adopt hua → 2026 resume pe strong, current keyword. Agent ko tools/data se standardized tarike se jodta hai |
| Infra | **Docker → Kubernetes** + **GitHub Actions** CI/CD | "Docker→K8s" ka proof + system-design overlap |

**NestJS clarification (poocha jaa sakta hai):** NestJS Node se *alag* nahi hai. **Node = runtime** (JS/TS chalata hai), **NestJS = uske upar ka opinionated TypeScript framework** (structure, dependency injection, microservice transports). Jaise Python pe FastAPI.

---

## 1.9 Polyglot kyun (do languages ka rationale)

Sawaal aayega: *"sab kuch ek hi language mein kyun nahi?"* Aapka jawab:

1. **AI hiring market Python-dominant hai.** LangGraph, LlamaIndex, Ragas — inka sabse mature ecosystem Python mein hai. AI brain ko Python mein rakhna market ke saath chalna hai, against nahi.
2. **Aapki real strength Node/TypeScript hai.** Gateway + frontend + infra wahan rakh ke aap apni *existing* taqat resume ke center mein rakhte ho — wo waste nahi hoti.
3. **Polyglot split khud ek demanded system-design skill hai.** "Right tool for right job", aur do languages ko **RabbitMQ se cleanly decouple** karna — ye senior-level signal hai. Interview mein ye *commitment ki kami* nahi, *maturity* dikhata hai.

Matlab polyglot koi majboori nahi — ye ek **deliberate, defendable design decision** hai.

---

## 1.10 Char phases ka overview (poora journey ek nazar mein)

Project **ek saath nahi** banta — phase-by-phase banta hai, aur **Phase 1–2 ke baad hi deployable/resume-ready** ho jaata hai taaki applications late na hon:

| Phase | Kya add hota hai | Timeline | Milestone |
|---|---|---|---|
| **1 — RAG core** | Node gateway + RabbitMQ + Python worker + Qdrant. Ingestion → embeddings → store → basic RAG query with citations | Week 1–2 | **Deployable ho jaata hai** |
| **2 — Agentic layer** | LangGraph agent loop, query routing (RAG vs web search), token optimization, caching | Week 3 | **Resume-ready ho jaata hai** |
| **3 — Orchestration + eval** | Multi-agent / multi-step workflow, MCP tools, Ragas + Langfuse | Week 4–5 | Quality + observability proof |
| **4 — Productionize** | Docker → Kubernetes, full microservices split, HPA scaling, GitHub Actions CI/CD | *(applying karte hue)* | Senior-SDE infra proof |

> 🎯 Rule: project ko **multi-month monster** mat banne do. Phase 1–2 ~3–4 hafte mein ready; Phase 3–4 interview dete hue add karo.

Har phase ka apna chapter aayega (Chapters 2–5).

---

## 1.11 Repo skeleton (thoda "commands")

Chapter 1 conceptual hai, par aage smooth chalne ke liye ek **monorepo skeleton** ab bana lo. Ye layout dono diagrams ko file-system pe map karta hai:

```
agentic-doc-intelligence/
├── apps/
│   ├── web/                 # Next.js + Vercel AI SDK (frontend)
│   ├── gateway/             # NestJS — auth, routing, queue producer (Node/TS)
│   └── worker/              # FastAPI + LangGraph — RAG/agent (Python)
├── packages/
│   └── shared-types/        # gateway ↔ web ke beech shared TS types
├── infra/
│   ├── docker/              # har service ka Dockerfile
│   ├── compose/             # docker-compose.yml (local dev: rabbitmq, qdrant, postgres)
│   └── k8s/                 # Kubernetes manifests (Phase 4)
│       ├── deployments/     # frontend, gateway, worker (stateless)
│       ├── statefulsets/    # rabbitmq, qdrant, postgres (+ PVC)
│       ├── services/
│       └── ingress/
├── .github/workflows/       # GitHub Actions CI/CD (Phase 4)
└── README.md                # live demo link + architecture diagrams (recruiter yahi pehle dekhega)
```

Bas folder structure abhi bana lo (khaali sahi):

```bash
mkdir -p agentic-doc-intelligence/{apps/{web,gateway,worker},packages/shared-types,infra/{docker,compose,k8s/{deployments,statefulsets,services,ingress}},.github/workflows}
cd agentic-doc-intelligence
git init
printf "# Agentic Document Intelligence Platform\n\n_Build in progress — see Chapter-by-chapter._\n" > README.md
git add . && git commit -m "chore: repo skeleton + architecture"
```

> README pehle din se rakho. Recruiters **GitHub-first screening** karte hain — ek deployed **live demo + clean README**, ek bare repo se hamesha jeet jaata hai.

---

## 1.12 Interview mein is project ko kaise bechein ⭐

Ye section poore chapter ka **payoff** hai. Project banana aadha kaam hai; usse *bolke bechna* baaki aadha.

### The 15-second one-liner (rata lo)
> *"Main ne ek agentic document-intelligence platform banaya — companies apne PDFs/Excels upload karti hain aur unhi se cited answers maangti hain. Ye ek polyglot microservices system hai: Python AI worker (LangGraph + RAG), NestJS gateway, RabbitMQ se decoupled, Qdrant vector DB, aur Docker→Kubernetes pe deployed."*

Ye ek line mein hi **AI + senior-SDE dono** signals chale jaate hain.

### The 2-minute walkthrough (structure)
1. **Problem** (15s) — enterprise docs ka pahaad, "apne data se baat karo" ki demand.
2. **Data flow** (40s) — Diagram 1 bol ke: upload → queue → worker chunk+embed → Qdrant; query → LangGraph retrieve→reason→answer → stream wapas.
3. **Ek hard decision** (40s) — *"REST + RabbitMQ + WebSocket teeno kyun"* (Section 1.6). Ye wo jagah hai jahan aap senior dikhte ho.
4. **Production angle** (25s) — Deployment view: stateless Deployments vs stateful StatefulSets+PVC, AI worker HPA-scaled on queue depth.

### Common follow-ups + crisp jawab
- **"Vector DB kyun, normal DB kyun nahi?"** → *Semantic similarity search ke liye. Keyword match nahi, meaning match chahiye — embeddings ko similarity se dhoondna Qdrant ka kaam hai.*
- **"Citations kaise aate hain?"** → *Retrieve kiye chunks ke saath unka source/metadata bhi rakhta hoon; LLM ko answer ke saath reference karne bolta hoon, phir worker un chunks ko response ke saath wapas bhejta hai.*
- **"Scale kaise karoge agar 1000 docs ek saath aaye?"** → *Gateway turant accept karke RabbitMQ mein daalta hai (load leveling); worker pods HPA se queue depth pe auto-scale.*
- **"Quality kaise pata ki answer sahi hai?"** → *Ragas se per-query metrics — faithfulness, context precision; Langfuse se har step ka trace.* (Ye answer bahut kam log de paate hain = aap stand out karte ho.)
- **"Tum ne model train kiya?"** → *Nahi — ye AI **application** engineering hai, model use karta hoon train nahi. Mera kaam orchestration, retrieval quality, aur production system hai.* (Honest aur role ke liye bilkul sahi.)

### Jo claim karoge wahi defend kar paoge (Section 1.3 wapas)
Har bullet jo resume pe jaaye, uska 2-minute explanation aapke paas ready ho. Jis term ka nahi hai, wo abhi mat likho — Chapter 8 ka glossary har term ka 2-min explanation dega.

---

## 1.13 Recap + aage kya

Is chapter mein:
- ✅ **Kya bana rahe hain** clear hua — agentic RAG over enterprise docs, aapke real domain pe khada.
- ✅ **Core rule** — honesty > buzzwords, har claim 2-min defendable.
- ✅ **Do diagrams** — logical data-flow (polyglot, ingestion + query path, REST/MQ/WebSocket) aur deployment view (K8s, stateless vs stateful, ingress/HPA/PVC).
- ✅ **Stack ka poora "kyun"**, polyglot rationale, 4-phase plan, repo skeleton.
- ✅ **Interview pitch** — one-liner, 2-min walkthrough, follow-up Q&A.

**Aage — Chapter 2: Phase 1 — RAG Core.** Wahan se haath gande honge: Node gateway + RabbitMQ + Python worker + Qdrant khada karenge, ingestion → embeddings → store → basic RAG query with citations. Phase 1 ke end mein system **deployable** ho jaayega.

> **Continue karne ke liye:** naya chat kholo (zaroorat pade to), brief paste karo, aur bolo *"Chapter 2 likho"*.
