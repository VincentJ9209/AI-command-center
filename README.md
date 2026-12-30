# AI Command Center｜AI 任務中控

從 LINE 傳一句話，就能建立 AI 任務，完成後在 LINE 收到結果。

這個專案處理 AI 接進訊息系統時常見的問題：回應太慢、事件重送、任務不知道跑到哪裡。目前為家用 Alpha 版，實機流程已走通，開發暫停。

[快速開始](#快速開始) ・ [系統架構](#系統架構) ・ [設計取捨](#設計取捨) ・ [限制](#限制) ・ [設計文件](#文件)

## 核心能力

### ✅ 已完成

- **來源驗證**：以 HMAC-SHA256 檢查 LINE Webhook 簽章。
- **先回覆、後執行**：任務存入 PostgreSQL 後立即回覆，AI 工作交給背景 Worker。
- **重複事件防護**：LINE 重送同一則訊息時，不會再建立一筆任務。
- **單次領取**：多個 Worker 同時搶同一任務時，只有一個能開始執行。
- **狀態可追蹤**：每次狀態變更都留下事件紀錄，完成或失敗會通知使用者。

### 🚧 開發中

- **人工核准**：等待核准的狀態、判斷規則與通知已寫好。目前路由把所有訊息都當成分析任務，實際使用時還不會進入核准流程，也還沒有核准後的續行操作。

## 快速開始

需要 Docker、LINE Messaging API 頻道與 OpenAI API key。LINE 只接受 HTTPS Webhook，本機測試時需另備對外網址。

```bash
# 建立環境變數檔，填入 LINE 與 OpenAI 設定
cp .env.example .env

# 啟動
docker compose up -d --build

# 確認服務與資料庫連線
curl http://localhost:8080/ready
```

LINE Webhook 路徑為 `/webhooks/line`。

<details>
<summary><b>進階用法</b>：執行測試</summary>

<br>

需要 Python 3.12 以上：

```bash
# 安裝
python -m pip install -e ".[dev]"

# 測試；沒有設定 POSTGRES_TEST_DATABASE_URL 時，會略過 2 項資料庫測試
pytest -q
```

資料庫整合測試使用獨立的測試資料庫，先啟動容器：

```bash
docker compose -f docker-compose.test.yml up -d
```

再把 `POSTGRES_TEST_DATABASE_URL` 設為 `postgresql+psycopg://postgres:postgres@localhost:55432/ai_command_center_test`，重新執行 `pytest -q`。

</details>

## 系統架構

```mermaid
flowchart TB
    U[LINE 使用者] --> W[FastAPI Webhook 驗證簽章]
    W --> D[(PostgreSQL 任務與事件)]
    D --> K[立即回覆 LINE]
    D --> B[背景 Worker 領取任務]
    B --> O[OpenAI Responses API]
    O --> R[儲存結果並通知 LINE]
```

任務狀態由 `RECEIVED` 進入 `RUNNING`，最後為 `COMPLETED` 或 `FAILED`。不合法的狀態轉換會被程式拒絕。

### 技術棧

- **後端**：Python 3.12、FastAPI、SQLAlchemy 2
- **資料庫**：PostgreSQL 16
- **整合**：LINE Messaging API、OpenAI Responses API
- **測試與交付**：pytest、Docker Compose、GitHub Actions

### 主要目錄

```text
app/api/            Webhook 入口
app/tasks/          任務狀態、領取與執行
app/jobs/           背景派送與 Worker
app/notifications/  LINE 通知
app/persistence/    資料模型
migrations/         資料庫變更
tests/              單元與 PostgreSQL 整合測試
```

## 設計取捨

1. **Worker 自己開資料庫連線**：派送時只傳任務編號，避免跨執行緒共用連線。
2. **先用執行緒池，不先上佇列**：目前用量不需要額外服務。派送介面已獨立，日後可替換。
3. **由資料庫決定誰能執行**：領取時鎖定資料列並檢查狀態，多個 Worker 也不會重複執行。

## 限制

- 沒有持久化佇列，服務中斷時不保證任務自動續跑。
- 只驗證過單一服務執行個體，沒有水平擴充與 24 小時運轉的證據。
- 實機流程驗證於 2026 年 8 月；自動測試不呼叫真實的 LINE 與 OpenAI。

## 文件

- [MVP 設計](docs/superpowers/specs/2026-08-17-ai-command-center-mvp-design.md)：範圍與架構
- [背景執行設計](docs/superpowers/specs/2026-08-17-background-execution-design.md)：派送、領取與失敗處理
