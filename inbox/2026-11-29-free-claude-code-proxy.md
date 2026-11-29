# Free Claude Code（FCC）：把 Claude Code 等代理接到任意模型的本機代理（拆解）

- 日期：2026-11-29
- 類型：工具 / 研究
- 標籤：Claude Code、API 代理、模型路由、fallback、OpenAI 相容、Anthropic Messages、免費額度
- 主題卷：09
- 來源：https://github.com/Alishahryar1/free-claude-code（讀的版本：tag v6.19.58，commit e0fdc169e6d07c2e9830572fe2b52950e4ad211e，2026-11-27）
- 授權：AGPL-3.0-only（可商用，但改了再對外提供服務要公開原始碼；只在自己電腦上用沒差）
- 狀態：inbox 來源卡；**沒有安裝**（理由見下）

## 一句話摘要
Python（FastAPI，鎖 Python 3.14.10）寫的本機代理，跑在 `127.0.0.1:8082`，同時提供 Anthropic Messages / OpenAI Chat Completions / OpenAI Responses / Gemini 四種 API，把 Claude Code、Codex、Cline、Aider 等 12 種代理的請求轉給 61 家供應商（NVIDIA NIM、OpenRouter、Groq、本機 Ollama/LM Studio…），附 Admin UI、多 key、模型 fallback、Discord/Telegram 遙控。

## 為什麼沒裝
- 不是 skill/外掛，是常駐背景伺服器 + 系統匣程式。
- 要供應商 API key 或 OAuth（ChatGPT 訂閱、GitHub Copilot）。
- 「Connect」會改 Claude Desktop 登入、VS Code `settings.json`、JetBrains 設定。
- 官方安裝法是 `irm …/main/scripts/install.ps1 | iex` 拉 main 分支（2319 行，還會裝 uv、Python、各代理 CLI）。
- 想用時：自己在 Releases 釘 tag 版本安裝，先只開 `fcc-claude` 單次啟動，不要點 Integrations 的 Connect。

## 核心內容（可學的技術）

### 1. 把 Claude Code 導向閘道的環境變數組合（`harnesses/claude.py`）
啟動 `claude` 前清掉所有 `ANTHROPIC_*` 與 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`（它會連帶關掉閘道模型探索），再設：
```
ANTHROPIC_BASE_URL=http://127.0.0.1:8082
ANTHROPIC_AUTH_TOKEN=<代理 token>
CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST=1        # 忽略設定檔裡的 provider/endpoint/auth
CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1  # /model 選單顯示閘道的模型
CLAUDE_CODE_AUTO_MODE_SERVER=0
CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1
CLAUDE_CODE_AUTO_COMPACT_WINDOW=190000
CLAUDE_ENABLE_STREAM_WATCHDOG=0  CLAUDE_ENABLE_BYTE_WATCHDOG=0  API_FORCE_IDLE_TIMEOUT=0
API_TIMEOUT_MS=2147483647        # 讓 Claude 等代理做重試/換模型，不自己斷線
DISABLE_FEEDBACK_COMMAND=1  DISABLE_ERROR_REPORTING=1
```
（這些變數名取自該 repo 原始碼，未對照官方文件逐一查證。）

### 2. VS Code 擴充整合（`harnesses/claude_integration.py`）
寫 `%APPDATA%\Code\User\settings.json` 的 `claudeCode.environmentVariables`（name/value 陣列）+ `claudeCode.disableLoginPrompt: true`。
- 原子寫入；只改自己那幾個 key，保留其他設定。
- **斷開前做所有權檢查**：URL 與 token 都對得上才刪；只對上一半就丟錯不動手——改別人設定檔的好範例。

### 3. 模型分層路由
`MODEL` 是預設；`MODEL_FABLE / MODEL_OPUS / MODEL_SONNET / MODEL_HAIKU` 各自覆寫 Claude Code 的四個層級。每個層級與每個 fallback 都能單獨設推理強度（Inherit / Off / From client / Low…Max）。

### 4. 串流中途失敗的 fallback 決策（`application/model_fallback/decision.py`）
純函式 `next_step()` 只回三種結果：
- `Fail`：已經有內容送到客戶端、又沒有可接續的種子 → 不能重來，直接報錯。
- `Handoff`：已經吐出完整的工具呼叫 → 結束這次回應，讓客戶端去執行工具。
- `Fallback(seed)`：換下一個候選模型；有 `ContinuationSeed` 就從已送出的前綴「接著寫」，沒有就重頭來。
規則：沒有下一個候選 → Fail。重點是「客戶端已經看到什麼」決定能不能換模型。

### 5. 錯誤分類成單一判決（`providers/failure_classification`）
把任何上游例外歸成一個 verdict：認證 / 權限 / 欠費 / 限流 / 請求無效 / 太大 / 超出 context / 過載 / 暫時不可用，附 `retryable`、`retryable_mid_stream`。逾時、SSL、連線中斷算可重試；「重試已用盡」保留原因但永不再重試。

### 6. 其他
- `<think>…</think>` 串流解析器：把模型吐的思考標籤即時切成 Anthropic thinking 區塊（`core/anthropic/thinking.py`）。
- Anthropic→OpenAI 轉換：tool_use ↔ tool_calls、tool_result → tool 訊息、合併連續 user 訊息、reasoning_content 回放（`core/anthropic/conversion.py`）。
- 每家供應商可存多把 numbered key，fallback 清單可指定「同模型換 key 2」。

## 可重複使用的規則或模板
- 自己做 LLM 閘道時：先分類錯誤 → 再依「已送出內容」決定 Fail/Handoff/Fallback，別在已串流後盲目重送。
- 改使用者的編輯器/應用設定檔：原子寫入、只動自己的 key、移除前驗證所有權。
- 想讓 Claude Code 吃別的模型：最小做法就是第 1 節那組環境變數 + 任何相容 `/v1/messages` 的端點。

## 注意 / 未驗證
- README 宣稱「每月 13 億免費 token」「最多省 90% token（RTK + Headroom）」——未驗證，免費額度由各供應商決定、隨時會變。
- 用 ChatGPT 訂閱、Copilot、Kimi Code、Qwen Coding Plan 走代理是否符合各家條款要自己確認；專案說會遵守 TOS，未查證。
- 走 fallback 時一次失敗的請求可能吃到多家的額度。
- 星數、最新版本未在本次查。

## 什麼時候用（下次調用關鍵字）
免費模型跑 Claude Code、ANTHROPIC_BASE_URL、LLM 代理/閘道、模型 fallback、多 key 輪替、OpenAI ↔ Anthropic 格式轉換、本機 Ollama 接 Claude Code、Discord/Telegram 遙控寫程式
