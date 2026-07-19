# Chapter 5 — Dashboard (Next.js + Streaming UI)

> **Goal:** ab tak sab kuch `curl` se test ho raha tha. Is chapter mein hum wo cheez banayenge jo **recruiter/interviewer actually dekhega** — ek web dashboard jahan document upload hota hai, processing ka live status dikhta hai, aur sawaal ka jawab **ChatGPT-style token-by-token stream** hota hai, citations ke saath.
>
> Ye aapka **home turf** hai (Next.js), isliye yahan speed aayegi — par streaming UI wala part naya hoga, aur wahi is chapter ka asli seekhne wala hissa hai.

> **📖 Is chapter ka format (aapki request pe):** har code block ke baad **"Ye code kya kar raha hai"** section hai jo simple bhasha mein samjhata hai, aur naye/technical words ke liye 📖 **Jargon box** hai. Aage ke chapters mein bhi yahi format rahega.

---

## 5.1 Kya banega — 2 screens, 4 features

1. **Upload screen** — file choose karo → upload → live job status ("processing… → done ✓").
2. **Chat screen** — sawaal likho → agent ke **stages live dikhte hain** ("routing… retrieving… grading…") → answer **token-by-token** aata hai → neeche **citation cards** (kaunsi file, kaunsa chunk).

| ✅ Is chapter mein | ❌ Nahi (kyun) |
|---|---|
| Upload + status polling | Login/auth (Phase 4+ ka polish; demo ke liye zaroori nahi) |
| SSE stream consume karna (custom hook) | Chat history persistence (nice-to-have, core nahi) |
| Stage indicators + streaming answer | Dark/light themes, animations (time sink) |
| Citation cards | Multi-user workspaces (scope creep) |

> **Scope rule wahi hai:** demo-able core pehle. Ek recruiter 90 second dekhta hai — us 90 second mein "upload → poocho → live answer with citations" dikhna chahiye. Baaki sab decoration hai.

---

## 5.2 Pehle 5 jargon — jo poore chapter mein aayenge

📖 **Jargon box:**

- **SSE (Server-Sent Events):** ek tarika jisse server browser ko **ek hi HTTP connection pe lagataar messages bhejta rehta hai** (one-way: server → browser). Hamara gateway `/query/stream` pe yahi bhejta hai. Socho jaise radio broadcast — station bolta hai, aap sunte ho, aap wapas nahi bol sakte (uske liye alag request karni padti hai).
- **Stream / ReadableStream:** data jo **poora ek saath nahi**, **tukdon (chunks) mein** aata hai. Browser ka `ReadableStream` API in tukdon ko ek-ek karke padhne deta hai. Isi se hum answer ko aate-aate screen pe dikha paate hain.
- **Polling:** baar-baar server se poochna "ho gaya kya? ho gaya kya?" — har 2 second pe ek chhota request. Simple, thoda wasteful, par job-status jaise kaam ke liye bilkul kaafi.
- **CORS (Cross-Origin Resource Sharing):** browser ka ek **security rule** — ek website (localhost:3001) doosri website/port (localhost:3000) ko request tabhi bhej sakti hai jab doosra wala explicitly allow kare. Hum ise ek chalaki se **bypass** karenge (proxy) — aage samjhaya hai.
- **Client component (`'use client'`):** Next.js App Router mein by-default components **server pe** render hote hain (fast, static). Jis component ko **browser wali cheezein** chahiye — button clicks, state, streams — uske top pe `'use client'` likhna padta hai. Hamare saare interactive components client components honge.

---

## 5.3 Setup

```bash
cd apps
npx create-next-app@latest web --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd web
```

Prompts mein defaults theek hain. Ek conflict: gateway pehle se **port 3000** pe hai, to frontend ko **3001** pe chalayenge:

```json
// apps/web/package.json — "scripts" mein dev line badlo:
"dev": "next dev -p 3001",
```

**Ye setup kya kar raha hai:**
- `create-next-app` ek ready Next.js project banata hai. Flags ka matlab: `--app` = naya **App Router** use karo (folder-based routing, `src/app/` ke andar); `--src-dir` = code `src/` folder mein rahe (saaf structure); `--import-alias "@/*"` = imports mein `../../..` ki jagah `@/components/...` likh sakte ho.
- `-p 3001` sirf port badalta hai taaki gateway (3000) se takraye nahi.

📖 **Jargon box:**
- **App Router:** Next.js ka routing system jahan `src/app/chat/page.tsx` banate hi `/chat` URL ban jaata hai. Folder = route.
- **Tailwind:** CSS likhne ka shortcut system — classes se style karte ho (`className="p-4 rounded-lg"` = padding + rounded corners). Alag CSS files nahi likhni padti.

---

## 5.4 CORS ka masla — aur proxy wala clean solution

**Problem samjho:** frontend `localhost:3001` pe hai, gateway `localhost:3000` pe. Browser ke liye ye **do alag origins** hain. Frontend se gateway ko `fetch` maroge to browser bolega: *"CORS error — 3000 wale ne 3001 ko allow nahi kiya."*

**Do solutions hain:**
1. Gateway mein CORS enable karo (`app.enableCors()` in NestJS) — chalta hai, par production mein allowed-origins manage karna padta hai.
2. **Next.js rewrites (proxy)** — frontend apne hi origin pe request bhejta hai (`/api/...`), Next.js chupchaap use gateway pe forward kar deta hai. Browser ko doosra origin **dikhta hi nahi** = CORS ka sawaal hi khatam. ✅ Hum yahi karenge.

```typescript
// apps/web/next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/api/:path*",
        destination: "http://localhost:3000/:path*",   // gateway
      },
    ];
  },
};

export default nextConfig;
```

**Ye code kya kar raha hai:**
- `rewrites` Next.js ko bolta hai: *"jo bhi request `/api/kuch-bhi` pe aaye, use chupke se `http://localhost:3000/kuch-bhi` pe bhej do."*
- Matlab frontend code mein hum likhenge `fetch('/api/documents')` — browser samjhega same-origin request hai (koi CORS nahi), aur Next.js peeche se use gateway ke `/documents` pe pahuncha dega.
- Bonus: production mein sirf ye `destination` URL badlega (env var se), frontend code untouched.

📖 **Jargon box:**
- **Origin:** protocol + domain + port ka combo (`http://localhost:3001`). Teeno mein se ek bhi alag = alag origin.
- **Proxy:** ek beech ka aadmi jo aapki request aage forward karta hai. Yahan Next.js dev server hi proxy ban raha hai.
- **Rewrite:** URL ko andar-hi-andar badal dena, bina browser ko bataye (redirect mein browser ko naya URL dikhta hai, rewrite mein nahi).

---

## 5.5 API helper (`src/lib/api.ts`)

Saare backend calls ek jagah — components mein bikhre hue `fetch` nahi:

```typescript
// apps/web/src/lib/api.ts

export type Citation = {
  text: string;
  filename?: string;
  chunk_index?: number;
  document_id: string;
  score: number;
};

export type Job = {
  id: string;
  status: "processing" | "done" | "failed";
  filename?: string;
  error?: string | null;
};

export async function uploadDocument(file: File): Promise<{ jobId: string; documentId: string }> {
  const form = new FormData();
  form.append("file", file);
  const res = await fetch("/api/documents", { method: "POST", body: form });
  if (!res.ok) throw new Error(`Upload failed: ${res.status}`);
  return res.json();
}

export async function getJob(jobId: string): Promise<Job> {
  const res = await fetch(`/api/jobs/${jobId}`);
  if (!res.ok) throw new Error(`Status check failed: ${res.status}`);
  return res.json();
}
```

**Ye code kya kar raha hai:**
- Do **types** define kiye (`Citation`, `Job`) — ye TypeScript ko batate hain ki backend se aane wale data ka shape kya hai. Fayda: typo karo (`job.staus`) to editor turant laal underline dega, runtime pe surprise nahi.
- `uploadDocument`: file ko `FormData` mein daal ke bhejta hai — ye browser ka standard tarika hai file upload ka (wahi jo `curl -F` karta tha). Dhyaan do: `Content-Type` header **khud set nahi kiya** — `FormData` ke saath browser use automatically sahi set karta hai (boundary ke saath). Khud set karoge to upload toot jaata hai — common bug!
- `getJob`: simple GET — polling isi ko baar-baar call karegi.
- Dono mein `if (!res.ok) throw` — failed request ko **chupchaap ignore nahi** karte, error phenk do taaki UI use dikha sake.

📖 **Jargon box:**
- **FormData:** browser ka built-in object jo file + fields ko us format mein pack karta hai jo file-upload ke liye chahiye (multipart encoding).
- **`res.ok`:** `true` jab HTTP status 200–299 ho. `fetch` network-fail pe hi error deta hai, 500 pe nahi — isliye ye check khud karna padta hai.

---

## 5.6 Upload screen + status polling

```tsx
// apps/web/src/components/UploadCard.tsx
"use client";

import { useState, useRef, useEffect } from "react";
import { uploadDocument, getJob, type Job } from "@/lib/api";

export default function UploadCard({ onReady }: { onReady?: (documentId: string) => void }) {
  const [job, setJob] = useState<Job | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [busy, setBusy] = useState(false);
  const timer = useRef<ReturnType<typeof setInterval> | null>(null);

  // component hate/band ho to polling bhi band ho
  useEffect(() => {
    return () => { if (timer.current) clearInterval(timer.current); };
  }, []);

  async function handleFile(file: File) {
    setBusy(true);
    setError(null);
    try {
      const { jobId, documentId } = await uploadDocument(file);
      setJob({ id: jobId, status: "processing", filename: file.name });

      timer.current = setInterval(async () => {
        const j = await getJob(jobId);
        setJob(j);
        if (j.status !== "processing") {
          clearInterval(timer.current!);
          if (j.status === "done") onReady?.(documentId);
        }
      }, 2000);
    } catch (e) {
      setError(e instanceof Error ? e.message : "Upload failed");
    } finally {
      setBusy(false);
    }
  }

  return (
    <div className="rounded-xl border p-6 space-y-4">
      <h2 className="font-semibold text-lg">Upload a document</h2>

      <input
        type="file"
        accept=".pdf,.csv,.xlsx,.txt"
        disabled={busy}
        onChange={(e) => e.target.files?.[0] && handleFile(e.target.files[0])}
        className="block w-full text-sm"
      />

      {job && (
        <div className="text-sm">
          <span className="font-medium">{job.filename}</span>{" — "}
          {job.status === "processing" && <span className="text-amber-600">processing… ⏳</span>}
          {job.status === "done" && <span className="text-green-600">done ✓ (ask away!)</span>}
          {job.status === "failed" && <span className="text-red-600">failed: {job.error}</span>}
        </div>
      )}

      {error && <p className="text-sm text-red-600">{error}</p>}
    </div>
  );
}
```

**Ye code kya kar raha hai — flow ke hisaab se:**
1. User file choose karta hai → `handleFile` chalti hai → `uploadDocument` gateway ko file bhejta hai → gateway turant `{jobId, status: "processing"}` lauta deta hai (yaad karo — asli kaam RabbitMQ ke through background mein ho raha hai, Chapter 2).
2. Ab **polling** shuru: `setInterval` har **2 second** mein `getJob(jobId)` call karta hai — "ho gaya?". Jaise hi status `processing` se hat ke `done`/`failed` hua, `clearInterval` se poochna band.
3. `done` hone pe `onReady(documentId)` fire hota hai — parent page isse chat ko us document se jod sakta hai.
4. `useEffect` wala cleanup: agar user page chhod de polling ke beech, to timer bhi band ho jaaye — warna wo bhoot ban ke background mein chalta rahega (**memory leak**).

**Polling hi kyun, SSE/WebSocket kyun nahi (yahan)?** Kyunki job status ek **slow-changing, boring** cheez hai — 30-second ke process ke liye har 2 sec poochna bilkul theek hai, aur code 5 line ka hai. SSE hum wahan use karenge jahan uski asli zaroorat hai — answer streaming (agla section). *Right tool, right job — har jagah fancy tool nahi.*

📖 **Jargon box:**
- **State (`useState`):** component ki yaaddasht. `setJob(...)` karte hi React screen ko naye data ke saath dobara paint kar deta hai. Isi se "processing… → done ✓" apne aap update hota hai.
- **`useRef`:** ek dabba jisme kuch bhi rakh sakte ho jo re-render pe **survive** kare par render ko **trigger na** kare. Timer ka ID rakhne ki perfect jagah.
- **`useEffect` cleanup:** wo function jo component ke hatne (unmount) pe chalta hai — safai ka kaam, jaise timers band karna.
- **Memory leak:** jab program aisi cheez pakde rakhta hai jiski zaroorat khatam ho chuki (jaise bhoola hua timer) — dheere-dheere browser slow hota hai.

---

## 5.7 Streaming hook — is chapter ka dil ❤️

Ab sabse interesting part. Gateway `/query/stream` pe SSE bhejta hai (Chapter 3), is format mein:

```
event: stage
data: {"node":"route"}

event: token
data: {"t":"The total"}

event: done
data: {}
```

Browser ka built-in `EventSource` SSE ke liye bana hai, **par** wo sirf GET requests karta hai — hamein POST chahiye (question body mein jaata hai). Isliye hum `fetch` + `ReadableStream` se **khud SSE parse** karenge. Ye thoda manual hai — par isse aap streaming ko sach mein *samajh* jaoge,黑 box use nahi karoge.

```typescript
// apps/web/src/hooks/useAgentStream.ts
"use client";

import { useState, useCallback } from "react";
import type { Citation } from "@/lib/api";

export type StreamStatus = "idle" | "streaming" | "done" | "error";

export function useAgentStream() {
  const [answer, setAnswer] = useState("");
  const [stages, setStages] = useState<string[]>([]);
  const [citations, setCitations] = useState<Citation[]>([]);
  const [status, setStatus] = useState<StreamStatus>("idle");

  const ask = useCallback(async (question: string, documentId?: string) => {
    // purana result saaf karo
    setAnswer(""); setStages([]); setCitations([]); setStatus("streaming");

    try {
      const res = await fetch("/api/query/stream", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ question, documentId }),
      });
      if (!res.ok || !res.body) throw new Error(`Stream failed: ${res.status}`);

      const reader = res.body.getReader();
      const decoder = new TextDecoder();
      let buffer = "";

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });

        // SSE messages "\n\n" (khaali line) se alag hote hain
        const messages = buffer.split("\n\n");
        buffer = messages.pop() ?? "";   // aakhri (shayad adhoora) wapas buffer mein

        for (const msg of messages) {
          let event = "message";
          let data = "";
          for (const line of msg.split("\n")) {
            if (line.startsWith("event: ")) event = line.slice(7).trim();
            if (line.startsWith("data: "))  data  = line.slice(6);
          }
          if (!data) continue;
          const payload = JSON.parse(data);

          if (event === "stage")     setStages((s) => [...s, payload.node]);
          if (event === "citations") setCitations(payload);
          if (event === "token")     setAnswer((a) => a + payload.t);
          if (event === "done")      setStatus("done");
        }
      }
      setStatus((s) => (s === "streaming" ? "done" : s));
    } catch {
      setStatus("error");
    }
  }, []);

  return { ask, answer, stages, citations, status };
}
```

**Ye code kya kar raha hai — sabse zaroori explanation of this chapter:**

Socho server ek **chitthi tukdon mein bhej raha hai** — kabhi aadha shabd, kabhi dedh message ek saath. Network pe chunks ki koi guarantee nahi hoti ki wo message-boundaries pe katenge. Hamara kaam: tukde jodte jao, aur **jab bhi ek poora message ban jaaye, use process karo.**

1. **`reader.read()`** — stream se agla tukda (bytes) lo. `done: true` = server ne stream band kar diya.
2. **`decoder.decode(value, {stream: true})`** — bytes ko text banao. `{stream: true}` important hai: agar koi multi-byte character (जैसे ₹ ya हिंदी अक्षर) do chunks ke beech kat gaya, to decoder use yaad rakh ke agle chunk se joda dega. Ye bhoolo to kabhi-kabhi "�" dikhega.
3. **`buffer` + `split("\n\n")`** — SSE ka rule: har message ke baad **khaali line** aati hai. To buffer ko `\n\n` pe todo = poore messages mil gaye. **`messages.pop()`** — aakhri hissa shayad adhoora ho (agla chunk usse poora karega), use wapas buffer mein rakh do. *Yahi 2 lines poore parser ka magic hain.*
4. **`event:` / `data:` lines parse** — har message ke andar ye do lines hoti hain. `data` ko JSON parse karke event type ke hisaab se sahi state mein daalo.
5. **`setAnswer((a) => a + payload.t)`** — har token pichle answer mein **judta** hai. React har update pe screen repaint karta hai = typing effect apne aap.

**Functional update (`(a) => a + t`) hi kyun, `setAnswer(answer + t)` kyun nahi?** Kyunki tokens bahut tezi se aate hain — seedha `answer` variable use karo to wo **purana (stale)** ho sakta hai aur tokens kho jaayenge. `(a) => ...` form React se bolta hai "jo bhi *abhi latest* value hai, usme jodo" — race-safe. Ye ek classic React bug hai jo streaming mein turant pakda jaata hai.

📖 **Jargon box:**
- **Hook (`useXyz`):** React mein reusable logic ka packet — state + behavior ek function mein, jo koi bhi component use kar sake. Custom hook banana = "ye logic UI se alag hai" bolna.
- **Buffer:** ek temporary jama-karne-ki jagah — adhoore data ko tab tak rakhna jab tak wo poora na ho jaaye.
- **TextDecoder:** bytes (raw 0s/1s) ko readable text mein badalne wala converter.
- **Stale state:** state ki purani copy jo aapke haath mein reh gayi jabki asli value aage badh chuki. Functional updates isi se bachate hain.
- **`useCallback`:** function ko yaad rakh lo taaki har render pe naya na bane — chhota performance/stability polish.

---

## 5.8 Chat screen — sab jodo

```tsx
// apps/web/src/components/ChatBox.tsx
"use client";

import { useState } from "react";
import { useAgentStream } from "@/hooks/useAgentStream";

const STAGE_LABELS: Record<string, string> = {
  route: "Routing", retrieve: "Retrieving", grade: "Grading",
  rewrite: "Rewriting query", web_search: "Searching web",
  plan: "Planning", execute_sub: "Looking up", combine: "Combining",
  generate: "Writing answer", direct_answer: "Answering", cache_hit: "From cache ⚡",
};

export default function ChatBox({ documentId }: { documentId?: string }) {
  const [question, setQuestion] = useState("");
  const { ask, answer, stages, citations, status } = useAgentStream();

  function submit() {
    if (question.trim() && status !== "streaming") ask(question, documentId);
  }

  return (
    <div className="rounded-xl border p-6 space-y-4">
      {/* input */}
      <div className="flex gap-2">
        <input
          value={question}
          onChange={(e) => setQuestion(e.target.value)}
          onKeyDown={(e) => e.key === "Enter" && submit()}
          placeholder="Ask about your documents…"
          className="flex-1 rounded-lg border px-3 py-2"
        />
        <button
          onClick={submit}
          disabled={status === "streaming"}
          className="rounded-lg bg-black text-white px-4 py-2 disabled:opacity-50"
        >
          {status === "streaming" ? "Thinking…" : "Ask"}
        </button>
      </div>

      {/* stage pills — agent ki live soch */}
      {stages.length > 0 && (
        <div className="flex flex-wrap gap-2">
          {stages.map((s, i) => (
            <span key={i}
              className={`text-xs rounded-full border px-2 py-1 ${
                i === stages.length - 1 && status === "streaming"
                  ? "border-amber-500 text-amber-600 animate-pulse"
                  : "border-green-500 text-green-600"
              }`}>
              {STAGE_LABELS[s] ?? s} {i < stages.length - 1 || status !== "streaming" ? "✓" : "…"}
            </span>
          ))}
        </div>
      )}

      {/* streaming answer */}
      {answer && (
        <div className="whitespace-pre-wrap rounded-lg bg-gray-50 p-4 text-sm leading-relaxed">
          {answer}
          {status === "streaming" && <span className="animate-pulse">▍</span>}
        </div>
      )}

      {status === "error" && (
        <p className="text-sm text-red-600">Kuch galat ho gaya — dobara try karo.</p>
      )}

      {/* citations */}
      {status === "done" && citations.length > 0 && (
        <div className="space-y-2">
          <h3 className="text-sm font-semibold">Sources</h3>
          {citations.map((c, i) => (
            <div key={i} className="rounded-lg border p-3 text-xs">
              <div className="font-medium">
                [{i + 1}] {c.filename ?? "unknown"}
                {c.chunk_index != null && ` · chunk ${c.chunk_index}`}
                {" · "}score {c.score.toFixed(2)}
              </div>
              <p className="mt-1 text-gray-600 line-clamp-3">{c.text}</p>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

Aur page jo dono cards jodta hai:

```tsx
// apps/web/src/app/page.tsx
"use client";

import { useState } from "react";
import UploadCard from "@/components/UploadCard";
import ChatBox from "@/components/ChatBox";

export default function Home() {
  const [documentId, setDocumentId] = useState<string | undefined>();

  return (
    <main className="mx-auto max-w-2xl p-6 space-y-6">
      <h1 className="text-2xl font-bold">📄 Document Intelligence</h1>
      <UploadCard onReady={setDocumentId} />
      <ChatBox documentId={documentId} />
    </main>
  );
}
```

**Ye code kya kar raha hai — UX decisions ke saath:**

1. **Stage pills:** `stages` array mein jo-jo node complete hota gaya, uski pill banti gayi. **Aakhri pill amber + pulse** (abhi chal raha hai), baaki **green + ✓** (ho gaya). `STAGE_LABELS` internal naam ("execute_sub") ko insaani bhasha ("Looking up") mein badalta hai — user ko aapke function names nahi dikhne chahiye.
2. **Ye pills sirf sundar nahi hain — ye aapke agent ka *proof* hain.** Jab interviewer ke saamne "Routing ✓ → Retrieving ✓ → Grading ✓ → Rewriting query ✓ → Retrieving ✓ …" chalte dikhega, to Chapter 3 ka poora rewrite-loop **aankhon ke saamne** hoga. Demo mein yahi moment sabse zyada impress karta hai.
3. **`▍` cursor + `animate-pulse`:** chhota touch, bada feel — "abhi likh raha hai" wala ChatGPT-effect.
4. **`disabled={status === "streaming"}`:** stream ke beech doosra sawaal block — warna do streams ek saath states ko ladwa dengi. (Cancel karna ho to `AbortController` — nice-to-have exercise.)
5. **`whitespace-pre-wrap`:** LLM ke answer mein jo line-breaks hain wo preserve hote hain.
6. **Citations sirf `done` pe** — stream ke beech neeche cards kudte rehna distracting hai.
7. **Page-level wiring:** `UploadCard` jab `done` bole to `documentId` set → `ChatBox` ko mila → ab sawaal usi document ke scope mein (Chapter 2 ka Qdrant filter yaad hai? Yahi use ho raha hai).

📖 **Jargon box:**
- **Pill:** UI ki chhoti goli-shaped label (rounded badge). Status dikhane ka common pattern.
- **`line-clamp-3`:** text ko 3 lines pe kaat ke "…" laga do — citation cards ko chhota rakhta hai.
- **AbortController:** browser ka tarika chalti hui `fetch` ko beech mein cancel karne ka.

---

## 5.9 Vercel AI SDK — imaandaar baat 🟡

Brief ke stack mein "Next.js + **Vercel AI SDK**" likha tha. Ab sach:

**AI SDK ka `useChat` hook** streaming chat 5 line mein de deta hai — **par** wo apne **khud ke stream protocol** ki ummeed karta hai server se. Hamara gateway ek **custom SSE format** bhejta hai (stage events + citations + tokens) — kyunki hamein sirf chat nahi, **agent ke stages** bhi stream karne the, jo `useChat` ka standard use-case nahi hai.

To decision (aur yahi resume pe defend karna):
- **Custom hook likha** kyunki hamara stream custom hai — aur seedhi baat, ye zyada seekhne wala aur zyada impressive hai. "Maine SSE parser khud likha — buffering, partial messages, multi-byte characters handle karke" >> "maine useChat import kiya".
- Resume bullet mein "Vercel AI SDK" **tabhi likho agar** aap use kahin sach mein use karo (e.g. baad mein ek simple chat mode usse bana do). Warna likho: *"custom SSE streaming UI"* — jo 100% sach hai aur zyada strong hai.

**Honesty > buzzwords — stack list bhi isi rule ke neeche aati hai.** Brief update kar lena: AI SDK optional ho gaya, custom streaming primary claim ban gaya.

---

## 5.10 Test drive

Char cheezein ek saath chalni chahiye (4 terminals — ab aadat ho gayi hogi 😄):

```bash
# 1. Infra
cd infra/compose && docker compose up -d

# 2. Worker consumer          (apps/worker se)
python -m worker.consumer

# 3. Worker API               (apps/worker se)
uvicorn worker.api:app --port 8000

# 4. Gateway                  (apps/gateway se)
npm run start:dev

# 5. Frontend                 (apps/web se)
npm run dev                   # -> http://localhost:3001
```

**Browser mein test flow:**
1. `localhost:3001` kholo → PDF upload karo → "processing… ⏳" → kuch seconds mein "done ✓".
2. Sawaal poocho → pills chalte dekho → answer type hote dekho → Sources cards check karo.
3. **Rewrite loop dekhne ke liye:** jaan-boojh ke ajeeb phrasing wala sawaal — "Retrieving → Grading → Rewriting query → Retrieving" pills dikhengi. 🎬 **Iska screen-recording banao — README ka hero GIF yahi hai.**
4. Same sawaal dobara → "From cache ⚡" pill + instant answer = caching ka live proof.

---

## 5.11 "Kyun" cheat-sheet (Dashboard)

| Decision | 1-line defense |
|---|---|
| Rewrites/proxy (CORS enable nahi) | Browser ko cross-origin dikhta hi nahi = poora problem-class gayab; prod mein sirf destination env var badlega |
| Job status = **polling**, answer = **SSE** | Slow-changing status ke liye 2-sec poll kaafi + simple; token stream ke liye push zaroori — right tool, right job |
| `fetch` + manual SSE parse (EventSource nahi) | EventSource sirf GET karta hai; hamein POST body chahiye — to parser khud likha (buffer + `\n\n` split) |
| Functional state updates (`(a) => a + t`) | Fast tokens + stale state = kho jaate tokens; functional form race-safe hai |
| Stage pills | Agent ka internal reasoning user-visible proof ban jaata hai — demo ka sabse strong moment |
| Citations sirf `done` pe | Stream ke dauran layout kudna distracting |
| Custom hook (`useAgentStream`) | Streaming logic UI se alag — testable, reusable, clean |
| AI SDK claim conditional | Jo use nahi kiya wo resume pe nahi — custom SSE streaming zyada sachcha + zyada impressive claim hai |

---

## 5.12 Interview mein Dashboard ko kaise bechein

**One-liner:**
> *"Frontend Next.js mein hai — file upload with live job-status polling, aur answers ke liye maine custom SSE streaming client likha jo agent ke stages (routing, retrieval, grading, rewrites) live dikhata hai aur answer token-by-token render karta hai, citations ke saath."*

**Follow-ups + crisp jawab:**
- **"SSE parse karne mein tricky kya tha?"** → *Network chunks message boundaries pe nahi katte — to buffer rakha, `\n\n` pe split kiya, aakhri adhoora message wapas buffer mein. Aur `TextDecoder{stream:true}` taaki multi-byte characters chunks ke beech na tootein.* (Ye jawab dete hi clear ho jaata hai ki aapne sach mein banaya hai.)
- **"EventSource kyun nahi use kiya?"** → *Wo sirf GET supports karta hai; mera query POST body mein jaata hai. Fetch + ReadableStream se wahi kaam full control ke saath.*
- **"Status ke liye WebSocket kyun nahi?"** → *30-second job ke liye 2-second polling ka simplicity jeet gaya. Push wahan lagaya jahan zaroori tha — token streaming.*
- **"React mein streaming ka koi gotcha?"** → *Stale closures — tokens tezi se aate hain to functional updates zaroori hain, warna tokens drop hote hain.*
- **"Scale pe polling to bhaari padegi?"** → *Haan, bahut users pe. Tab job-status ko bhi SSE/WebSocket pe move karna ya RabbitMQ event se push karna sahi hoga — abhi ke scale pe polling ka simplicity sahi trade-off hai.* (Trade-off ko scale ke saath jodna = senior jawab.)

---

## 5.13 Checklist + aage kya

**Dashboard checklist:**
- ☐ Upload → processing → done ✓ flow chal raha
- ☐ Stage pills live update ho rahi (rewrite loop visible)
- ☐ Answer token-by-token, `▍` cursor ke saath
- ☐ Citation cards with filename + chunk + score
- ☐ Cache-hit pe "From cache ⚡"
- ☐ **Demo GIF record kiya** (README ka hero)

**Resume bullets ab unlock:**
- *Built a streaming dashboard in Next.js — custom SSE client rendering live agent stages and token-by-token answers with source citations*
- *Implemented async upload UX with job-status polling backed by the RabbitMQ ingestion pipeline*

**Aage — Chapter 6: Phase 4 — Productionize.** Ab poora system (5 processes jo abhi 5 terminals mein chal rahe hain 😅) Docker images banega, Kubernetes pe chadhega — Deployments vs StatefulSets, Services, Ingress, **HPA on queue depth** — aur GitHub Actions ka CI/CD. Chapter 1 ka deployment diagram ab YAML mein zinda hoga. 5 terminals → `kubectl apply -f infra/k8s/`.

> **Continue:** naya chat (zaroorat ho to), brief paste karo, bolo *"Chapter 6 likho"*.
