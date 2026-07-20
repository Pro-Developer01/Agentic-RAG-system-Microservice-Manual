# Chapter 6 — Phase 4: Productionize (Docker → Kubernetes → CI/CD)

> **Goal:** abhi aapka system **5 terminals** mein chal raha hai 😅 — infra compose mein, worker ke 2 process, gateway, frontend. Is chapter ke end mein poora system **ek command** se chalega: `kubectl apply -f infra/k8s/`. Beech mein: har service ki **Docker image**, Kubernetes ke **Deployments/StatefulSets/Services/Ingress** (Chapter 1 ka deployment diagram ab YAML banega), **queue depth pe auto-scaling (KEDA)**, aur **GitHub Actions** ka CI/CD.
>
> Ye chapter aapke resume ke **"senior SDE"** waale aadhe hisse ka proof hai. AI wala aadha Chapters 2–5 ne kiya; production-grade infra wala aadha yahan hota hai.

> **📖 Format wahi hai:** har code block ke baad **"Ye kya kar raha hai"** + naye words ke liye **Jargon box**.

---

## 6.1 Scope + roadmap

| ✅ Is chapter mein | ❌ Nahi (kyun) |
|---|---|
| Dockerfiles (worker, gateway, web) | Managed cloud K8s deploy (EKS/GKE) — same YAML, sirf paisa; end mein path bataya hai |
| Full docker-compose (verify step) | Service mesh, Helm charts (overkill for one project) |
| kind cluster + saare K8s manifests | Monitoring stack (Prometheus/Grafana) — mention only |
| KEDA se queue-depth auto-scaling | Multi-region, DR — interview talk, build nahi |
| GitHub Actions CI/CD (+ eval-gate) | Auth/TLS certificates (local mein self-signed ka jhanjhat skip) |

**Order:** Dockerize → compose se verify → K8s manifests → KEDA → CI/CD. Har step pichle pe khada hai.

📖 **Jargon box (chapter ke 6 sabse basic words pehle hi):**
- **Container:** ek app + uski saari zaroori cheezein (libraries, runtime) ek **sealed dabbe** mein pack. "Meri machine pe to chal raha tha" problem ka ilaaj — dabba har jagah same chalta hai.
- **Image:** container ka **recipe/blueprint** (frozen snapshot). Image se container *chalta* hai — jaise class se object banta hai.
- **Dockerfile:** wo file jisme image banane ke steps likhe hote hain (kaunsa base, kya copy karo, kya install karo, kaise start karo).
- **Kubernetes (K8s):** bahut saare containers ko **chalane, girne pe uthane, aur scale karne** wala manager. Aap *declare* karte ho "aisa chahiye", K8s use *maintain* karta hai.
- **Cluster / Node / Pod:** cluster = K8s ka poora setup; node = ek machine (asli ya virtual); pod = K8s ki sabse chhoti unit jo container(s) ko chalati hai. Pod ≈ "chalta hua container + thoda wrapping".
- **Manifest:** YAML file jisme aap K8s ko batate ho "mujhe ye chahiye" (kitne replicas, kaunsi image, kaunsa storage). `kubectl apply` = "ye manifests padho aur aisa kar do".

---

## 6.2 Step 1 — Dockerfiles (teen images)

### 6.2.1 Worker (Python) — ek image, do kaam

```dockerfile
# infra/docker/worker.Dockerfile
FROM python:3.12-slim

WORKDIR /app

# pehle sirf requirements copy — layer caching ka fayda (neeche samjhaya)
COPY apps/worker/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ab pura package
COPY apps/worker/worker ./worker

# default command: API. consumer ke liye K8s mein command override karenge.
CMD ["uvicorn", "worker.api:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Ye kya kar raha hai:**
1. `FROM python:3.12-slim` — base image: ek chhota Linux jisme Python already hai. `slim` variant chhota hota hai (kam size = fast pull/deploy).
2. **Requirements pehle, code baad mein — ye order jaan-boojh ke hai.** Docker har step ko ek **layer** ki tarah cache karta hai. Requirements badle bina code badloge (jo 95% time hota hai) to `pip install` wali slow layer **cache se** aa jayegi — build seconds mein. Ulta order rakhte to har code-change pe saari libraries dobara install hotin.
3. `--host 0.0.0.0` — **bahut important:** container ke andar `localhost` ka matlab "sirf container ke andar" hota hai. Bahar se (doosre pods se) traffic lena hai to `0.0.0.0` (sab interfaces) pe sunna padta hai. Ye bhoolna classic "container chal raha hai par connect nahi ho raha" bug hai.
4. **Ek image, do process:** consumer aur API ka code same hai, sirf start command alag. To ek hi image banayi; K8s mein consumer wala Deployment `command` ko override karega (`python -m worker.consumer`). Do images maintain karna = do build pipelines = bina wajah ka kaam.

📖 **Jargon box:**
- **Layer caching:** Docker har Dockerfile-step ka result save rakhta hai; agar step ka input nahi badla to dobara nahi chalata. Isi liye "kam badalne wali cheezein upar, zyada badalne wali neeche" rule hai.
- **`WORKDIR`:** container ke andar ka current folder set karta hai — aage ke commands isi mein chalenge.

### 6.2.2 Gateway (NestJS) — multi-stage build

```dockerfile
# infra/docker/gateway.Dockerfile

# ---- Stage 1: builder (bhaari — TypeScript compile) ----
FROM node:20-slim AS builder
WORKDIR /app
COPY apps/gateway/package*.json ./
RUN npm ci
COPY apps/gateway .
RUN npm run build

# ---- Stage 2: runner (halka — sirf chalane layak cheezein) ----
FROM node:20-slim
WORKDIR /app
COPY apps/gateway/package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/main.js"]
```

**Ye kya kar raha hai — multi-stage ka funda:**
1. **Stage 1 (builder):** saari dev-dependencies install (`npm ci`), TypeScript ko JavaScript mein compile (`npm run build` → `dist/`). Ye stage **moti** hai — compiler, types, sab kuch.
2. **Stage 2 (runner):** ekdum fresh chhota Node base → sirf **production dependencies** (`--omit=dev`) → aur builder se **sirf `dist/` folder utha lo** (`COPY --from=builder`). TypeScript compiler, source files, dev tools — kuch bhi final image mein nahi.
3. Result: final image chhoti (fast deploy, kam attack-surface). **Builder stage poori ki poori phenk di jaati hai** — sirf uska output aage aata hai. Ye pattern har compiled language ke liye same hai (Go, Java, Rust...).
4. `npm ci` (na ki `npm install`) — lockfile se **exact** versions install karta hai; CI/CD mein reproducible builds ke liye yahi sahi hai.

📖 **Jargon box:**
- **Multi-stage build:** ek Dockerfile mein kai `FROM` — pehle stages mein banao, aakhri mein sirf zaroori cheez rakho. "Build karne ke औज़ार ship mat karo" principle.
- **`npm ci`:** clean install — `package-lock.json` ko exactly follow karta hai, `node_modules` pehle delete karke. Machine-to-machine same result.

### 6.2.3 Web (Next.js) — standalone output

Pehle `apps/web/next.config.ts` mein ek line add karo:

```typescript
const nextConfig: NextConfig = {
  output: "standalone",              // <- NAYA: self-contained production build
  async rewrites() {
    return [{
      source: "/api/:path*",
      destination: `${process.env.GATEWAY_URL ?? "http://localhost:3000"}/:path*`,
    }];
  },
};
```

**Do changes, dono ka matlab:**
- `output: "standalone"` — Next.js build ke baad ek aisa folder banata hai jisme **server + sirf zaroori node_modules** hote hain. Poora `node_modules` (jo aksar 500MB+ hota hai) copy karne ki zaroorat nahi — image kaafi chhoti banti hai.
- Rewrite destination ab **env var se** aata hai — Chapter 5 mein hardcoded `localhost:3000` tha; K8s ke andar gateway ka address alag hoga (`http://gateway-service:3000`). **Ye rewrite Next.js ke server pe hota hai, browser pe nahi** — isliye cluster ka internal DNS naam yahan chal jaata hai, user ke browser ko kabhi dikhta hi nahi.

```dockerfile
# infra/docker/web.Dockerfile
FROM node:20-slim AS builder
WORKDIR /app
COPY apps/web/package*.json ./
RUN npm ci
COPY apps/web .
RUN npm run build

FROM node:20-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

**Ye kya kar raha hai:** wahi multi-stage pattern; standalone output ka `server.js` hi production server hai. `static` aur `public` alag se copy hote hain kyunki standalone unhe include nahi karta (CDN pe daalne ke liye alag rakhe jaate hain — hum simple rakh ke saath hi rakh rahe hain).

### 6.2.4 `.dockerignore` — bhoolna mana hai

```
# repo root pe .dockerignore
**/node_modules
**/.next
**/dist
**/.venv
**/__pycache__
**/.env
data/
.git
```

**Kyun:** `COPY` ke waqt Docker ye sab skip karega. `node_modules`/`.venv` copy hone se build **bahut** slow ho jaata hai, aur **`.env` image mein chala gaya to secrets image ke saath registry mein pahunch jaate hain** — security ka bada blunder. Secrets image mein *kabhi* nahi jaate; wo runtime pe inject hote hain (Section 6.4.2).

### Build karke dekho

```bash
# repo root se (context root hai kyunki Dockerfiles apps/ se copy karte hain)
docker build -f infra/docker/worker.Dockerfile  -t doc-intel/worker:dev .
docker build -f infra/docker/gateway.Dockerfile -t doc-intel/gateway:dev .
docker build -f infra/docker/web.Dockerfile     -t doc-intel/web:dev .
```

📖 **Jargon box:**
- **Build context (aakhri `.`):** wo folder jo Docker ko build ke liye bheja jaata hai — `COPY` ke saare paths isi ke relative hote hain. Hum root se build karte hain taaki `apps/...` paths kaam karein.
- **Tag (`-t name:version`):** image ka naam + version label. `:dev` abhi; CI mein git commit hash use karenge.

---

## 6.3 Step 2 — Full docker-compose (K8s se pehle ka verification)

K8s pe jaane se **pehle** poora system compose mein chala ke dekho — agar images mein bug hai to yahan pakadna 10x asaan hai (K8s debugging ke extra layers ke bina).

```yaml
# infra/compose/docker-compose.full.yml
services:
  rabbitmq:
    image: rabbitmq:3-management
    ports: ["5672:5672", "15672:15672"]
    volumes: [rabbitmq_data:/var/lib/rabbitmq]

  qdrant:
    image: qdrant/qdrant
    ports: ["6333:6333"]
    volumes: [qdrant_data:/qdrant/storage]

  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: docs
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ../db/init.sql:/docker-entrypoint-initdb.d/init.sql

  worker-api:
    image: doc-intel/worker:dev
    environment: &worker-env
      QDRANT_URL: http://qdrant:6333
      RABBITMQ_URL: amqp://guest:guest@rabbitmq:5672/
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/docs
      LLM_API_KEY: ${LLM_API_KEY}
      LANGFUSE_PUBLIC_KEY: ${LANGFUSE_PUBLIC_KEY}
      LANGFUSE_SECRET_KEY: ${LANGFUSE_SECRET_KEY}
      TAVILY_API_KEY: ${TAVILY_API_KEY}
    depends_on: [qdrant, rabbitmq, postgres]

  worker-consumer:
    image: doc-intel/worker:dev
    command: ["python", "-m", "worker.consumer"]     # <- command override
    environment: *worker-env
    volumes: [uploads:/data/uploads]
    depends_on: [rabbitmq, postgres, qdrant]

  gateway:
    image: doc-intel/gateway:dev
    environment:
      RABBITMQ_URL: amqp://guest:guest@rabbitmq:5672/
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/docs
      WORKER_URL: http://worker-api:8000
      UPLOAD_DIR: /data/uploads
    ports: ["3000:3000"]
    volumes: [uploads:/data/uploads]
    depends_on: [rabbitmq, postgres]

  web:
    image: doc-intel/web:dev
    environment:
      GATEWAY_URL: http://gateway:3000
    ports: ["3001:3000"]
    depends_on: [gateway]

volumes:
  rabbitmq_data:
  qdrant_data:
  postgres_data:
  uploads:
```

**Ye file kya sikha rahi hai — 4 badi cheezein:**

1. **`localhost` mar gaya, service-names zinda hue.** Compose har service ko ek network pe daal ke uske **naam ka DNS** bana deta hai — `postgres`, `rabbitmq`, `worker-api`. Ab `DATABASE_URL` mein `localhost` nahi, `postgres` hai. **Containers ke beech `localhost` kabhi kaam nahi karta** — har container ka apna localhost hota hai. Ye shift K8s mein bhi exactly aisa hi hoga (bas naam `postgres-service` jaisa hoga).
2. **`uploads` shared volume — ek chhupa hua masla solve hua.** Ab tak gateway file disk pe likhta tha aur worker wahi se padhta tha — dono host pe the to chal gaya. Containers alag-alag file-systems hain! To ek **shared volume** dono mein mount kiya (`/data/uploads`). Yaad hai Chapter 2 mein maine bola tha "Phase 4 mein ye shared volume banega"? Wahi moment ye hai. *(Production/cloud mein iska sahi jawab S3-type object storage hai — interview note, Section 6.8.)*
3. **YAML anchor (`&worker-env` / `*worker-env`)** — env vars ek jagah likho, dono worker services mein reuse. Copy-paste = future mein ek jagah update, doosri bhool — bugs ka ghar.
4. **`${LLM_API_KEY}`** — ye values compose ke `.env` file se aati hain (ya shell se). Secrets YAML mein hardcode **nahi** hote.

```bash
cd infra/compose
docker compose -f docker-compose.full.yml up
# browser: localhost:3001 -> upload -> ask -> sab chalna chahiye
```

Agar yahan sab chala — aapki images sahi hain. Ab K8s.

📖 **Jargon box:**
- **DNS:** naam → address ka phone-book. Compose/K8s services ke naam ka DNS khud manage karte hain.
- **`depends_on`:** start hone ka order — "pehle ye, phir main". (Note: ye sirf *start* order hai, "ready hone" ka wait nahi — production mein retry-logic/healthchecks se handle hota hai.)

---

## 6.4 Step 3 — Kubernetes (kind pe local cluster)

### 6.4.1 Cluster banao + images load karo

```bash
# kind install (ek baar): https://kind.sigs.k8s.io
kind create cluster --name doc-intel

kubectl cluster-info          # cluster zinda hai?

# kind ko hamari local images do (wo registry se pull nahi kar sakta)
kind load docker-image doc-intel/worker:dev  --name doc-intel
kind load docker-image doc-intel/gateway:dev --name doc-intel
kind load docker-image doc-intel/web:dev     --name doc-intel
```

**Ye kya kar raha hai:** `kind` (Kubernetes IN Docker) ek **poora K8s cluster ek Docker container ke andar** chala deta hai — free, disposable, laptop pe. `kind load` zaroori hai kyunki cluster normally images **registry** se kheenchta hai — hamari images abhi sirf local hain, to unhe haath se cluster mein daal rahe hain. CI/CD (Section 6.6) mein images registry mein push hongi aur ye step hat jayega.

📖 **Jargon box:**
- **kubectl:** K8s se baat karne wala command-line tool. `apply` (ye chahiye), `get` (dikhao), `logs`, `describe` (detail + events), `delete`.
- **Registry:** images ki library/dukaan jahan se clusters pull karte hain (Docker Hub, GHCR, ECR...).

### 6.4.2 Namespace + Config + Secrets

```yaml
# infra/k8s/00-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: doc-intel
---
# infra/k8s/01-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: doc-intel
data:
  QDRANT_URL:    "http://qdrant-service:6333"
  RABBITMQ_URL:  "amqp://guest:guest@rabbitmq-service:5672/"
  DATABASE_URL:  "postgresql://postgres:postgres@postgres-service:5432/docs"
  WORKER_URL:    "http://worker-api-service:8000"
  GATEWAY_URL:   "http://gateway-service:3000"
  UPLOAD_DIR:    "/data/uploads"
```

Secrets YAML mein commit **nahi** karte — command se banao:

```bash
kubectl create secret generic app-secrets -n doc-intel \
  --from-literal=LLM_API_KEY=$LLM_API_KEY \
  --from-literal=LANGFUSE_PUBLIC_KEY=$LANGFUSE_PUBLIC_KEY \
  --from-literal=LANGFUSE_SECRET_KEY=$LANGFUSE_SECRET_KEY \
  --from-literal=TAVILY_API_KEY=$TAVILY_API_KEY
```

**Ye kya kar raha hai:**
- **Namespace** = cluster ke andar ek alag kamra — hamari saari cheezein `doc-intel` naam ke kamre mein rahengi, baaki cluster se alag.
- **ConfigMap** = non-secret settings ka packet. Dekho URLs — `postgres-service`, `rabbitmq-service` — **ye K8s Services ke naam hain** jo hum abhi banayenge. Chapter 1 mein likha tha *"gateway `rabbitmq-service` naam se baat karta hai, IP se nahi"* — ye raha wo, ab asli.
- **Secret** = sensitive values ka packet, jo git mein kabhi nahi jaata. (By default ye sirf base64-encoded hota hai, encrypted **nahi** — production mein encryption-at-rest ya external vault use hota hai; interview mein ye jaanna plus hai.)

### 6.4.3 Stateful tier — StatefulSets + PVC

Postgres poora dikhata hoon; RabbitMQ/Qdrant **same pattern** hain (diffs neeche):

```yaml
# infra/k8s/10-postgres.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: doc-intel
spec:
  serviceName: postgres-service
  replicas: 1
  selector:
    matchLabels: { app: postgres }
  template:
    metadata:
      labels: { app: postgres }
    spec:
      containers:
        - name: postgres
          image: postgres:16
          env:
            - { name: POSTGRES_PASSWORD, value: "postgres" }
            - { name: POSTGRES_DB,       value: "docs" }
          ports: [{ containerPort: 5432 }]
          volumeMounts:
            - { name: pgdata, mountPath: /var/lib/postgresql/data }
  volumeClaimTemplates:                      # <- StatefulSet ki khaas cheez
    - metadata: { name: pgdata }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 1Gi } }
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  namespace: doc-intel
spec:
  selector: { app: postgres }
  ports: [{ port: 5432 }]
```

**Ye kya kar raha hai — 4 concepts ek saath:**
1. **StatefulSet** (Deployment nahi) kyunki Postgres ka **data zinda rehna chahiye**. StatefulSet pod ko stable identity (`postgres-0`) aur **apna personal storage** deta hai.
2. **`volumeClaimTemplates`** = har pod ke liye ek **PVC (Persistent Volume Claim)** auto-banao. PVC ek **storage ki demand-slip** hai: "mujhe 1Gi disk chahiye" — cluster use asli disk se poora karta hai. **Pod mare, reschedule ho — disk wahi rehti hai, data wahi rehta hai.** Chapter 1 ka "+PVC" wala box ab code hai.
3. **`selector`/`labels` ka rishta:** Service un pods ko traffic bhejti hai jinke labels uske selector se match karein. `app: postgres` label hi wo dhaga hai jo Service ko pod se jodta hai.
4. **Service = stable naam.** Pod ka IP har restart pe badal sakta hai; `postgres-service` naam hamesha sahi pod tak pahunchata hai (internal DNS). Isi naam ko ConfigMap ke URLs use kar rahe hain.

**RabbitMQ aur Qdrant** — bilkul yahi structure, sirf ye badlega: image (`rabbitmq:3-management` / `qdrant/qdrant`), port (5672 / 6333), mountPath (`/var/lib/rabbitmq` / `/qdrant/storage`), service naam (`rabbitmq-service` / `qdrant-service`). Inhe `11-rabbitmq.yaml` aur `12-qdrant.yaml` mein **khud likho** — pattern haath mein aa jayega. (Postgres `init.sql` ke liye: ek ConfigMap bana ke `/docker-entrypoint-initdb.d` pe mount karo, ya first boot ke baad `kubectl exec` se ek baar chala do — dono valid.)

📖 **Jargon box:**
- **ReadWriteOnce (RWO):** ye disk **ek node** ke pods hi mount kar sakte hain. Single-node kind mein sab ek hi node pe hai to chal jaata hai — multi-node production mein ye sochna padta hai (isi liye uploads ka sahi production jawab S3 hai).
- **`kubectl exec -it <pod> -- bash`:** chalte pod ke andar ghusna — debugging ka SSH.

### 6.4.4 Stateless tier — Deployments

Gateway poora; baaki same pattern (diffs neeche):

```yaml
# infra/k8s/20-gateway.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway
  namespace: doc-intel
spec:
  replicas: 2                                  # Chapter 1 diagram: "2 replicas"
  selector:
    matchLabels: { app: gateway }
  template:
    metadata:
      labels: { app: gateway }
    spec:
      containers:
        - name: gateway
          image: doc-intel/gateway:dev
          imagePullPolicy: IfNotPresent        # kind-loaded image use karo, pull mat karo
          envFrom:
            - configMapRef: { name: app-config }
            - secretRef:    { name: app-secrets }
          ports: [{ containerPort: 3000 }]
          volumeMounts:
            - { name: uploads, mountPath: /data/uploads }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 500m, memory: 512Mi }
      volumes:
        - name: uploads
          persistentVolumeClaim: { claimName: uploads-pvc }
---
apiVersion: v1
kind: Service
metadata:
  name: gateway-service
  namespace: doc-intel
spec:
  selector: { app: gateway }
  ports: [{ port: 3000 }]
```

Aur uploads ka shared PVC (ek baar):

```yaml
# infra/k8s/02-uploads-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: uploads-pvc
  namespace: doc-intel
spec:
  accessModes: ["ReadWriteOnce"]
  resources: { requests: { storage: 1Gi } }
```

**Ye kya kar raha hai:**
1. **Deployment** — stateless, interchangeable replicas. `replicas: 2` = do gateway pods; Service dono pe traffic **load-balance** karti hai. Ek pod maar do (`kubectl delete pod ...`) — K8s turant naya utha dega, users ko pata bhi nahi chalega. *Ye demo interview-story ke liye zaroor karke dekho.*
2. **`envFrom`** — poora ConfigMap + Secret ek saath env vars ban ke container mein aa jaata hai. Code ko farq nahi padta values kahan se aayin — wahi `.env` wala interface, source badal gaya.
3. **`resources` requests/limits** — request = "itna to chahiye hi" (scheduler isi se decide karta hai pod kis node pe fit hoga); limit = "isse zyada nahi milega" (cross kiya to throttle/restart). Ye likhna production-soch ka signal hai — bina iske ek bhookha pod poore node ki memory kha sakta hai.
4. **`uploads-pvc` gateway + worker-consumer dono mein mount hoga** — compose ke shared volume ka K8s version. Gateway file likhega, consumer padhega.

**Baaki Deployments — same pattern, ye diffs:**
- `21-worker-api.yaml`: image `doc-intel/worker:dev`, port 8000, service `worker-api-service`, uploads mount **nahi** chahiye.
- `22-worker-consumer.yaml`: image `doc-intel/worker:dev`, **`command: ["python", "-m", "worker.consumer"]`** (wahi override), uploads mount **chahiye**, **koi Service nahi** (ye requests receive nahi karta — queue se khud kaam uthata hai; Service sirf traffic-receivers ke liye hoti hai), `replicas: 1` (KEDA isi ko scale karega).
- `23-web.yaml`: image `doc-intel/web:dev`, port 3000, service `web-service`, sirf `GATEWAY_URL` env.

### 6.4.5 Ingress — ek darwaza

```bash
# kind ke liye nginx ingress controller (ek baar)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

```yaml
# infra/k8s/30-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: doc-intel-ingress
  namespace: doc-intel
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: web-service, port: { number: 3000 } }
```

**Ye kya kar raha hai:** Ingress = cluster ka **single front door**. Bahar ka saara HTTP yahan aata hai, rules ke hisaab se sahi Service pe jaata hai. Humne simple rakha: sab kuch `web-service` pe — kyunki frontend ka apna rewrite `/api/*` ko gateway pe bhej hi deta hai (Chapter 5 ka proxy ab cluster ke andar wahi kaam kar raha hai). Production mein yahin TLS certificate lagta hai (cert-manager se auto) — local pe skip.

### 6.4.6 Sab chala do

```bash
kubectl apply -f infra/k8s/
kubectl get pods -n doc-intel        # sab "Running" hone chahiye (1-2 min do)

# kind mein browser-access ke liye port-forward:
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80
# browser: http://localhost:8080  -> poora app!
```

**5 terminals → 1 command.** 🎉

Debugging ke teen dost yaad rakho: `kubectl logs -n doc-intel deploy/gateway` (kya print ho raha), `kubectl describe pod -n doc-intel <naam>` (events section sab raaz khol deta hai — image pull fail, crash loop, out-of-memory), `kubectl get events -n doc-intel --sort-by=.lastTimestamp` (kya-kya hua timeline mein).

---

## 6.5 Step 4 — Auto-scaling on queue depth (KEDA)

### Problem: normal HPA yahan fit nahi hota

📖 **HPA (Horizontal Pod Autoscaler):** K8s ka built-in scaler — "load badhe to pods badhao, ghate to ghatao". Par uska default signal **CPU usage** hai.

Hamare consumer ka bottleneck CPU **nahi** hai — wo zyadatar waqt **API calls ka intezaar** karta hai (embeddings, LLM). Socho: queue mein 500 jobs atke hain, par consumer ka CPU aaram se baitha hai (wo to bas network ka wait kar raha hai). CPU-based HPA ko lagega "sab theek hai" — aur queue badhti jayegi. **Sahi signal CPU nahi, RabbitMQ queue ki lambai hai.**

### Solution: KEDA

📖 **KEDA (Kubernetes Event-Driven Autoscaling):** ek open-source add-on jo K8s mein "event sources" (queues, streams, databases) dekh ke scale karta hai. Andar se wo HPA ko hi chalata hai — bas signal CPU ki jagah "queue mein kitne messages" ban jaata hai.

```bash
# KEDA install (ek baar)
kubectl apply --server-side -f https://github.com/kedacore/keda/releases/download/v2.17.1/keda-2.17.1.yaml
```

```yaml
# infra/k8s/40-keda-consumer.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-consumer-scaler
  namespace: doc-intel
spec:
  scaleTargetRef:
    name: worker-consumer            # kaunsa Deployment scale karna hai
  minReplicaCount: 1
  maxReplicaCount: 5
  triggers:
    - type: rabbitmq
      metadata:
        queueName: ingestion
        mode: QueueLength
        value: "10"                  # target: ~10 messages per pod
        host: amqp://guest:guest@rabbitmq-service.doc-intel:5672/
```

**Ye kya kar raha hai:**
1. `scaleTargetRef` — KEDA `worker-consumer` Deployment ke replicas ko control karega.
2. `value: "10"` — target hai **~10 messages per pod**. Queue mein 42 jobs? → KEDA chahega `ceil(42/10)` = 5 pods (max tak). Queue khaali? → wapas 1 (min tak).
3. `min 1, max 5` — floor aur ceiling. **Min 1 rakha, 0 nahi** — KEDA scale-to-zero kar sakta hai (paisa bachta hai), par tab pehla job naya pod start hone ka intezaar karta (cold start). Hamare demo ke liye responsiveness > woh bachat.
4. `host` mein `.doc-intel` suffix — KEDA apne namespace se hamari service tak full DNS naam se pahunchta hai.
5. Ye **exactly** Chapter 1 ke diagram ka "AI worker — HPA scaled" box hai — ab zinda.

**Live demo (interview ka sabse mazedaar moment):**

```bash
# ek terminal mein watch lagao:
kubectl get pods -n doc-intel -w

# doosri taraf dashboard se 15-20 documents jaldi-jaldi upload karo
# -> consumer pods 1 se 4-5 hote dikhenge; queue khaali hote hi wapas 1
```

**Iska screen-recording banao.** "Queue bhari → pods bade → kaam khatam → pods ghate" apni aankhon se dikhana — auto-scaling ka isse achha proof nahi hota. README ka doosra hero GIF yahi hai.

---

## 6.6 Step 5 — CI/CD (GitHub Actions)

📖 **CI/CD:** **CI (Continuous Integration)** = har push pe code automatically test/build ho — "maine kuch toda to nahi?" ka automatic jawab, insaan ke yaad rakhne pe depend nahi. **CD (Continuous Delivery)** = passing code se deploy-ready artifacts (hamari images) automatically ban ke registry mein pahunchna.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push: { branches: [main] }
  pull_request:

env:
  IMAGE_PREFIX: ghcr.io/${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # --- Gateway: lint + build check ---
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: apps/gateway/package-lock.json
      - run: npm ci && npm run lint && npm run build
        working-directory: apps/gateway

      # --- Worker: import/syntax sanity ---
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: |
          pip install -r requirements.txt
          python -m compileall worker
        working-directory: apps/worker

  build-and-push:
    needs: test                                  # test fail -> images nahi banengi
    if: github.ref == 'refs/heads/main'          # sirf main pe push hone par
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    strategy:
      matrix:
        service: [worker, gateway, web]
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: infra/docker/${{ matrix.service }}.Dockerfile
          push: true
          tags: |
            ${{ env.IMAGE_PREFIX }}/${{ matrix.service }}:${{ github.sha }}
            ${{ env.IMAGE_PREFIX }}/${{ matrix.service }}:latest
```

**Ye kya kar raha hai:**
1. **Do jobs, ek chain:** `test` pehle chalti hai (gateway lint+build, worker compile-check); `build-and-push` **sirf tab** jab test pass ho (`needs: test`) **aur** branch `main` ho. PR pe sirf test chalta hai — contributor ko feedback milta hai, par images nahi banti (PR merge se pehle registry ganda nahi hota).
2. **`strategy.matrix`** — ek job-definition, teen services, **parallel** runs. Copy-paste ke bina 3 pipelines.
3. **GHCR + `GITHUB_TOKEN`** — GitHub ki apni registry (`ghcr.io`); token GitHub har run mein khud deta hai — koi manual secret setup nahi.
4. **Do tags kyun:** `github.sha` (exact commit ki image — **rollback** ke liye: "us wale commit ki image pe wapas jao", ambiguity zero) + `latest` (local convenience). Production deploy hamesha **sha-tag** se — `latest` aaj kuch, kal kuch aur ho sakta hai.
5. **Eval-gate (Chapter 4 ka promise):** poora agent-stack CI mein khada karna bhaari hai, aur Ragas ke LLM-judge calls ka **har run pe paisa** lagta hai. Pragmatic design: eval ko **manual-trigger** workflow banao (`on: workflow_dispatch`) jo aap release se pehle chalate ho. *"Eval CI mein automatic isliye nahi — har push pe judge-LLM cost justify nahi hoti; release-gate ke roop mein manual rakha"* — ye reasoning khud ek ready interview answer hai.

📖 **Jargon box:**
- **Workflow / job / step:** workflow = poori pipeline file; job = ek machine pe chalne wala kaam ka block; step = job ke andar ek command/action.
- **`workflow_dispatch`:** GitHub UI mein "Run workflow" button — manually trigger hone wala workflow.
- **Rollback:** kharab deploy ko turant pichle achhe version pe wapas le jaana. SHA-tagged images ise 1-command kaam bana deti hain.

---

## 6.7 Cloud path (jab paisa/zaroorat ho — abhi sirf jaan lo)

Local kind se managed K8s (EKS/GKE) tak ka rasta chhota hai, kyunki **manifests same rehte hain**:
1. Cloud pe cluster banao (EKS/GKE console ya terraform).
2. `kind load` hatao — cluster images **GHCR se pull** karega (bas `imagePullPolicy` aur image names `ghcr.io/...` kar do, jo CI already push kar raha hai).
3. PVCs cloud ki disks pe automatically map ho jayenge (storage class).
4. Ingress ko cloud ka load balancer + cert-manager se TLS milega.
5. Uploads PVC → **S3/object storage** (multi-node ka sahi jawab).

Ye 5-point list interview mein "production kaise le jaoge?" ka ready jawab hai — aur imaandaari se bol sakte ho ki local pe poora chala ke rakha hai, cloud sirf hosting ka farq hai.

---

## 6.8 "Kyun" cheat-sheet (Phase 4)

| Decision | 1-line defense |
|---|---|
| Requirements/package.json pehle COPY | Layer caching — code-change pe dependency-install skip, builds seconds mein |
| Multi-stage builds | Build tools ship nahi hote — chhoti, secure images |
| Ek worker image, command override | Same code, do process — do images = duplicate pipelines bina wajah |
| Compose full-stack pehle, K8s baad | Image bugs ko K8s ke extra layers ke bina pakdo — debugging 10x asaan |
| StatefulSet + PVC vs Deployment | Data walon ko stable identity + apni disk; stateless disposable replicas |
| ConfigMap + Secret alag | Config git mein theek; secrets kabhi nahi — runtime injection |
| resources requests/limits | Scheduler ko sizing + ek pod poora node na khaye |
| Uploads = shared PVC (local) / S3 (prod) | RWO single-node pe chalta hai; multi-node ka sahi jawab object storage |
| KEDA, CPU-HPA nahi | Consumer IO-bound — sahi signal queue depth hai, CPU jhooth bolta hai |
| KEDA min=1 (0 nahi) | Scale-to-zero ka cold-start pehle job ko latkata |
| Deploy by SHA tag | Exact, unambiguous rollback; `latest` bharosemand nahi |
| Eval-gate manual dispatch | LLM-judge cost har push pe nahi; release-gate sahi jagah |

---

## 6.9 Phase 4 ko interview mein kaise bechein

**One-liner (final form):**
> *"Poora system containerized hai aur Kubernetes pe chalta hai — stateless tier (frontend, gateway, workers) Deployments mein, data tier (Postgres, RabbitMQ, Qdrant) StatefulSets + PVCs mein, ek Ingress ke peeche. AI worker KEDA se RabbitMQ queue-depth pe auto-scale hota hai, aur GitHub Actions har push pe test chala ke SHA-tagged images GHCR mein push karta hai. Local kind cluster aur cloud — same manifests."*

**Follow-ups + crisp jawab:**
- **"Deployment vs StatefulSet — kab kya?"** → *Jiska apna data/identity nahi (maar ke naya utha do, farq nahi) = Deployment. Jise stable naam + apni disk chahiye (DBs, brokers) = StatefulSet + PVC.*
- **"CPU-based HPA kyun nahi?"** → *Consumer IO-bound hai — LLM/embedding calls ka wait karta hai. Queue mein 500 jobs, CPU idle — CPU-HPA ko kuch nahi dikhega. Sahi metric queue length hai; KEDA wahi deta hai.*
- **"Pod mar jaaye to?"** → *Stateless: ReplicaSet turant naya, Service route kar deti hai — user-invisible. Consumer mid-job mara: unacked message RabbitMQ wapas queue mein daal deta hai — at-least-once (Chapter 2 ka manual-ack design yahin paisa vasool hota hai). Stateful: pod naya, PVC wahi — data safe.*
- **"Cloud pe kaise jayega?"** → *(Section 6.7 ke 5 points.)*
- **"Secrets kaise handle kiye?"** → *K8s Secrets, git se bahar, runtime injection. Aur main jaanta hoon default Secret sirf base64 hai — production mein at-rest encryption ya Vault/cloud secret-manager.* (Ye "main jaanta hoon iski limitation" wala hissa hi senior signal hai.)
- **"Kya improve karoge?"** → *Uploads → S3 (multi-node); liveness/readiness probes; Prometheus + Grafana monitoring; deploy-step GitOps (ArgoCD). Deliberately phased — core pehle, polish roadmap pe.*

---

## 6.10 Checklist + aage kya

**Phase 4 checklist:**
- ☐ Teen images build (worker/gateway/web)
- ☐ `docker-compose.full.yml` pe poora app end-to-end
- ☐ `kubectl apply -f infra/k8s/` → sab pods Running
- ☐ Port-forward → browser mein full flow (upload → ask → stream)
- ☐ Pod delete karke self-healing apni aankhon se dekha
- ☐ KEDA scaling demo recorded (1 → N pods → 1)
- ☐ GitHub Actions green ✓, images GHCR pe

**Resume bullets ab unlock (sab defendable):**
- *Containerized a polyglot microservices system (Node, Python, Next.js) with multi-stage Docker builds*
- *Deployed on Kubernetes — Deployments for stateless services, StatefulSets + PVCs for Postgres/RabbitMQ/Qdrant, single Ingress entry*
- *Implemented event-driven autoscaling of AI workers on RabbitMQ queue depth using KEDA*
- *Built CI/CD with GitHub Actions — tests gate multi-service image builds, SHA-tagged and pushed to GHCR*

**🎉 Bada milestone:** chaaron phases complete. Ab title officially **"Full-Stack Software Engineer (SDE-II) & AI"** — aur har shabd 2-minute defendable hai.

**Aage — Chapter 7: System-Design Story.** Ab is bane-banaye project ko **"design a document Q&A system" wale interview answer** mein badlenge — structured walkthrough (requirements → estimates → design → deep-dives), trade-off table, aur wo 5 sawaal jo interviewer zaroor poochega. Aapka project hi aapka best case-study hai — bas use *interview ki bhasha mein bolna* seekhna hai.

> **Continue:** naya chat (zaroorat ho to), brief paste karo, bolo *"Chapter 7 likho"*.
