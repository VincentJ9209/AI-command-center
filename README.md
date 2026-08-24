# AI Command Center｜AI 任務中控

> **Python Backend × AI Application × PostgreSQL × Background Execution**

以 LINE 作為自然語言任務入口，透過 FastAPI 驗證 Webhook、將 Task 持久化到 PostgreSQL，快速 ACK 後交由背景 Worker 執行 OpenAI 任務，最後保存結果並回傳 LINE 通知。

目前狀態：**Family Alpha / Real E2E Verified / Development Paused for Skill Consolidation**

---

## 問題定義｜Problem

外部訊息接入 AI API 看似簡單，但實際系統需要處理：

- Webhook 來源是否可信；
- 同一事件重複 Delivery 時不能重複建立任務；
- AI 執行時間較長，Webhook 不能同步等待；
- 任務狀態、結果與錯誤需要可追蹤；
- 多個 Worker 同時執行時，同一 Task 只能被成功 Claim 一次；
- Background Worker 不應沿用 Web Request 的 Database Session；
- AI provider、通知渠道與背景執行機制需要保持清楚邊界。

本專案將這些問題整理為一條可驗證的 Task Lifecycle，而不是把 Webhook 直接綁在一次模型呼叫上。

---

## 系統架構｜Architecture

```text
LINE User
  ↓
LINE Messaging API
  ↓
HTTPS Webhook
  ↓
HMAC-SHA256 Signature Verification
  ↓
Event Parsing / Command Router
  ↓
PostgreSQL Task Persistence
  ↓
LINE ACK
  ↓
JobDispatcher
  ↓
Background Worker
  ↓
Atomic Task Claim
  ↓
OpenAI Responses API
  ↓
Persist Result / Audit Event
  ↓
COMPLETED / FAILED
  ↓
LINE DONE / FAILED
```

Webhook 在 Task 成功持久化後即可快速回覆 ACK，不等待 AI 任務完成。

---

## 核心工程設計｜Key Engineering Decisions

### 1. Webhook 驗證與快速 ACK

LINE Webhook 先透過 **HMAC-SHA256** 驗證來源，再解析事件並建立 Task。  
Task 持久化後立即回覆 ACK，將長時間 AI 工作移出 request lifecycle。

### 2. Persistent Task Lifecycle

Task 狀態以 PostgreSQL 保存並留下 audit event：

```text
RECEIVED
  ↓
RUNNING
  ↓
COMPLETED / FAILED
```

系統同時保留需要人工處理時使用的 `WAITING_APPROVAL` 狀態。

### 3. Idempotency

`line_message_id` 使用唯一性約束，避免 LINE 重複 Delivery 造成同一訊息被重複建立與執行。

### 4. Atomic Claim

Background Worker 執行前先在資料庫層 Claim Task。  
只有成功 Claim 的 Worker 能將 Task 從 `RECEIVED` 推進到 `RUNNING`，降低並行執行下的重複工作風險。

### 5. Worker Owns Its Database Session

`JobDispatcher` 僅傳遞 `task_id`。  
Worker 自行建立與關閉 Database Session，避免 Webhook Request Session 跨 Thread 共用。

### 6. Dispatcher Abstraction

目前 local runtime 使用 `ThreadPoolExecutor`，但 Worker 與 Dispatcher 之間透過明確介面分離：

```text
JobDispatcher
    ↓
TaskJobWorker
```

未來若真實需求需要 durable delivery，可替換為外部 Queue，而不必重寫核心 Task Worker。

---

## Verified Evidence｜已驗證成果

- FastAPI application runtime
- `GET /health`
- `GET /ready`
- LINE Webhook HMAC-SHA256 signature verification
- LINE event parsing / routing
- PostgreSQL Task persistence / lifecycle / audit events
- Duplicate Webhook Delivery protection
- JobDispatcher + local background worker
- Worker-owned Database Session
- Atomic Task Claim
- OpenAI Responses API integration
- LINE ACK / DONE / FAILED / ACTION_REQUIRED notifications
- Docker / Docker Compose
- Versioned SQL migration
- Application tests + PostgreSQL integration tests in GitHub Actions
- **Real LINE → HTTPS Webhook → FastAPI → PostgreSQL → Background Worker → OpenAI → LINE E2E PASS**
- Latest verified Task reached **COMPLETED**

Latest verified main reference: `df615df` — runtime lifecycle hardening + lean CI.

---

## 技術棧｜Tech Stack

**Backend**  
`Python` · `FastAPI` · `SQLAlchemy`

**Data**  
`PostgreSQL`

**AI / Integration**  
`OpenAI Responses API` · `LINE Messaging API` · `HMAC-SHA256`

**Execution / Delivery**  
`ThreadPoolExecutor` · `Docker` · `Docker Compose` · `GitHub Actions`

**Engineering Concepts**  
`Idempotency` · `Task Lifecycle` · `Atomic Claim` · `Concurrency Control` · `Resource Ownership` · `Versioned Migration`

---

## 本機執行｜Local Development

由 `.env.example` 建立本機 `.env`：

```powershell
Copy-Item .env.example .env
python -m pip install -e ".[dev]"
pytest -q
```

PostgreSQL integration test 使用專用測試資料庫：

```powershell
docker compose -f docker-compose.test.yml up -d
$env:POSTGRES_TEST_DATABASE_URL="postgresql+psycopg://postgres:postgres@localhost:55432/ai_command_center_test"
pytest -q
docker compose -f docker-compose.test.yml down
```

Runtime：

```powershell
docker compose up -d --build
docker compose ps
```

主要 Endpoint：

```text
GET  /health
GET  /ready
POST /webhooks/line
```

---

## 專案邊界｜Current Boundary

目前 Local Background Execution 使用 `ThreadPoolExecutor`。

這個版本**沒有宣稱**：

- Durable Queue / guaranteed delivery
- Multi-instance high availability
- Horizontal worker scaling
- Dead Letter Queue
- 24/7 cloud production operation

目前開發刻意停在 **Family Alpha + Real E2E Verified**。  
Queue、retry policy、DLQ、observability 或 horizontal scaling，只有在 Family Alpha 回饋、實際部署需求或明確 JD / portfolio gap 出現時才重新評估。

---

## Portfolio Role｜作品集定位

這個專案主要證明：

> **Python Backend + AI Application Integration：把外部訊息、資料庫、背景執行與 AI provider 串成可追蹤、可驗證的任務生命週期。**

它補足一般單次 Chatbot / API Demo 較少呈現的：

- Webhook security boundary
- Persistence
- Idempotency
- Background execution
- Concurrency control
- Database session ownership
- E2E verification
- Production-readiness thinking
