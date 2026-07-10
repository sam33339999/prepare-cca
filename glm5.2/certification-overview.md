# Claude Certified Architect – Foundations 證照總覽

> 來源：官方 Exam Guide v1.0（2026 年 7 月生效，考試代碼 **CCAR-F**）
> 原始文件：`exam-guide.pdf` ／純文字：`exam-guide-full.txt`

---

## 1. 證照定位

由 **Anthropic** 主辦，透過 **Anthropic Partner Academy**（`anthropic-partners.skilljar.com`，屬 Claude Partner Network）發行。驗證從業者在用 Claude 打造「真實世界解決方案」時，能對各種 **tradeoff** 做出正確判斷。

> **考的是 tradeoff 判斷，不是死背。** 不考你某個 API 怎麼呼叫，而是考你在生產環境遇到問題時，會不會選對方案、說得出為什麼。

範例：Agent 12% 的情況跳過 `get_customer` 直接退款導致誤退 → 正解不是「在 system prompt 寫務必先驗證」，而是**用程式化強制（prerequisite block）擋住**——牽涉金錢時 prompt 只是機率性保證，不夠。

---

## 2. 考試規格

| 項目 | 內容 |
|------|------|
| 題數 | **60 題**（單選 + 多選，每題會標明要選幾個）|
| 時間 | **120 分鐘** |
| 結構 | 從 **6 個情境題庫**中**隨機抽 4 個**情境 |
| 及格 | scaled score **720 / 1000**（標準設定研究訂出，非相對排名）|
| 費用 | **$125 USD**（結帳時依合作夥伴等級可能有折扣）|
| 監考 | Pearson VUE（線上 proctor 或實體考場）|
| 有效期 | **12 個月**（到期前可免費做非監考評估續證，過期就要重考全額）|

### 計分方式
**標準參照（criterion-referenced）**：每人對一個固定標準，不是彼此排名。scaled 100–1000，cut score 720。成績單另給各 domain 的答對百分比（僅供診斷，pass/fail 取決於總 scaled score）。

---

## 3. 5 大考試領域與比重

| Domain | 領域 | 比重 |
|--------|------|------|
| 1 | **Agentic Architecture & Orchestration**（agent 迴圈、多 agent 協作）| **27%** ← 最重 |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 2 | Tool Design & MCP Integration | 18% |
| 5 | Context Management & Reliability | 15% |

---

## 4. 6 個情境（考試隨機抽 4 個）

1. **Customer Support Resolution Agent** — 客服 agent（退貨、帳務爭議、何時 escalate）
2. **Code Generation with Claude Code** — 程式碼生成、slash commands、plan mode vs 直接執行
3. **Multi-Agent Research System** — 多 agent 研究 pipeline（coordinator + search/analysis/synthesis/report）
4. **Developer Productivity** — 探索陌生 codebase、產 boilerplate，用 Read/Write/Bash/Grep/Glob + MCP
5. **Claude Code for CI/CD** — 自動 code review、測試生成、PR 回饋、`-p` 非互動模式、Message Batches API
6. **Structured Data Extraction** — JSON schema 抽取、驗證重試迴圈、field-level confidence、人工審核路由

---

## 5. 各 Domain 詳細考點

### Domain 1：Agentic Architecture & Orchestration（27%）
- **Agentic loop**：送請求 → 看 `stop_reason`（`tool_use` 繼續 / `end_turn` 結束）→ 執行工具 → 回傳結果。反模式：用自然語言訊號決定終止、設任意迭代上限、檢查 assistant 文字內容當完成指標。
- **Coordinator-subagent（hub-and-spoke）**：coordinator 管所有溝通、錯誤處理、資訊路由。子 agent **不繼承** coordinator 的對話歷史。
- **Task tool**：spawn 子 agent 的機制；coordinator 的 `allowedTools` 必須含 `"Task"`。子 agent context 要**明確傳遞**。
- **Fork-based session**：從共享分析基準探索分歧路線。
- **多步工作流與強制**：用程式化 hook 強制關鍵業務規則（金錢/退款），不要靠 prompt。
- **平行子 agent**：在單一 coordinator response 裡發多個 Task tool call。
- **迭代精煉迴圈**：coordinator 評估 synthesis 輸出的覆蓋缺口，重新委派。

### Domain 2：Tool Design & MCP Integration（18%）
- **工具描述是 tool selection 根本**：兩個相似工具選錯，先改 description（加輸入格式、範例查詢、邊界、何時用 vs 相似工具），不要急著上 routing layer / classifier / 合併工具。
- **MCP resources（內容目錄）vs tools（動作）** 的設計區分。
- **結構化錯誤回應**：`{errorCategory: transient/validation/permission, isRetryable, description}`。`isError` flag。
- **MCP server 設定**：`.mcp.json`、環境變數展開、project vs user scope、多 server 同時可用。

### Domain 3：Claude Code Configuration & Workflows（20%）
- **CLAUDE.md 階層**：user（`~/.claude`）→ project → directory。
- **`.claude/rules/`**：YAML frontmatter glob 做 path-scoped 規則（例 `paths: ["src/api/**/*"]`），只在編輯符合檔案時載入。對散布各處的測試檔尤其重要。
- **`.claude/commands/`**：project-scoped slash commands，版控給全團隊（`~/.claude/commands/` 是個人用）。
- **`.claude/skills/`**：`SKILL.md` frontmatter（`context: fork`、`allowed-tools`、`argument-hint`）。
- **Plan mode vs 直接執行**：複雜/多檔/架構決策用 plan mode；單檔 bug fix 用直接執行。
- **CLI**：`-p` / `--print` 非互動模式（CI/CD 必用）、`--output-format json`、`--json-schema`。
- **Session**：`--resume`、`fork_session`、`/memory`、`/compact`、`Explore` subagent。

### Domain 4：Prompt Engineering & Structured Output（20%）
- **`tool_use` + JSON schema** 做結構化輸出；`tool_choice`（`"auto"` / `"any"` / 強制選特定工具）。
- **schema 設計**：required vs optional、enum + "other" + detail string、**nullable 欄位**（資訊不存在時回 null，避免捏造）、strict mode 消除語法錯誤。
- **Validation-retry loop**：Pydantic/schema 驗證失敗 → 帶文件 + 失敗抽取 + 具體錯誤重送。區分「格式不符可重試」vs「源文件根本沒有該資訊」。
- **Few-shot**：針對模糊情境、格式示範、降低 false positive。
- **Prompt chaining**：拆成聚焦的 pass。
- **Message Batches API**：省 **50% 成本**，但**最多 24 小時、無 SLA、不支援多輪 tool calling**。只用在過夜/週報等非阻塞場景，pre-merge check 絕不能換。用 `custom_id` 對應請求/回應。
- **多 pass code review**：逐檔 local review + 另一個 cross-file integration pass（解決 attention dilution）。

### Domain 5：Context Management & Reliability（15%）
- **Lost-in-the-middle 效應**：模型對長輸入的開頭/結尾處理可靠，中段易漏。→ 關鍵事實放開頭、用明確 section header、交易事實抽到獨立「case facts」block。
- **Progressive summarization 風險**：把數字/百分比/日期/客戶期望壓縮成模糊摘要。
- **Verbose tool output 要 trim**（例：訂單查詢回 40+ 欄，只留相關 5 欄）。
- **Escalation 決策**：看業務邊界（policy gap、客戶明確要求人類、無法有意義推進），**不是** sentiment、**不是** model 自評信心（後兩者校準差）。客戶明確要求人類要立刻 escalate，別先試圖解決。
- **錯誤傳播**：回傳 `{失敗類型, 嘗試的查詢, 部分結果, 替代方案}`；區分 access failure（timeout 要 retry）vs valid empty result（查無資料）。反模式：generic「search unavailable」、把失敗偽裝成空結果、單一失敗就終止整個工作流。
- **獨立實例 review > 自我 review**：同 session 模型保留自己的推理 context，傾向不質疑自己。
- **Crash recovery**：每個 agent 匯出 state 到已知位置，coordinator 載入 manifest 後 resume。
- **人工審核工作流**：field-level confidence score + 用 labeled validation set 校準閾值；stratified random sampling 量高信心抽取的錯誤率；**按文件類型/欄位切分**驗證準確度（97% 整體可能掩蓋某類文件很差）。
- **資訊溯源（provenance）**：claim-source mapping 要在 synthesis 時保留與合併；衝突數據要附來源標註而非任意擇一；時間資料要帶發布/收集日期。

---

## 6. 報考 & 重考規則

- **報名流程**：Anthropic Partner Academy 購買 → 依確認信建 Pearson VUE 帳號 → 預約考期（選線上 proctor 或實體考場）。
- **重考等待期遞增**：第 1 次失敗等 **14 天**、第 2 次 **30 天**、第 3 次 **90 天**；12 個月內最多考 **4 次**。每次都要再付費。沒過某張不影響報考另一張。
- **取消/改期**：考前 **24 小時**前可免費；24 小時內沒收費用。
- **No-show / 遲到**：沒收費用，需重新報名。
- **考試當天**：帶**政府核發有照片的 ID**，名字必須跟報名完全一致（要改先寄 `certifications-support@anthropic.com`）。
- **NDA**：進考前要簽，題目是 Anthropic 機密財產，不能外洩/重製。
- **監考規則**：全程在 webcam 視線內（線上）、桌面淨空、不與他人溝通、禁止手機/智慧錶/耳機/筆記/錄影裝置。
- ** Accommodations**：身心障礙調整需先向 Pearson VUE 申請並核准後才能預約。
- **續證**：12 個月有效，到期前做**免費非監考評估**即可續；過期要重考全額。若考試內容大幅變動，Anthropic 得要求重考全測。
- **申訴**：收到通知 14 天內（成績申訴則考後 14 天內）向 Pearson VUE 提出。標準設定結果與個別題目內容不可申訴。

---

## 7. 明確不考的東西（Out of scope）

fine-tuning / 訓練自訂模型、Claude 內部架構/訓練過程/模型權重、RLHF / Constitutional AI / 安全訓練方法、embedding / vector DB 實作、computer use（瀏覽器/桌面自動化）、vision/影像分析、streaming SSE 實作、OAuth/API key 輪替細節、prompt caching 實作、tokenization 演算法、特定雲商設定（AWS/GCP/Azure）、效能 benchmark / 模型比較指標、API 認證/計費/帳號管理、rate limit/quota/定價計算、特定程式語言/框架的詳細實作。

---

## 8. 一句話總結

> **這張證照考的是「你能不能用 Claude Code / Agent SDK / API / MCP 蓋出可靠的生產級 agent 系統，並在每個架構岔路上選對、說得出為什麼」。** 它假設你已有 6 個月以上實作經驗，所以不教基礎，而是驗證判斷力。
