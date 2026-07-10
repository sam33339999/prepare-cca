# Claude Certified Architect – Foundations 報考計畫

> 目標考試：**CCAR-F**（Claude Certified Architect – Foundations）
> 對應文件：`certification-overview.md`（總覽）、`exam-guide-full.txt`（官方全文）、`exam-guide.pdf`

---

## 0. 先評估：你現在在哪裡？

官方建議應考者有 **6 個月以上**用 Claude API / Agent SDK / Claude Code / MCP 的實作經驗。先用下面的自評表打勾，決定要排幾週：

| 我實際做過的事 | 打勾 |
|---|---|
| 用 Claude API 寫過 `tool_use` + JSON schema 的結構化輸出 | ☐ |
| 用 Agent SDK 寫過 agentic loop（看 `stop_reason` 決定續行/結束）| ☐ |
| 用 Task tool spawn 過子 agent、並在 prompt 裡手動傳 context | ☐ |
| 設過 `CLAUDE.md` 階層、`.claude/rules/` glob、`.claude/commands/`、`.claude/skills/` | ☐ |
| 設過 MCP server（`.mcp.json` + 環境變數）| ☐ |
| 用過 Message Batches API、算過 batch vs 同步的成本/延遲 tradeoff | ☐ |
| 在 CI/CD 用過 `claude -p` 非互動模式 | ☐ |

- **≥ 5 個打勾** → 約 **4–5 週**備考即可（偏重觀念校準 + 練手感）
- **3–4 個打勾** → 約 **6 週**（補上沒做過的 domain 實作）
- **≤ 2 個打勾** → 約 **8 週以上**，且**務必先做下面 4 個 Hands-on 練習**再刷題

---

## 1. 備考總策略（三大原則）

1. **動手優先於閱讀**：這張考的是 tradeoff 判斷，不是記憶。官方在 Exam Guide §7–§8 給了 4 個實作練習，**做完比看 10 篇文檔有用**。
2. **按比重分配時間**：Domain 1（27%）最重 → 多花時間；Domain 5（15%）最輕但最容易失分（context management 觀念反直覺）。
3. **刷情境題、練「說出為什麼」**：考題是情境式多選，每題要能說出「為什麼其他選項不對」。Sample questions 要反覆推敲。

---

## 2. 8 週計畫（可壓縮成 4–6 週）

### 第 0 週：報名 + 環境準備
- [ ] 到 `anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification` 購買（$125）
- [ ] 依確認信建 **Pearson VUE 帳號**（先別預約考期，等備考到第 6 週再預約）
- [ ] 讀完 `exam-guide-full.txt`（重點看 §4 Blueprint、§5 Scenarios、§6 Objectives、§9 Sample Questions）
- [ ] 準備實作環境：Claude Code、Python + `anthropic` SDK、一個可玩的 git repo

### 第 1 週：Domain 1 — Agentic Architecture & Orchestration（27%，最重）
**讀**：官方 Developer docs 的 Agent SDK、agentic loop、subagents 章節
**做**：
- [ ] 寫一個 agentic loop，正確處理 `stop_reason == "tool_use"`（續行）與 `"end_turn"`（結束）
- [ ] 故意寫一個「用自然語言訊號決定終止」的反模式，觀察它多不可靠
- [ ] 用 Task tool spawn 兩個子 agent（例：一個查文件、一個查網頁），**手動把結果塞進 synthesis agent 的 prompt**，體會「子 agent 不繼承 context」
- [ ] 在 coordinator 一個 response 裡發**多個 Task call** 做平行執行，量延遲差異
**核心觀念清單**：agentic loop 反模式、hub-and-spoke、子 agent context 隔離、Task tool 需在 allowedTools、fork session、迭代精煉迴圈

### 第 2 週：Domain 2 — Tool Design & MCP Integration（18%）
**做**：
- [ ] 寫 2 個功能相似的 MCP tool（例：`get_customer` vs `lookup_order`），先用**最短 description**，觀察模型選錯的頻率；再把 description 補上輸入格式/範例/邊界/「vs 相似工具」，看選對率提升
- [ ] 給 tool 加結構化錯誤回應 `{errorCategory, isRetryable, description}`，測 transient（重試）/ validation（回報）/ permission（擋）三種
- [ ] 設 `.mcp.json` 用環境變數展開憑證；同時掛 project server + `~/.claude.json` 個人 server，驗證兩者同時可用
**核心觀念**：description 是 selection 根本、resources vs tools、結構化錯誤、project vs user scope

### 第 3 週：Domain 3 — Claude Code Configuration & Workflows（20%）
**做**（直接在你要準備的 repo 做）：
- [ ] 建 `CLAUDE.md` 階層：根目錄放通用規範、子目錄放專屬規範
- [ ] 建 `.claude/rules/` 用 YAML glob（`paths: ["src/api/**/*"]`、`paths: ["**/*.test.*"]`），驗證只在編輯符合檔案時載入
- [ ] 建 `.claude/commands/` 放團隊共用 slash command（例：`/review`），確認版控後所有人 clone 都能用
- [ ] 建 `.claude/skills/` 一個 skill，設 `context: fork` + `allowed-tools`，驗證隔離執行不污染主對話
- [ ] 練 plan mode vs 直接執行：同一個任務（單檔 bug fix vs 多檔重構）分別跑，體會何時該 plan
- [ ] 跑 `claude -p "..."` 在 shell 腳本裡，確認非互動輸出到 stdout
**核心觀念**：CLAUDE.md 三層、rules glob、commands vs skills scope、plan mode 判斷、CLI 旗標

### 第 4 週：Domain 4 — Prompt Engineering & Structured Output（20%）
**做**：
- [ ] 用 `tool_use` + JSON schema 抽取非結構文件，schema 含 required/optional/enum+"other"+detail/**nullable**，測「欄位不存在時回 null 而非捏造」
- [ ] 寫 validation-retry loop：Pydantic 驗證失敗 → 帶「文件 + 失敗抽取 + 具體錯誤」重送；區分「格式不符可重試」vs「源文件無此資訊」
- [ ] 用 Message Batches API 送一批文件，用 `custom_id` 對應；模擬部分失敗、只重送失敗項
- [ ] 算一題：pre-merge check（阻塞）vs 過夜技術債報告，哪個該用 batch、為什麼
- [ ] 練多 pass code review：逐檔 review + 另一個 cross-file integration pass
**核心觀念**：tool_choice、nullable 防幻覺、validation-retry、few-shot 降 false positive、Message Batches 50% 成本/24h/無 SLA/無多輪 tool calling、attention dilution

### 第 5 週：Domain 5 — Context Management & Reliability（15%，但易失分）
**做**：
- [ ] 在長對話裡實作「case facts block」：把金額/日期/訂單號抽到獨立區塊每輪帶入，對比用 progressive summarization 的資訊流失
- [ ] trim verbose tool output：訂單查詢回 40 欄只留相關 5 欄
- [ ] 寫一個 escalation 邏輯：policy gap / 客戶明確要求人類 → escalate；客戶要求人類時**立刻** escalate 不先試解。對比「用 sentiment / model 自評信心」為何不可靠
- [ ] 寫結構化錯誤傳播：子 agent timeout 時回 `{失敗類型, 嘗試查詢, 部分結果, 替代方案}`，coordinator 決定重試/換法/帶部分結果繼續
- [ ] 用**獨立第二個 Claude 實例** review 自己產的 code，對比同 session 自我 review 的盲點
- [ ] 實作 crash recovery：agent 匯出 state、coordinator 載 manifest resume
**核心觀念**：lost-in-the-middle、escalation 看業務邊界不看信心、錯誤結構化傳播、獨立實例 review、人工審核 confidence 校準 + stratified sampling + 按文件類型切分

### 第 6 週：4 個官方 Hands-on 練習（Exam Guide §8，跨 domain 整合）
這 4 題是官方欽點、最接近考試思維的練習，**務必全做**：

- [ ] **Exercise 1**：Multi-Tool Agent + Escalation Logic（3–4 個含相似功能的 MCP tool、agentic loop 處理 `tool_use`/`end_turn`、結構化錯誤、programmatic hook 擋高額操作轉 escalate、測多議題訊息分解）
  → 強化 Domain 1 + 2 + 5
- [ ] **Exercise 2**：Configure Claude Code for Team（CLAUDE.md 階層、rules glob、skills `context: fork`、MCP `.mcp.json` + `~/.claude.json`、plan vs 直接執行三種複雜度）
  → 強化 Domain 3 + 2
- [ ] **Exercise 3**：Structured Data Extraction Pipeline（schema + nullable、validation-retry、few-shot 應付多格式、batch 100 件 + 失敗重送、field-level confidence + 人工審核路由）
  → 強化 Domain 4 + 5
- [ ] **Exercise 4**：Multi-Agent Research Pipeline（coordinator + ≥2 子 agent、平行 Task call、claim-source mapping 保溯源、錯誤傳播帶部分結果、衝突數據附來源而非擇一）
  → 強化 Domain 1 + 2 + 5

### 第 7 週：刷題 + 情境演練
- [ ] 把 Exam Guide §9 的 **12 題 sample questions** 全做，每題**寫下為什麼其他選項錯**（不只選答案）
- [ ] 找官方/合作夥伴的 **practice test**（若 Partner Academy 有提供）反覆練
- [ ] 針對 6 個情境各寫一份「可能考點 + 反模式」清單（見下方）
- [ ] **預約考期**（建議排在第 8 週中後段）

### 第 8 週：衝刺 + 考前準備
- [ ] 重讀 `exam-guide-full.txt` 的 §6 Detailed Objectives 與 §17 Appendix（technologies/concepts 清單、In-Scope、Out-of-Scope），對照自己有沒有漏
- [ ] 把 §17 的「In-Scope Topics」逐條自問：能不能舉一個實例 + 說出 tradeoff？講不出來的就回頭補
- [ ] **考前 2 天**：別再學新東西，複習筆記 + sample questions 解題邏輯
- [ ] 確認 ID、名字與報名一致、考場/線上環境就緒（線上要安靜房間 + webcam + 桌面淨空）

---

## 3. 6 個情境的「考點 + 反模式」速記

| 情境 | 高頻考點 | 常見錯誤選項（陷阱）|
|------|---------|-------------------|
| 1. 客服 Agent | 何時 escalate、tool 強制順序、相似 tool 選擇 | 用 prompt 咐咐代替程式強制；用 sentiment/自評信心決定 escalate |
| 2. Claude Code 生成 | slash command 位置、plan vs 直接、rules glob | 把 command 寫進 CLAUDE.md；rules 依賴目錄推斷 |
| 3. 多 Agent 研究 | coordinator 任務分解要廣、錯誤結構化傳播、claim-source 溯源 | 任務分解太窄漏主題；generic 錯誤訊息；衝突數據任意擇一 |
| 4. 開發者生產力 | 內建工具選擇、子 agent 隔離、context 傳遞 | 仰賴自動 context 繼承（不存在）|
| 5. CI/CD | `-p` 非互動、batch vs 同步 tradeoff、多 pass review | batch 用在阻塞流程；大 context 模型解決 attention dilution（不會）|
| 6. 結構化抽取 | nullable 防幻覺、validation-retry、field-level confidence + 分層抽樣 | 整體 97% 就放心自動化（可能掩蓋某類文件很差）|

---

## 4. 解題心智模型（遇到情境題這樣想）

1. **先問：這是機率性問題還是確定性問題？** 牽涉金錢/關鍵業務 → 程式化強制；只是一般行為引導 → prompt/few-shot。
2. **根因是什麼？** sample Q7 的覆蓋不全，根因是 coordinator 分解太窄，不是下游 agent 出錯。先讀題幹的「logs 顯示...」再選。
3. **有沒有過度工程？** 第一步該先改 description（低成本高槓桿），別急著上 classifier/routing layer/合併工具。
4. **哪個選項違反原則？** 違反「子 agent 不繼承 context」「batch 無 SLA」「獨立 review > 自我 review」「sentiment≠複雜度」的通常是錯的。
5. **tradeoff 是否對稱？** 例：batch 省錢但犧牲延遲，只能用在非阻塞場景。

---

## 5. 考試當天注意

- 帶**政府核發有照片 ID**，名字需與報名**完全一致**
- 線上考：全程 webcam 視線內、桌面淨空、不與人交談、禁手機/智慧錶/耳機/筆記/錄影
- 進考前會簽 **NDA**（題目不可外洩/重製）
- 60 題 / 120 分鐘 → 平均 **每題 2 分鐘**，情境題先快速讀完背景再答題
- 不確定的題：先標記、往後做，最後回頭（別卡住）
- 24 小時內取消/改期會**沒收費用**，臨時有事要提早處理

---

## 6. 考後

- 成績：pass/fail + scaled score（720 及格）+ 各 domain 答對 %
- 沒過：**14 / 30 / 90 天**遞增等待，12 個月內最多 4 次，每次重付 $125
- 通過：證照 **12 個月有效**，到期前做**免費非監考續證評估**；過期要重考全額

---

## 7. 檔案索引

| 檔案 | 用途 |
|------|------|
| `certification-overview.md` | 證照總覽（規格、5 領域、6 情境、考點、規則）|
| `study-plan.md` | 本報考計畫 |
| `exam-guide-full.txt` | 官方 Exam Guide 純文字全文（權威來源）|
| `exam-guide.pdf` | 官方 Exam Guide PDF 原檔 |
| **`glossary-en-zh.md`** | 🆕 考試專屬中英詞彙表（依 5 domain 分類，標 ★⚠）|
| **`sample-questions-bilingual.md`** | 🆕 12 題範例雙語註解（標陷阱句、關鍵詞）|
| **`question-decoding-guide.md`** | 🆕 解題句型解碼指南（情境三段式 + 九大陷阱模式 + 決策樹）|
| **`timed-reading-training-plan.md`** | 🆕 計時英文閱讀訓練（3 週：詞彙自動化→單題計時→情境批次）|
| **`practice-questions-bilingual.md`** | 🆕 **210 題中英對照＋關鍵字標註題庫**（4 合法來源：官方+GitHub+TopicTrick+Hamza＋原創補題；30 個 Task 全 ≥4 題）|
| **`keyword-cards.md`** | 🆕 **純關鍵字卡片版**（210 題濃縮成 120 張卡＋★黃金 15＋一秒決策樹，考前一週快掃用）|
| **`practice-tracker.md`** | 🆕 **計時練習追蹤表**（session log＋Domain 儀表板＋卡題登記表＋7 個里程碑門檻）|
| `source-github-77q.md` | 🆕 來源 A：GitHub 社群 77 題原文（Claude Ambassador 製，附答案解析）|
| `source-topictrick-60q.md` | 🆕 來源 B：TopicTrick 60 題原文（依官方比重，附答案解析）|

> **如果你的瓶頸是英文**（非知識）：W1–W5 照常跑實作，但**額外每天 15–40 分鐘**跑 `timed-reading-training-plan.md` 的 3 週訓練，並把 `glossary-en-zh.md` + `sample-questions-bilingual.md` + `question-decoding-guide.md` 當每日讀物。先把「英文直讀」練起來，再刷題才有效。
