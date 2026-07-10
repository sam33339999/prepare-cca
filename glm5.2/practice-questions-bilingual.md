# CCA-F 雙語練習題（關鍵字肌肉記憶版）

> **137 題**（GitHub 77 題 + TopicTrick 60 題），依 5 大 Domain → Task 分組。
> 每題以 **🔑 觸發關鍵字 → 判定 → EN/中 → 答案 → 為什麼** 結構呈現，建立英文題目到答案模式的瞬間反射。

---

## 如何使用本檔案

1. **先只看 EN 題幹**，讀到 🔑 關鍵字時立刻在腦中召回「判定」方向，再選答案。
2. **答完再看中文**驗證理解是否正確——中文不是用來答題的，是用來確認你沒誤讀英文。
3. **變體題（標記 `(變體)`）**測的是同一概念的不同問法，重複曝光就是肌肉記憶的核心。
4. 官方 12 題範例已在 `sample-questions-bilingual.md`，本檔不重複但會在對應概念標註「同官方範例 QX」。

---

## 九大陷阱模式速查

| # | 陷阱名 | 英文訊號 | 一句話 |
|---|--------|----------|--------|
| 1 | **prompt 代替程式** | system prompt / few-shot / "strictly forbidden" | 需要確定性保證的業務規則，prompt 只是機率服從 |
| 2 | **過度工程** | routing classifier / separate model / pre-processing layer | 還沒試根因解就上重機 |
| 3 | **錯怪下游** | synthesis filtered / search agent missed | 看 logs——問題出在指派端不是執行端 |
| 4 | **壓制錯誤** | catch and return empty / `status: success` | 偽裝成功 = 奪走復原能力 |
| 5 | **不可靠訊號** | self-reported confidence / sentiment score / "task complete" | 模型自評/情緒/自然語言短語都不是可靠判斷依據 |
| 6 | **違反最小權限** | give all tools / access to everything | 只給角色所需的工具 |
| 7 | **大模型解注意力** | larger context window / higher-tier model | 視窗大不代表注意力品質好 |
| 8 | **虛構功能** | `CLAUDE_HEADLESS` / `--batch` / `config.json commands` | 不存在的旗標/機制 |
| 9 | **推給人** | escalate immediately / ask customer to resubmit | 能力範圍內卻推走，損 first-contact resolution |

---

## Domain 覆蓋索引

| Domain | 權重 | 題數 | Task 範圍 |
|--------|------|------|-----------|
| 1 Agentic Architecture & Orchestration | 27% | 35 | 1.1–1.7 |
| 2 Tool Design & MCP Integration | 18% | 28 | 2.1–2.5 |
| 3 Claude Code Configuration & Workflows | 20% | 24 | 3.1–3.6 |
| 4 Prompt Engineering & Structured Output | 20% | 29 | 4.1–4.6 |
| 5 Context Management & Reliability | 15% | 21 | 5.1–5.6 |
| **合計** | | **137** | |

---
---

# Domain 1: Agentic Architecture & Orchestration（27%）

---

## Task 1.1 — Agentic Loop 終止條件與歷史管理

### D1.1a — stop_reason 迴圈控制 / 迴圈終止
**🔑 觸發關鍵字**：`stop_reason` `loop termination` `I have completed` → 自然語言短語判斷終止，題目在問「agentic loop 怎麼正確決定何時停」
**判定**：用 `stop_reason`（`tool_use` 續行 / `end_turn` 停），絕不用自然語言短語或文字內容

**EN**: Your loop checks whether Claude's response text contains "I have completed" to decide whether to stop. Primary problem?
- A) Agent never terminates because process_refund success message prevents phrase
- B) Relying on natural language signals is unreliable; inspect `stop_reason`, terminate only on `"end_turn"`
- C) Loop should terminate as soon as any tool call fails
- D) Checking text is only valid in sync mode; need callback for async

**中**: 你的迴圈靠檢查回應文字是否含 "I have completed" 來決定停止。主要問題是？
- A) 永不終止（process_refund 訊息阻止短語出現）  B) 依賴自然語言不可靠；應檢查 `stop_reason`，僅在 `"end_turn"` 時終止  C) 任何工具失敗就該停  D) 文字檢查只在同步模式有效

**答案**: B

**為什麼對**: `stop_reason` 是迴圈控制的正規機制：`tool_use`＝需執行工具續行，`end_turn`＝完成。自然語言短語因模型措辭多變而不可靠。
**為什麼錯**: A 基於錯誤假設；C 錯誤假設失敗就該停；D 混淆 async 與迴圈控制。
{來源}: GITHUB-Q13

---

### D1.1a（變體）— stop_reason 迴圈控制
**🔑 觸發關鍵字**：`response contains any assistant text` `correct termination condition` → loop 看到 assistant 文字就退出，哪裡錯
**判定**：續行用 `stop_reason == "tool_use"`，終止用 `"end_turn"`；文字存在不代表完成

**EN**: Loop exits whenever response contains any assistant text while agent still has pending work. Correct termination condition?
- A) Terminate after fixed max 10 iterations  B) Terminate when text contains "task complete"  C) Terminate when model stops requesting same tool twice  D) Continue while `stop_reason` is `"tool_use"`, terminate only on `"end_turn"`

**中**: 迴圈在有 assistant 文字時就退出，但 agent 還有未完成工作。正確終止條件？
- A) 固定最多 10 次迭代  B) 文字含 "task complete"  C) 連續兩次不呼叫同一工具  D) `stop_reason` 為 `"tool_use"` 時續行，`"end_turn"` 時終止

**答案**: D

**為什麼對**: 回應可同時含文字和工具呼叫，文字存在不代表完成。`stop_reason` 是 API 契約。迭代上限是安全斷路器非終止條件。
**為什麼錯**: A 混淆安全上限與終止條件；B 不可靠訊號；C 無此收斂判斷法。
{來源}: TT-Q1（同官方範例概念）

---

### D1.1b — 迭代上限的角色 / iteration cap
**🔑 觸發關鍵字**：`iteration cap` `15 tool calls` `generic "investigation incomplete"` → iteration cap 是不是主要終止機制
**判定**：iteration cap 是安全護欄，不是主要終止機制；主要終止仍是 `stop_reason: "end_turn"`

**EN**: Colleague proposes: if loop not finished after 15 tool calls, terminate with generic "investigation incomplete." Correct characterization?
- A) Iteration caps are recommended primary stopping mechanism  B) Reasonable safety boundary but NOT primary termination; `end_turn` remains authoritative  C) Replace with time-based timeout  D) Iteration caps unnecessary if prompt says minimize tools

**中**: 同事提議 15 次工具呼叫未完成就終止。正確描述？
- A) 迭代上限是建議的主要終止機制  B) 合理安全邊界但非主要終止；`end_turn` 仍是權威訊號  C) 改用逾時  D) prompt 說最小化工具就不需上限

**答案**: B

**為什麼對**: 複雜調查可能合理地需要多次工具呼叫，用上限當主要終止會截斷正當的多步驟調查。
**為什麼錯**: A/C 誤述建議做法；D 混淆 prompt 指引與迴圈控制。
{來源}: GITHUB-Q14

---

### D1.1c — 工具結果須留在歷史 / tool results in history
**🔑 觸發關鍵字**：`store in separate database` `provide only a summary` `degrade performance` → 把工具結果存外部只給摘要會怎樣
**判定**：工具結果必須留在對話歷史讓模型推理；摘要可能遺漏必要細節

**EN**: Teammate suggests storing tool results in a separate DB and providing only a summary to model each iteration. When would this most likely degrade performance?
- A) When results contain binary data  B) When model needs to reason across multiple results simultaneously—summaries may omit required details  C) When tool calls per session exceed 10  D) When tools return faster than 200ms

**中**: 同事建議把工具結果存外部資料庫，每次只給模型摘要。何時最可能降低效能？
- A) 含二元資料時  B) 模型需同時跨多個結果推理時——摘要可能遺漏必要細節  C) 每 session 超過 10 次工具呼叫  D) 工具回傳快於 200ms

**答案**: B

**為什麼對**: agentic loop 依賴工具結果存在於歷史中讓模型推理已發現的資訊。摘要可能遺漏欄位值、錯誤碼、條件資料。
**為什麼錯**: A 是有效顧慮但非文字任務的主要風險；C/D 不是此架構的已知失敗模式。
{來源}: GITHUB-Q15

---

### D1.1c（變體）— 工具結果須附加到歷史
**🔑 觸發關鍵字**：`what must your loop do before sending the next request` → 執行完工具後下一步要做什麼
**判定**：把工具結果附加到對話歷史

**EN**: After executing tools model requested, what must loop do before next request?
- A) Send only most recent tool result, drop earlier  B) Store in external DB the model queries via memory tool  C) Append tool results to conversation history so model can reason  D) Summarize into one sentence, replace previous turn

**中**: 執行完工具後，送下一個請求前迴圈必須做什麼？
- A) 只送最近一次結果  B) 存外部資料庫  C) 把工具結果附加到對話歷史讓模型推理  D) 摘成一句話替換前一輪

**答案**: C

**為什麼對**: 每次迭代模型看到完整歷史含工具結果，才能把新資訊納入推理。丟棄或替換結果等於移除模型要的資訊。
**為什麼錯**: A 丟棄早期結果；B 引入外部查詢開銷；D 用摘要取代原始結果遺失細節。
{來源}: TT-Q2

---

## Task 1.2 — Coordinator-Subagent 模式

### D1.2a — 任務分解太窄（找根因）/ decomposition too narrow
**🔑 觸發關鍵字**：`each subagent completes successfully` `final reports cover only visual arts` `coordinator logs show` → 報告只涵蓋部分領域，根因是什麼
**判定**：看 coordinator logs——分解時就只拆了窄主題；子 agent 在被指派的範圍內做對了，問題出在指派端

**EN**: After "impact of AI on creative industries," all subagents succeed but reports cover only visual arts. Coordinator decomposed into: "AI in digital art," "graphic design," "photography." Root cause?
- A) Synthesis agent lacks gap-identification instructions  B) Coordinator's task decomposition too narrow—assignments don't cover all domains  C) Web search queries not comprehensive  D) Document analysis filtering out non-visual sources

**中**: 子 agent 都成功但報告只涵蓋視覺藝術。coordinator 拆成三個全是視覺藝術子任務。根因？

**答案**: B

**為什麼對**: logs 直接顯示 coordinator 把「創意產業」只拆成視覺藝術子任務。子 agent 正確執行了被指派的工作，問題是它們被指派了什麼。
**為什麼錯**: A/C/D 都錯怪正常運作的下游 agent（錯怪下游陷阱）。
{來源}: GITHUB-Q7（同官方範例 Q7）

---

### D1.2a（變體）— 任務分解太窄
**🔑 觸發關鍵字**：`coordinator's logs show it created subtasks` `only solar power` → 同上，看 logs 找分解端的問題

**EN**: Report on "renewable energy adoption" covers only solar. Coordinator logs: subtasks for "rooftop solar," "utility-scale solar," "solar manufacturing." Root cause?
- A) Coordinator's decomposition too narrow—never covered wind/hydro  B) Synthesis filtered non-solar as off-topic  C) Document analysis threshold too high  D) Web search queries under-specified

**中**: 「再生能源」報告只涵蓋太陽能。coordinator 拆成三個太陽能子任務。根因？

**答案**: A

**為什麼對**: logs 顯示 coordinator 只拆了太陽能子任務。下游 agent 做對了被指派的工作，覆蓋缺口在指派時就產生了。
**為什麼錯**: B/C/D 錯怪下游正常 agent。
{來源}: TT-Q21

---

### D1.2b — 動態路由 vs 全跑 / dynamic coordinator routing
**🔑 觸發關鍵字**：`always routes every query through all four subagents` `45 seconds` `unnecessary cost` → coordinator 不論複雜度都跑全 pipeline 怎麼改
**判定**：coordinator 應依查詢複雜度與類型動態選擇子 agent

**EN**: Coordinator always routes every query through all 4 subagents regardless of complexity. Simple factual question takes 45s. Design change?
- A) Static routing table mapping keywords to pipelines  B) Each subagent self-selects relevance  C) Coordinator dynamically selects subagents based on query complexity/type  D) Reduce from 4 to 2 subagents by merging

**中**: coordinator 不論複雜度都跑全部 4 個子 agent。簡單問題花 45 秒。怎麼改？
- A) 靜態路由表  B) 每個子 agent 自評相關性  C) coordinator 依查詢複雜度/類型動態選擇子 agent  D) 合併成 2 個子 agent

**答案**: C

**為什麼對**: coordinator 評估查詢只選需要的子 agent，避免浪費資源和延遲。
**為什麼錯**: A 用脆弱關鍵字表取代適應性智慧；B 把協調邏輯分散到子 agent 破壞 hub-and-spoke；D 不必要地削減能力。
{來源}: GITHUB-Q16

---

### D1.2c — 重新指派填補缺口 / re-delegating gaps
**🔑 觸發關鍵字**：`subagent covered only three of five specified sources` `get the remaining two` → 子 agent 只完成部分，coordinator 怎麼補
**判定**：coordinator 重新指派只做未完成部分，並把已完成結果當 context

**EN**: Subagent covered only 3 of 5 specified sources. Coordinator needs remaining 2 analyzed. Correct approach?
- A) Invoke synthesis with partial findings, infer missing content  B) Re-invoke subagent with explicit prompt for only the 2 missing sources, including completed findings as context  C) Send all 5 sources to new subagent instance  D) Coordinator generates its own analysis of remaining 2

**中**: 子 agent 只完成 5 個來源中的 3 個。coordinator 需要其餘 2 個。正確做法？
- A) 叫 synthesis 用部分結果推論缺失內容  B) 重新指派子 agent 只做 2 個缺失來源，附上已完成結果為 context  C) 把全部 5 個來源送新子 agent  D) coordinator 自己分析剩餘 2 個

**答案**: B

**為什麼對**: coordinator 的角色包含評估缺口並重新指派精準工作來填補。只做未完成的、附上已完成結果有效率。
**為什麼錯**: A 要 synthesis 虛構內容；C 浪費資源重做已完成的；D 繞過 coordinator-subagent 專業分工。
{來源}: GITHUB-Q17

---

### D1.2d — 目標與準則式委派 / goal-and-criteria prompts
**🔑 觸發關鍵字**：`scripts each subagent's work step-by-step` `follow the script even when it clearly doesn't fit` → coordinator 給子 agent 的指令該怎麼寫
**判定**：給研究目標和品質準則，讓子 agent 自由調整方法

**EN**: Coordinator scripts each subagent step-by-step; subagents follow script even when it doesn't fit. What should delegation prompts specify instead?
- A) Nothing—raw topic string for max flexibility  B) Formal state machine each must execute deterministically  C) Research goals and quality criteria, leaving approach free  D) Same steps but with more branches for topic types

**中**: coordinator 把子 agent 工作逐步寫死，子 agent 即使不適合也照做。委派 prompt 該改指定什麼？
- A) 什麼都不給  B) 正式狀態機  C) 研究目標和品質準則，方法留給子 agent  D) 更多分支的相同腳本

**答案**: C

**為什麼對**: 目標與準則 prompt 保留子 agent 的適應力——用 LLM agent 的理由就在此。越大的程序腳本和狀態機對抗模型的強項。
**為什麼錯**: A 丟棄 coordinator 的分解和品質標準；B 把 LLM 當確定性執行器；D 擴大腳本不解決問題。
{來源}: TT-Q24

---

### D1.2e — 分割研究範圍避免重複 / partition scope to minimize duplication
**🔑 觸發關鍵字**：`investigating the same subtopics` `significant overlap` `token usage has nearly doubled` → 兩子 agent 重複研究同主題
**判定**：coordinator 在分解時分配不同子主題或來源類型給各 agent

**EN**: Web search and document analysis agents investigate the same subtopics, causing significant overlap. Token usage doubled without increasing breadth. Most effective way to address?
- A) Give both identical tool sets, let model differentiate  B) Merge into single research agent  C) Partition research scope in coordinator's decomposition—assign distinct subtopics/source types to each agent  D) Add deduplication pass in synthesis

**中**: 網搜和文件分析子 agent 研究同主題，重疊嚴重、token 翻倍。最有效做法？
- A) 給相同工具讓模型區分  B) 合併成一個 agent  C) coordinator 分解時分配不同子主題/來源類型  D) synthesis 去重

**答案**: C

**為什麼對**: coordinator 負責分割研究範圍以最小化重疊——分配不同子主題或來源類型（如網搜負責學術/新聞、文件分析負責上傳 PDF）。上游修復，不是下游去重。
**為什麼錯**: A 不解根因；B 犧牲有用的專業化；D 浪費 token 做已經冗餘的工作。
{來源}: HAMZA-Q3

---

### D1.2f — Hub-and-spoke 優勢 / coordinator as central hub
**🔑 觸發關鍵字**：`send its output directly to the synthesis agent instead of routing through the coordinator` `main advantage of keeping the coordinator as the central hub` → 子 agent 直接互傳 vs 走 coordinator
**判定**：coordinator 提供集中可觀測性、一致錯誤處理、受控資訊流

**EN**: Colleague suggests document analysis agent send output directly to synthesis agent instead of routing through coordinator. Main advantage of keeping coordinator as central hub?
- A) Reduces coordinator involvement, decreasing latency  B) Coordinator provides centralized observability, consistent error handling, and controlled information flow  C) Direct communication allows sharing intermediate context  D) Prevents synthesis agent from waiting for coordinator reformatting

**中**: 同事建議文件分析子 agent 直接傳給 synthesis 而非走 coordinator。coordinator 作為中樞的主要優勢？
- A) 減少 coordinator 參與降延遲  B) coordinator 提供集中可觀測性、一致錯誤處理、受控資訊流  C) 直接通訊分享中間 context  D) 避免等待 coordinator 重格式化

**答案**: B

**為什麼對**: 所有通訊走 coordinator 啟用：(1) 集中可觀測性——每則訊息可記錄追蹤，(2) 一致錯誤處理——coordinator 決定復原策略，(3) 受控資訊流——coordinator 決定每個子 agent 收到什麼 context。直接子 agent間通訊繞過全部三個。
**為什麼錯**: A/C/D 都描述直接通訊的好處而非 coordinator 中樞的優勢。
{來源}: HAMZA-Q4

---

### D1.2a（變體 H）— 任務分解太窄
**🔑 觸發關鍵字**：`each subagent completes successfully` `final reports cover only visual arts` `coordinator's logs` → 同上
**判定**：coordinator 分解太窄

**EN**: "Impact of AI on creative industries" — all subagents succeed but reports cover only visual arts. Coordinator decomposed into "digital art," "graphic design," "photography." Root cause?
- A) Synthesis lacks gap-identification instructions  B) Coordinator's decomposition too narrow  C) Web search queries not comprehensive  D) Document analysis filtering non-visual

**中**: 子 agent 都成功但報告只涵蓋視覺藝術。coordinator 拆成三個全是視覺藝術子任務。根因？

**答案**: B

**為什麼對**: logs 顯示 coordinator 只拆了視覺藝術子任務。子 agent 在被指派範圍內做對了。`[錯怪下游]`
**為什麼錯**: A/C/D 錯怪正常下游 agent。
{來源}: HAMZA-Q2

---

## Task 1.3 — Subagent 調用、Context 傳遞、並行

### D1.3a — Task 工具須在 allowedTools
**🔑 觸發關鍵字**：`cannot invoke any subagents` `allowedTools` `["web_search", "read_document"]` → coordinator 為什麼叫不到子 agent
**判定**：`Task` 工具必須明確在 coordinator 的 `allowedTools` 裡

**EN**: Coordinator can't invoke subagents. Its `allowedTools` is `["web_search", "read_document"]`. Most likely cause?
- A) Task requires explicit `subagent_endpoint` config  B) `"Task"` not in `allowedTools`, so it can't spawn subagents  C) System prompt lacks instructions to use Task  D) Must run in plan mode to spawn subagents

**中**: coordinator 無法叫子 agent。allowedTools 只有 web_search 和 read_document。最可能原因？
- A) 需 subagent_endpoint 設定  B) `"Task"` 不在 allowedTools 中，無法 spawn 子 agent  C) system prompt 沒指示用 Task  D) 需在 plan mode 才能叫子 agent

**答案**: B

**為什麼對**: `Task` 是 Claude Agent SDK 中 spawn 子 agent 的機制。coordinator 要叫子 agent，`"Task"` 必須明確在 allowedTools。
**為什麼錯**: A 描述不存在的參數（虛構功能）；C 混淆 prompt 指引與能力閘控；D 混淆 plan mode 與子 agent spawn。
{來源}: GITHUB-Q18

---

### D1.3b — 結構化 context 傳遞（claim-source）
**🔑 觸發關鍵字**：`without identifying which sources correspond to which claims` `cannot produce properly cited reports` → 子 agent 回傳結果沒帶來源對應，怎麼修
**判定**：用結構化格式分離 claim 內容與 metadata（來源 URL、日期、頁碼）

**EN**: Web search subagent returns findings without identifying which sources map to which claims. Synthesis can't produce cited reports. Correct fix for context passing?
- A) Synthesis runs its own searches to re-locate sources  B) Use structured data formats separating claim content from metadata (URLs, dates, page numbers) in subagent output, include this structure when passing to synthesis  C) Coordinator concatenates all outputs into single text block  D) Web search returns only URLs, synthesis re-reads each source

**中**: 網搜子 agent 回傳結果沒標哪個來源對應哪個 claim，synthesis 無法引用。context 傳遞怎麼修？
- A) synthesis 自己重搜  B) 用結構化格式分離 claim 與 metadata，傳遞時保留結構  C) coordinator 全部串成一段文字  D) 只回 URL，synthesis 重讀

**答案**: B

**為什麼對**: 結構化格式確保 claim-來源對應在 agent 間交接時存活。非結構化文字傳遞時引用資訊容易丟失。
**為什麼錯**: A 引入冗餘工作；C 合併時 claim-來源關聯可能遺失；D 極度沒效率。
{來源}: GITHUB-Q19

---

### D1.3b（變體）— 子 agent context 隔離
**🔑 觸發關鍵字**：`synthesizing from general knowledge instead` `coordinator invokes with "Synthesize the research findings"` → synthesis 無視子 agent 結果，用通識回答
**判定**：子 agent 不繼承 coordinator 歷史——findings 必須明確傳入 prompt

**EN**: Synthesis subagent ignores all findings, synthesizes from general knowledge. Coordinator invokes with "Synthesize the research findings." What's wrong?
- A) Subagents don't inherit coordinator history—findings must be passed explicitly in synthesis agent's prompt  B) Temperature too high  C) Coordinator must call synthesis last in single parallel batch  D) Synthesis needs Task tool to pull findings from siblings

**中**: synthesis 子 agent 無視所有發現，用通識合成。coordinator 只給了 "Synthesize the research findings"。問題？
- A) 子 agent 不繼承 coordinator 歷史——findings 須明確傳入 prompt  B) temperature 太高  C) 必須最後叫 synthesis  D) 需 Task 工具拉 findings

**答案**: A

**為什麼對**: 子 agent context 隔離是基本原則：每個子 agent 只看到其 prompt 包含的內容。"The research findings" 指的是 synthesis 從未看過的資料。
**為什麼錯**: B temperature 不解此問題；C 記憶共享機制不存在；D 兄弟 agent 間不能直接拉資料。
{來源}: TT-Q22

---

### D1.3c — 並行 spawn 子 agent / parallel spawning
**🔑 觸發關鍵字**：`three independent subtopics` `in parallel` `maximize throughput` → 怎麼並行跑多個獨立子任務
**判定**：在單一 coordinator 回應中發出多個 Task 工具呼叫

**EN**: Coordinator needs to research 3 independent subtopics in parallel (market trends, competitor analysis, regulatory). How to spawn to maximize throughput?
- A) Sequentially: start first, wait, then second...  B) Emit all 3 Task tool calls in single coordinator response—subagents run in parallel  C) Route all 3 through single subagent sequentially  D) Single subagent with 3 separate prompts in sequence

**中**: 要並行研究 3 個獨立子主題。怎麼 spawn 最大化吞吐？
- A) 逐一循序  B) 在單一回應中發出 3 個 Task 呼叫——子 agent 並行執行  C) 全部走同一子 agent 循序  D) 單一子 agent 3 個 prompt

**答案**: B

**為什麼對**: Claude Agent SDK 支援在單一 coordinator 回應中發出多個 Task 呼叫來並行執行獨立子主題。
**為什麼錯**: A 引入不必要序列延遲；C/D 假設題目未建立的相依性、消除並行性。
{來源}: GITHUB-Q20

---

### D1.3c（變體）— 並行 spawn 子 agent
**🔑 觸發關鍵字**：`one per turn` `tripling wall-clock time` → 怎麼改成並行
**判定**：單一回應中發出多個 Task 呼叫

**EN**: Coordinator invokes 3 research subagents one per turn, tripling wall-clock time. How to run in parallel?
- A) Set `parallel: true` in each AgentDefinition  B) Reduce each max_tokens so calls complete faster  C) Spawn 3 coordinator instances  D) Coordinator emits multiple Task calls within single response

**中**: coordinator 每輪叫一個子 agent，時間三倍。怎麼並行？
- A) AgentDefinition 設 parallel: true  B) 減 max_tokens  C) 開 3 個 coordinator  D) coordinator 單一回應中發多個 Task 呼叫

**答案**: D

**為什麼對**: 並行子 agent 執行靠在單一 coordinator 回應中發多個 Task 呼叫。沒有 parallel 旗標。
**為什麼錯**: A 不存在的旗標（虛構功能）；B max_tokens 不改變序列性；C 破壞 hub-and-spoke。
{來源}: TT-Q23

---

### D1.3a（變體 H）— Task 工具須在 allowedTools
**🔑 觸發關鍵字**：`coordinator produces detailed analysis but never delegates` `handles everything itself` → coordinator 不委派
**判定**：Task 不在 allowedTools

**EN**: Coordinator defined with delegation instructions, but during testing it produces analysis and never delegates to subagents. Most likely cause?
- A) System prompt doesn't explicitly name which subagents to invoke  B) Subagent definitions lack system prompts  C) "Task" not in coordinator's allowedTools  D) Coordinator needs more context before delegating

**中**: coordinator 有委派指令但測試時從不委派、自己做全部。最可能原因？

**答案**: C

**為什麼對**: Task 工具是子 agent 調用機制。不在 allowedTools 中 coordinator 無論 prompt 怎麼寫都無法呼叫子 agent。
**為什麼錯**: A/B/D 都不解根本配置需求。
{來源}: HAMZA-Q8

---

### D1.3c（變體 H）— 並行 spawn
**🔑 觸發關鍵字**：`execute...in parallel rather than sequentially` `coordinator must` → 同上
**判定**：單一回應中發多個 Task 呼叫

**EN**: To execute web search and document analysis subagents in parallel rather than sequentially, the coordinator must:
- A) Use fork_session for each parallel branch  B) Emit multiple Task calls across separate turns  C) Emit multiple Task calls within a single coordinator response  D) Set allowedTools to list all subagent types simultaneously

**中**: 要並行而非循序執行子 agent，coordinator 必須：
- A) 每個分支用 fork_session  B) 跨回合發 Task 呼叫  C) 單一回應中發多個 Task 呼叫  D) allowedTools 列所有子 agent 類型

**答案**: C

**為什麼對**: 平行執行只在多個 Task 呼叫出現在單一回應時發生。跨回合 = 循序。fork_session 是分歧探索不是平行化。
**為什麼錯**: A 誤用 fork_session；B 跨回合是序列；D allowedTools 不是平行機制。
{來源}: HAMZA-Q6

---

## Task 1.4 — 多步驟工作流程強制與交接

### D1.4a — 程式化前置條件（金錢後果）/ programmatic prerequisite
**🔑 觸發關鍵字**：`incorrect refunds` `misidentified accounts` `skips get_customer` `12% of cases` → 看到金錢/帳號後果，如何保證工具順序
**判定**：程式化強制（prerequisite gate / hook），排除 prompt 咐咐和 few-shot

**EN**: In 12% of cases agent skips `get_customer`, calls `lookup_order` by name only, leading to misidentified accounts and incorrect refunds. Most effective change?
- A) Programmatic prerequisite blocking `lookup_order`/`process_refund` until `get_customer` returns verified ID  B) Enhance system prompt stating verification is mandatory  C) Add few-shot examples showing always calling get_customer first  D) Routing classifier enabling only subset of tools per request type

**中**: 12% 的情況 agent 跳過 get_customer，導致誤認帳號、退錯款。最有效做法？

**答案**: A

**為什麼對**: 特定工具順序是關鍵業務邏輯時，程式化強制提供 prompt 做不到的確定性保證。
**為什麼錯**: B/C 靠機率服從（prompt 代替程式陷阱）；D 解決工具「可用性」不是「順序」。
{來源}: GITHUB-Q1（同官方範例 Q1）

---

### D1.4a（變體）— 程式化前置條件（帳號關閉）
**🔑 觸發關鍵字**：`unauthorized account closures` `calls close_account before completing identity verification` → 金錢/權限後果 → 程式化強制
**判定**：程式化前置條件擋住 close_account 直到 get_customer 完成

**EN**: Agent occasionally calls `close_account` before identity verification, causing unauthorized closures. Colleague suggests prompt instruction. Most effective?
- A) Prompt instruction sufficient  B) Add few-shot examples  C) Programmatic prerequisite blocking `close_account` until `get_customer` returns verified ID  D) Routing classifier pre-selecting tools

**中**: agent 偶爾在身分驗證前就呼叫 close_account，導致未授權關帳。最有效做法？

**答案**: C

**為什麼對**: 工具順序有嚴重後果時，程式化強制提供確定性保證。prompt 有非零失敗率。
**為什麼錯**: A/B 靠機率服從，logs 已顯示不足（prompt 代替程式）；D 解決選擇不是順序。
{來源}: GITHUB-Q21

---

### D1.4a（變體）— 程式化前置條件（退款合規）
**🔑 觸發關鍵字**：`compliance requires` `system prompt already states this rule in bold` `rare violations` → 合規要求 → 程式化強制
**判定**：程式化前置閘擋住 process_refund 直到 get_customer 完成

**EN**: Compliance requires no refund without verified identity. System prompt already states rule in bold, yet audits find rare violations. What to implement?
- A) Rewritten prompt repeating verification at beginning and end  B) Nightly audit job flagging refunds without prior verification  C) Few-shot examples demonstrating get_customer before every refund  D) Programmatic prerequisite gate blocking `process_refund` until `get_customer` returns verified ID

**中**: 合規要求退款前必須驗證身分。prompt 已粗體寫了，審計仍發現違規。該做什麼？

**答案**: D

**為什麼對**: prompt 提供機率服從，有非零失敗率——金錢/法規後果不可接受。程式化強制給確定性保證。
**為什麼錯**: A/C 靠機率服從（prompt 代替程式）；B 偵測違規但不防範。
{來源}: TT-Q3

---

### D1.4a（變體）— 程式化前置條件（驗證→儲存）
**🔑 觸發關鍵字**：`regulation requires` `validate_extraction before store_record` `prompt instructs this ordering` `occasional direct stores` → 合規順序 → 程式化強制
**判定**：程式化前置閘擋住 store_record 直到 validate_extraction 成功

**EN**: Regulation requires extracted records pass `validate_extraction` before `store_record`. Prompt instructs ordering, but logs show occasional direct stores. Correct enforcement?
- A) Nightly reconciliation deleting records lacking validation stamps  B) Programmatic prerequisite blocking `store_record` until `validate_extraction` succeeded for that record  C) Few-shot transcripts showing validation before storage  D) Louder prompt: capitalize and repeat in three places

**中**: 法規要求先 validate_extraction 再 store_record。prompt 已指示，但偶爾直接儲存。正確強制？

**答案**: B

**為什麼對**: 合規後果的必要順序需確定性閘，不是機率 prompt 服從——同身分驗證前退款原則。
**為什麼錯**: A 違規已發生才刪；C/D 降低違規率但不消除（prompt 代替程式）。
{來源}: TT-Q60

---

### D1.4b — 多問題並行分解 / multi-issue parallel
**🔑 觸發關鍵字**：`three issues in a single message` `3-4 minutes per request` `sequentially` `most improve efficiency` → 多個獨立問題怎麼並行處理
**判定**：拆成獨立調查項，用共享 context 並行處理，再統整回應

**EN**: Customer sends 3 issues in one message (billing dispute, missing order, email update). Agent processes sequentially, 3-4 min each. What most improves efficiency?
- A) Address only highest-priority, ask customer to submit separate tickets  B) Decompose into distinct items, process each in parallel using shared context, compile unified response  C) Process sequentially but cache intermediate results  D) Delegate all to single "multi-issue" subagent

**中**: 客戶一則訊息含 3 個問題，agent 循序處理每個 3-4 分鐘。怎麼最提升效率？
- A) 只處理最高優先，其餘請客戶另開單  B) 拆成獨立項，用共享 context 並行處理，統整回應  C) 循序但快取中間結果  D) 全部委派給單一「多問題」子 agent

**答案**: B

**為什麼對**: 多個獨立問題拆成並行調查大幅降低延遲，每個用已取得的共享客戶 context 同時調查。
**為什麼錯**: A 客戶體驗差（推給人/推給客戶）；C 改善快取但不消除序列瓶頸；D 無差別子 agent 不反映專業分工。
{來源}: GITHUB-Q22

---

### D1.4b（變體）— 多問題並行分解
**🔑 觸發關鍵字**：`three unrelated issues` `one message` → 怎麼處理一則多問題訊息
**判定**：拆解、並行調查、統整回應

**EN**: Customer sends one message with 3 unrelated issues: damaged item, duplicate charge, loyalty points question. How should agent handle?
- A) Answer only first, ask to resubmit others  B) Escalate immediately—multi-concern exceeds scope  C) Decompose into distinct items, investigate in parallel with shared context, synthesize one unified resolution  D) Process strictly sequentially in order written

**中**: 客戶一則訊息 3 個不相關問題。怎麼處理？

**答案**: C

**為什麼對**: 拆成獨立項、共享 context 並行調查、統整單一回應。強迫重提或立即升級傷 first-contact resolution，循序浪費延遲。
**為什麼錯**: A 推給客戶；B 能力範圍內推給人；D 浪費延遲。
{來源}: TT-Q4

---

### D1.4c — 迭代精煉迴圈 / iterative refinement loop
**🔑 觸發關鍵字**：`obvious gaps` `notice and fix this before the report ships` `synthesis output` → synthesis 有缺口，怎麼自動發現並修
**判定**：coordinator 驅動迭代精煉：評估→重新指派精準查詢→重新合成

**EN**: Synthesis output for complex topics keeps arriving with obvious gaps. You want system to notice and fix before report ships. Which pattern?
- A) Raise search result count so gaps statistically less likely  B) Iterative refinement loop: coordinator evaluates synthesis for gaps, re-delegates targeted queries, re-invokes synthesis until coverage sufficient  C) Second synthesis agent rewriting first's report to be more comprehensive  D) Human review step returning gap feedback next day

**中**: synthesis 輸出常有明顯缺口。想讓系統在報告出貨前發現並修。哪個模式？
- A) 增加搜尋結果數  B) 迭代精煉迴圈：coordinator 評估缺口、重新指派精準查詢、重新合成直到覆蓋足夠  C) 第二個 synthesis 改寫  D) 隔天人工審查

**答案**: B

**為什麼對**: coordinator 驅動迭代精煉：評估、重新指派精準查詢、重新合成。無新資訊的改寫填不了證據缺口。
**為什麼錯**: A 鈍器；C 沒新資訊無法填缺口；D 放棄自主品質控制。
{來源}: TT-Q25

---

### D1.4a（變體 H）— 程式化前置條件
**🔑 觸發關鍵字**：`skips get_customer` `process_refund directly` `misidentified accounts and incorrect refunds` `most reliably fixes` → 金錢後果 → 程式化強制
**判定**：programmatic prerequisite gate

**EN**: In 12% of cases, agent skips get_customer and calls process_refund directly, leading to incorrect refunds. What change most reliably fixes this?
- A) Strengthen system prompt  B) Add few-shot examples  C) Add programmatic prerequisite blocking lookup_order and process_refund until get_customer returns verified ID  D) Deploy routing classifier

**中**: 12% 的情況 agent 跳過 get_customer 直接退費，偶爾退錯款。什麼改動最可靠修復？

**答案**: C

**為什麼對**: 確定性 > 機率。prompt 和 few-shot 有 ~1-5% 失敗率。金錢損害時只有程式化強制保證 100% 順序。D 解決工具可用性不是順序。`[prompt代替程式]`
**為什麼錯**: A/B 靠機率服從；D 解決不同問題。
{來源}: HAMZA-Q1

---

### D1.4d — 配對修復（錯誤分類 + 冪等鍵）/ paired-fix pattern
**🔑 觸發關鍵字**：`charged twice after a network timeout` `server processed the first request before the timeout` `retry then issued a second charge` → 重試導致重複扣款
**判定**：同時需要錯誤分類（分辨可安全重試）和冪等鍵（防止伺服器重複處理），缺一不可

**EN**: Agent retries transient API failures, but customers report being charged twice after timeout. Server processed first request before timeout; retry issued second charge. Which fix addresses this completely?
- A) Fix backoff policy—longer delays reduce duplicate processing  B) Add idempotency keys only  C) Fix retry policy to classify errors before retrying  D) Both error classification AND idempotency keys required—either alone insufficient

**中**: agent 重試暫時性 API 失敗，但客戶報告 timeout 後被扣兩次款。伺服器在 timeout 前已處理第一次請求，重試發出第二次扣款。哪個修復完全解決？
- A) 修 backoff 政策  B) 只加冪等鍵  C) 修重試政策分類錯誤再重試  D) 同時需要錯誤分類和冪等鍵——缺一不可

**答案**: D

**為什麼對**: 錯誤分類單獨無法防止伺服器已在 timeout 前處理的請求重複。冪等鍵單獨無法幫助從未到達伺服器的請求。需兩者：正確分類錯誤使只有安全重試發生，且冪等鍵使安全重試不重複處理。
**為什麼錯**: A backoff 減少但不消除；B/C 各自單獨不足。
{來源}: HAMZA-Q5

---

## Task 1.5 — Agent SDK Hooks（工具呼叫攔截與資料正規化）

### D1.5a — PostToolUse 正規化異質格式 / normalize heterogeneous formats
**🔑 觸發關鍵字**：`Unix timestamps` `ISO 8601` `numeric status codes` `misinterprets these heterogeneous formats` → 多種後端回傳不同格式，怎麼統一
**判定**：用 PostToolUse hook 攔截工具結果並正規化，在模型處理前

**EN**: Agent integrates with 3 backends returning Unix timestamps, ISO 8601 dates, and numeric status codes. Agent frequently misinterprets heterogeneous formats. Best architectural fix?
- A) Update each backend to return uniform format  B) Add format conversion instructions to system prompt  C) Implement `PostToolUse` hooks that intercept tool results and normalize timestamps/dates/status codes before model processes them  D) Post-processing step after final response to re-format output

**中**: agent 整合 3 個後端分別回傳 Unix 時間戳、ISO 8601 日期、數字狀態碼。agent 常誤解異質格式。最佳架構修法？
- A) 改每個後端回傳統一格式  B) system prompt 加格式轉換說明  C) PostToolUse hook 攔截結果並正規化後再給模型  D) 最終回應後再加工格式化

**答案**: C

**為什麼對**: PostToolUse hook 是攔截和轉換工具結果的正確機制，確保模型看到正規化資料。
**為什麼錯**: A 後端改動可能不可行且引入耦合；B 靠機率服從且加 token（prompt 代替程式）；D 在模型已用不一致資料推理後才正規化，來不及。
{來源}: GITHUB-Q23

---

### D1.5b — Hook 強制業務規則 / hook enforce business rule
**🔑 觸發關鍵字**：`refunds above $500 require manager approval` `violated in approximately 3% of cases` `guarantee compliance` → 如何保證退款上限規則零違規
**判定**：攔截 process_refund 呼叫的 hook，超過 $500 就擋或導向經理審核

**EN**: Policy: refunds above $500 require manager approval. Prompt states rule. Violated in ~3% of cases. Most effective way to guarantee compliance?
- A) Strengthen prompt language  B) Add 10 few-shot examples  C) Hook intercepting outgoing `process_refund` calls, checking amount, blocking/redirecting when >$500  D) Validation step after `process_refund` completes, reversing excess refunds

**中**: 退款超 $500 需經理審核。prompt 已寫規則。約 3% 違規。最有效保證做法？
- A) 加強 prompt 語氣  B) 加 10 個 few-shot  C) hook 攔截 process_refund 呼叫，檢查金額，超過就擋或導向經理  D) process_refund 完成後驗證並退回超額退款

**答案**: C

**為什麼對**: 需保證合規的業務規則必須程式化強制。hook 在執行前攔截提供確定性保證。
**為什麼錯**: A/B 機率改善但無法保證零違規（prompt 代替程式）；D 在行動已執行後才跑，違規已發生。
{來源}: GITHUB-Q24

---

### D1.5c — PostToolUse 精簡 context / trim verbose output
**🔑 觸發關鍵字**：`preserves the full raw output` `hitting context limits faster than expected` → hook 同時保留原始和摘要，context 消耗太快
**判定**：修改 hook 只回格式化摘要給模型，不要同時保留原始輸出

**EN**: PostToolUse hook appends formatted summary but ALSO preserves full raw output. Sessions hitting context limits fast. Most effective change?
- A) Disable hook entirely  B) Modify hook to return only formatted summary, trimming raw output  C) Increase `max_tokens`  D) Switch to pre-processing Bash commands

**中**: PostToolUse hook 同時加摘要又保留完整原始輸出。session 快速撞 context 上限。最有效改法？
- A) 完全停用 hook  B) 修改 hook 只回摘要，裁剪原始輸出  C) 增加 max_tokens  D) 改為預處理 Bash 指令

**答案**: B

**為什麼對**: 同時保留原始和摘要使每次工具呼叫的 context 消耗加倍。只回摘要直接解根因。
**為什麼錯**: A 移除正規化好處；C max_tokens 控制 output 不解 input context 增長；D 需大幅改動。
{來源}: GITHUB-Q25

---

### D1.5d — 攔截 outgoing call vs PostToolUse（擋 vs 轉換）/ when to use which hook
**🔑 觸發關鍵字**：`redact credit-card` `block any payment over` `which hook type` → 阻擋動作 vs 轉換結果，分別用哪種 hook
**判定**：要在執行「前」擋住動作 → outgoing-call 攔截 hook；要在結果回來「後」改內容 → PostToolUse hook。兩者不可混用

**EN**: Agent calls an external payment gateway MCP tool. You must (a) redact credit-card numbers from the tool's verbose response so the model never sees them, and (b) block any payment over $10k from executing at all. Which hook type for each?
- A) PostToolUse for both  B) Outgoing-call interception hook to block the >$10k call; PostToolUse to redact card numbers from the response  C) PostToolUse to block; outgoing-call interception to redact  D) A single outgoing-call interception hook that does both

**中**: agent 呼叫外部支付閘道 MCP 工具。你要（a）把工具冗長回應中的信用卡號遮蔽，讓模型看不到；（b）擋住任何超過 1 萬元的付款被執行。各用哪種 hook？
- A) 兩者都用 PostToolUse  B) outgoing-call 攔截 hook 擋 >1 萬元；PostToolUse 遮蔽回應中的卡號  C) PostToolUse 擋；outgoing-call 攔截遮蔽  D) 單一 outgoing-call 攔截 hook 兩件都做

**答案**: B

**為什麼對**: 阻擋必須在執行前（攔截 outgoing call）；遮蔽在結果回傳後（PostToolUse）。PostToolUse 擋不住已執行的呼叫；outgoing-call 攔截看不到尚未存在的回應。
**為什麼錯**: A/C 把兩種 hook 的時機搞反（虛構功能/誤用）；D 遮蔽需要回應，outgoing-call 攔截階段沒有回應可用。
{來源}: ORIGINAL-1.5

---

### D1.5e — Hook 是預防，稽核是偵測 / prevention vs detection
**🔑 觸發關鍵字**：`nightly batch job that scans logs` `assurance that no agent ever` `insufficient` → 稽核掃 log 抓違規 vs 攔截 hook 預防
**判定**：要「保證不發生」只能用攔截 hook 在執行前擋；事後稽核只能偵測不能預防

**EN**: Compliance wants assurance no agent ever sends data to a webhook not on an allowlist. A teammate proposes a nightly batch job scanning logs and alerting on disallowed webhook calls. Why is this insufficient, and what's correct?
- A) Nightly audit is sufficient — log scanning catches every violation  B) Nightly audit detects violations only after they occur; implement an outgoing-call interception hook that blocks disallowed webhook calls before they execute  C) Nightly audit plus a system prompt forbidding disallowed webhooks  D) Replace the webhook tool with one that has no external calls

**中**: 合規要保證 agent 絕不把資料送到非白名單的 webhook。同事提議每晚批次掃 log、對違規 webhook 呼叫示警。為何不夠？正確做法？
- A) 每晚稽核足夠——掃 log 抓到每次違規  B) 每晚稽核只能在違規發生後偵測；應用 outgoing-call 攔截 hook 在執行前擋掉非白名單 webhook  C) 每晚稽核＋system prompt 禁止非白名單 webhook  D) 把 webhook 工具換成無外部呼叫的版本

**答案**: B

**為什麼對**: 稽核＝事後偵測（harm 已發生）；hook＝執行前預防（確定性保證）。要「保證不發生」需預防。
**為什麼錯**: A 誤把偵測當預防；C 加機率性 prompt 不改變事後性質（prompt 代替程式）；D 移除能力而非強制規則。
{來源}: ORIGINAL-1.5

---

### D1.5f — Hook 要 redirect 不是只 block / block + redirect
**🔑 觸發關鍵字**：`hard-blocks` `legitimate high-value refunds get stopped entirely` `must go to a human approval queue` → hook 不能只擋，要導向替代流程
**判定**：攔截 hook 要「擋住自主執行＋導向替代工作流程（如人工審核）」，不是單純回 error

**EN**: Policy: refunds over $500 go to a human approval queue, not get rejected. Your current hook hard-blocks any process_refund over $500 returning an error. Legitimate high-value refunds get stopped entirely, hurting customers. Correct hook behavior?
- A) Remove the hook, let the agent decide via prompt  B) Configure the hook to block the autonomous refund AND redirect to the human-approval workflow (escalate_to_human) instead of just erroring  C) Raise the threshold to $5000 so fewer refunds are blocked  D) Have the hook auto-approve all refunds to avoid blocking

**中**: 政策：退款超 $500 進人工審核佇列，不是拒絕。目前 hook 硬擋任何超 $500 的 process_refund 並回 error。合法的高額退款被整個擋下，損害客戶。正確 hook 行為？
- A) 移除 hook，讓 agent 用 prompt 決定  B) 設定 hook 擋住自主退款「並」導向人工審核流程（escalate_to_human），而非只回 error  C) 把門檻提高到 $5000 減少被擋的退款  D) 讓 hook 自動通過所有退款避免擋住

**答案**: B

**為什麼對**: hook 應「導向替代工作流程（如人工升級）」——擋＋導向，不是只擋。只回 error 會中斷合法流程。
**為什麼錯**: A 移除保證（prompt 代替程式）；C 改政策門檻而非修 hook 行為；D 完全失去強制意義。
{來源}: ORIGINAL-1.5

---

### D1.5g — 何時「不要」用 hook（比例原則）/ when prompt beats hook
**🔑 觸發關鍵字**：`style preference` `one-sentence TL;DR` `not a compliance or safety rule` → 風格偏好該用 prompt 還是 hook
**判定**：只有需「保證合規」的業務規則才用 hook；無損害後果的風格偏好用 prompt 即可，hook 是過度工程

**EN**: You want the agent to always lead conversation summaries with a one-sentence TL;DR before details. This is a style preference, not a compliance/safety rule. A teammate suggests a PostToolUse hook to enforce it. Sound judgment?
- A) Use the hook — deterministic guarantees are always better than prompts  B) Use a prompt instruction; reserve hooks for business rules requiring guaranteed compliance, since this style preference has no harm if occasionally missed  C) Use both the hook and the prompt for redundancy  D) Neither — TL;DRs aren't supported by the Agent SDK

**中**: 你要 agent 摘要對話時永遠先放一句 TL;DR 再講細節。這是風格偏好，非合規/安全規則。同事建議用 PostToolUse hook 強制。合理判斷？
- A) 用 hook——確定性保證永遠比 prompt 好  B) 用 prompt 指引；hook 留給需保證合規的業務規則，因這風格偏好偶爾漏掉也無損害  C) hook＋prompt 兩者都用做冗餘  D) 都不要——Agent SDK 不支援 TL;DR

**答案**: B

**為什麼對**: hook 增加複雜度，應留給需確定性保證的場景（金錢/安全/合規）。無損害後果的風格偏好，prompt 是合比例選擇（測「何時選 hook」的判斷）。
**為什麼錯**: A 一概而論（過度工程）；C 冗餘無必要；D 虛構不存在的限制（虛構功能）。
{來源}: ORIGINAL-1.5

---

## Task 1.6 — 任務分解策略

### D1.6a — Prompt chaining（可預測多面向）/ prompt chaining
**🔑 觸發關鍵字**：`security vulnerabilities, style compliance, performance implications` `clear, defined criteria` `every pull request` → 固定多面向的審查怎麼分解
**判定**：prompt chaining——每個面向一個聚焦 pass，序列執行

**EN**: Code review must cover 3 aspects for every PR: security, style, performance—each with clear defined criteria. Most appropriate decomposition?
- A) Dynamic adaptive: scan full PR, generate review plan based on findings  B) Prompt chaining with sequential focused passes: one per aspect  C) Single comprehensive pass for all three  D) Three fully independent agents without shared context

**中**: 每個 PR 要審安全、風格、效能，各有明確準則。最適分解策略？

**答案**: B

**為什麼對**: 可預測、定義明確的多面向工作，prompt chaining 序列聚焦 pass 是正確模式，每個 pass 全心注意一個面向。
**為什麼錯**: A 結構已知還用動態分解是多餘開銷；C 注意力稀釋；D 完全隔離失去跨檔整合 context。
{來源}: GITHUB-Q26

---

### D1.6a（變體）— Prompt chaining（固定多面向）
**🔑 觸發關鍵字**：`always has the same aspects` `correctness, security, performance, test coverage` `shortchange whichever comes last` → 固定四面向審查該用什麼分解
**判定**：prompt chaining——固定序列、每面向一個聚焦 pass

**EN**: Review workflow always has same aspects—correctness, security, performance, test coverage. Single-prompt reviews shortchange whichever comes last. Which decomposition?
- A) Dynamic adaptive decomposition  B) Single pass with aspects reordered randomly  C) Four parallel full reviews concatenated  D) Prompt chaining: fixed sequential pipeline, one focused pass per aspect

**中**: 審查固定四面向，單 prompt 總虧待最後的面向。用什麼分解？
- A) 動態適應分解  B) 單 pass 隨機重排面向  C) 四個並行全審查合併  D) prompt chaining：固定序列，每面向一個聚焦 pass

**答案**: D

**為什麼對**: 可預測多面向工作 + 已知結構 = prompt chaining 教科書案例。動態分解適用開放調查；隨機排序將疏忽制度化；並行合併產生矛盾。
**為什麼錯**: A 適用開放探索非固定結構；B 制度化疏忽；C 無去重合併產生矛盾。
{來源}: TT-Q50

---

### D1.6b — 動態適應分解（開放調查）/ dynamic adaptive decomposition
**🔑 觸發關鍵字**：`unknown set of files and services` `scope cannot be known in advance` `root-cause a bug` → 範圍未知的開放調查怎麼分解
**判定**：動態適應分解——先映射受影響範圍，再依發現逐步生成和排優先子任務

**EN**: System must root-cause a bug introduced in past 2 weeks across unknown files/services. Scope cannot be known in advance. Most appropriate decomposition?
- A) Prompt chaining: fixed sequence (check logs, read configs, trace calls)  B) Dynamic adaptive: first map affected services and timeline, then generate/prioritize subtasks based on discoveries  C) Split between two agents: one reads logs, one reads source, report independently  D) Comprehensive search of all changed files, ranked list for manual review

**中**: 要 root-cause 過去兩週引入的 bug，範圍未知無法預知。最適分解？

**答案**: B

**為什麼對**: 開放調查任務需動態適應分解，agent 依中間發現建立調查計畫而非固定序列。靜態 chain 無法適應意外相依。
**為什麼錯**: A 適用可預測多面向審查；C 移除協調智慧需人工介入合成；D 單 pass 啟發式不用模型推理。
{來源}: GITHUB-Q27

---

### D1.6b（變體）— 動態適應分解（開放任務）
**🔑 觸發關鍵字**：`add comprehensive tests to this legacy codebase` `open-ended` → 開放範圍任務怎麼分解
**判定**：適應分解——先映射結構、識別高影響區、建立優先計畫、隨相依發現修正

**EN**: Task is open-ended: "add comprehensive tests to this legacy codebase." Which decomposition fits?
- A) Adaptive: map structure first, identify high-impact areas, create prioritized plan, revise as dependencies discovered  B) Write all tests in one large pass  C) Fixed pipeline: one test file per source file alphabetically  D) Randomly sample 20% of files

**中**: 開放任務「為這個遺留程式庫加全面測試」。用什麼分解？
- A) 適應：先映射結構、識別高影響區、排優先計畫、隨發現修正  B) 一次大 pass 寫全部  C) 固定 pipeline：每原始檔字母序  D) 隨機抽 20%

**答案**: A

**為什麼對**: 開放調查任務需動態適應分解——計畫應隨結構和相依揭露而變。固定 pipeline 適用可預測工作；字母序和隨機抽樣忽略影響。
**為什麼錯**: B 一次生成無法保持 context；C/D 忽略影響排序。
{來源}: TT-Q38

---

### D1.6c — 增量追蹤探索程式庫 / incremental tracing
**🔑 觸發關鍵字**：`understand how payment processing flows` `unfamiliar 500-file codebase` → 怎麼理解大型陌生程式庫的流程
**判定**：增量追蹤——Grep 找入口點，Read 追蹤 import 向外展開

**EN**: Agent must understand how payment processing flows through unfamiliar 500-file codebase. What exploration strategy?
- A) Read all 500 files upfront  B) Incremental tracing: Grep for entry points (route handlers, "processPayment"), then Read to follow imports and trace flow outward  C) Ask developer to paste relevant files  D) Read only README and directory names, infer architecture

**中**: agent 要理解 500 檔陌生程式庫的付款流程。什麼探索策略？
- A) 全部 500 檔先讀  B) 增量追蹤：Grep 入口點，再 Read 追 import 向外展開  C) 請開發者貼相關檔  D) 只讀 README 和目錄名推斷

**答案**: B

**為什麼對**: 增量理解——搜尋入口點再追線——同時符合 context 限制和流程實際連接方式。
**為什麼錯**: A 在無關檔上耗盡 context；C 推給人；D 產生「典型模式」失敗模式。
{來源}: TT-Q39

---

### D1.6a（變體 H）— Prompt chaining（固定管線）
**🔑 觸發關鍵字**：`three steps on every PR` `structure never varies` `which decomposition pattern` → 固定結構 → prompt chaining
**判定**：固定序列管線（prompt chaining），結構穩定不需適應

**EN**: CI code review runs 3 steps on every PR: (1) analyze each file, (2) cross-file integration pass, (3) severity summary. Structure never varies. Which decomposition pattern, and is it right?
- A) Dynamic—appropriate because step 1 could change step 2  B) Fixed sequential pipeline (prompt chaining)—appropriate because structure is stable  C) Evaluator-optimiser—step 3 evaluates prior steps  D) Fixed pipeline but wrong; dynamic would skip unnecessary passes

**中**: CI 審查每 PR 跑三步、結構不變。哪個分解模式？
- A) 動態  B) 固定序列管線（prompt chaining）—適當因結構穩定  C) 評估器-優化器  D) 固定管線但錯誤

**答案**: B

**為什麼對**: prompt chaining 在結構不需依中間發現調整時正確——每步消費前一步輸出。動態分解在此加無益開銷。
**為什麼錯**: A/D 動態分解不適用已知結構；C evaluator-optimiser 需客觀品質信號迭代。
{來源}: HAMZA-Q9

---

## Task 1.7 — Session 狀態、恢復與 Fork

### D1.7a — Resume session 後告知檔案變更 / resume after code changes
**🔑 觸發關鍵字**：`--resume <session-name>` `three core files will be modified overnight` `step away and return tomorrow` → 離開後少數檔被改，怎麼恢復
**判定**：用 --resume 恢復並明確告知哪些檔被改，讓 agent 針對重分析

**EN**: Developer built detailed session investigating auth service. Steps away, returns tomorrow. 3 core files modified overnight. Most reliable resume approach?
- A) Resume with `--resume`, notify agent about changed files so it re-analyzes in context of prior understanding  B) Start completely new session—stale results make resume unreliable  C) Resume without notification; agent detects modifications automatically  D) Use `fork_session` before stepping away, resume from fork

**中**: 開發者用幾小時建立 auth 調查 session，離開明天回來，3 個核心檔今晚被改。最可靠恢復做法？
- A) --resume 恢復並告知被改的檔，讓 agent 在先前理解上重分析  B) 全新 session  C) 直接 resume，agent 自動偵測修改  D) fork_session 再從 fork 恢復

**答案**: A

**為什麼對**: 恢復 session 後少數已知檔被改時，用 --resume 並明確告知 agent 哪些檔變了以針對重分析最有效率。
**為什麼錯**: B 過度保守（少數檔變不用全丟）；C agent 不會自動偵測檔案變更；D 誤用 fork_session（設計給分歧探索非跨時間連續性）。
{來源}: GITHUB-Q28

---

### D1.7a（變體）— Stale session 取代策略
**🔑 觸發關鍵字**：`prior tool results now describe code that no longer exists` `overnight a teammate rewrote two modules` → 工具結果已過時，怎麼恢復
**判定**：stale 廣泛時開新 session，注入先前分析摘要 + 目前模組狀態

**EN**: You resume yesterday's named session, but overnight teammate rewrote 2 modules. Prior tool results now describe non-existent code. Most reliable approach?
- A) Resume as-is; Claude notices discrepancies when edits fail  B) Replay yesterday's entire tool sequence in fresh session  C) Resume and instruct Claude to distrust all earlier conclusions  D) Start new session, inject structured summary of prior analysis plus current state of changed modules

**中**: 恢復昨天 session，但同事連夜重寫了 2 個模組。先前工具結果描述的是不存在的程式碼。最可靠做法？
- A) 直接恢復，Claude 編輯失敗時會發現差異  B) 在新 session 重播昨天全部工具呼叫  C) 恢復並叫 Claude 不信任所有早期結論  D) 開新 session，注入先前分析摘要 + 被改模組的目前狀態

**答案**: D

**為什麼對**: 工具結果廣泛過時時，恢復會傳播錯誤信念。新 session + 結構化摘要保留有價值結論而不帶過時證據。（若只有少數檔變，恢復並指名變更檔也可。）
**為什麼錯**: A 編輯失敗才發現太晚；B 全重播浪費；C 全面不信任浪費 session 價值。
{來源}: TT-Q17

---

### D1.7b — fork_session 分歧探索 / fork for divergent approaches
**🔑 觸發關鍵字**：`two divergent architectural approaches` `both explorations start from the same analysis baseline` → 同一基準探索兩個不同方向
**判定**：用 fork_session 從共享基準建立兩個獨立分支

**EN**: Completed initial analysis of competitor's API. Want to explore 2 divergent approaches (feature parity vs differentiation), both from same baseline. Which session approach?
- A) Two separate new sessions with copy of findings  B) Use `--resume` twice in parallel  C) Use `fork_session` to create 2 independent branches from current session  D) Continue in same session, use `/compact` between explorations

**中**: 完成競爭者 API 初步分析。想從同基準探索兩個不同方向（功能對等 vs 差異化）。哪個 session 做法？

**答案**: C

**為什麼對**: fork_session 專為從共享分析基準建立獨立分支探索分歧方法而設計。每分支繼承共同發現可獨立探索。
**為什麼錯**: A 需複製 context 且不保留 live session 狀態；B --resume 循序續單一 session 非並行分支；D /compact 破壞性清除第二探索所需的基準 context。
{來源}: GITHUB-Q29

---

### D1.7b（變體）— fork_session 分歧探索
**🔑 觸發關鍵字**：`two incompatible testing strategies` `from that same baseline` → 同一基準比較兩個不相容策略
**判定**：fork_session——各自繼承共享分析、獨立分歧

**EN**: After long shared codebase analysis, want to evaluate 2 incompatible testing strategies (mocking-heavy vs integration-first) from same baseline. Which mechanism?
- A) --resume in one session, alternating strategies  B) One session with /compact between strategy discussions  C) `fork_session` creating independent branches that each inherit shared analysis and diverge  D) Two brand-new sessions re-analyzing from scratch

**中**: 長時間共享程式庫分析後，想從同基準評估兩個不相容測試策略。哪個機制？

**答案**: C

**為什麼對**: fork_session 專為從共享基準探索分歧方法而存在，不需重付分析成本也不讓兩探索互相污染。
**為什麼錯**: A 交替混合 context；B /compact 清除基準；D 丟棄基準。
{來源}: TT-Q18

---

### D1.7c — 結構化狀態持久化（崩潰恢復）/ structured state persistence
**🔑 觸發關鍵字**：`sometimes crashes hours in, losing everything` `make the workflow resumable` → 長跑任務崩潰怎麼恢復
**判定**：每個 agent 匯出結構化狀態到已知位置，恢復時 coordinator 載入 manifest 注入 prompt

**EN**: Multi-agent exploration of huge monorepo sometimes crashes hours in, losing everything. How to make workflow resumable?
- A) Log all output for human manual reconstruction  B) Increase heartbeat timeout so crashes less frequent  C) Rerun from scratch—determinism guarantees identical results  D) Each agent exports structured state to known location; on resume coordinator loads manifest and injects state into agent prompts

**中**: 大型 monorepo 多 agent 探索偶爾跑幾小時後崩潰全丟。怎麼讓工作流程可恢復？
- A) 記錄全部輸出供人工重建  B) 增加心跳逾時減少崩潰  C) 從頭重跑——確定性保證相同結果  D) 每個 agent 匯出結構化狀態，恢復時 coordinator 載入 manifest 注入 prompt

**答案**: D

**為什麼對**: 結構化狀態持久化 + coordinator 載入 manifest 是崩潰恢復模式：工作存活於 process 之外。
**為什麼錯**: A 人工重建不規模化；B 減頻率不減成本；C LLM 執行不具確定性。
{來源}: TT-Q40

---

### D1.7a（變體 H）— Stale session 新 session + 摘要
**🔑 觸發關鍵字**：`team merged a major refactor of the auth module` `prior findings` `continue analysis` → 大規模重構使先前工具結果過時
**判定**：開新 session，注入有效發現的結構化摘要 + 標明哪些變了

**EN**: Last week's deep codebase exploration session mapped auth flows. Since then, team merged major refactor of auth module. Want to continue using prior findings. Most reliable approach?
- A) Resume prior session—it has full codebase map  B) Start new session, re-explore from scratch  C) Start new session, inject structured summary of valid prior findings, note auth module changed  D) Resume and instruct Claude to ignore previous auth observations

**中**: 上週深度探索 session 映射了 auth 流程。之後團隊合併了 auth 大重構。想繼續用先前發現。最可靠做法？

**答案**: C

**為什麼對**: auth 模組重構使該區域的先前工具結果過時——恢復會把它們當當前匯入。新模式：新 session + 有效發現摘要 + 標明變更。
**為什麼錯**: A 匯入過時結果；B 全重探索浪費；D 忽略觀察不等於正確重分析。
{來源}: HAMZA-Q11

---

### D1.7b（變體 H）— fork_session 分歧探索
**🔑 觸發關鍵字**：`two competing architectural approaches` `same codebase analysis` `stay independent` `findings don't cross-contaminate` → 同基準探索兩方向
**判定**：fork_session

**EN**: Want to explore two competing architectural approaches (sequential vs parallel fan-out) from same codebase analysis. Both must stay independent. Which mechanism?
- A) Two separate terminal sessions, manually sync  B) --resume with two session names  C) fork_session to create two independent branches from shared baseline  D) Two Task calls in single coordinator response

**中**: 從同 codebase 分析探索兩個競爭架構方案。需獨立不交叉污染。哪個機制？

**答案**: C

**為什麼對**: fork_session 從共享基準建立獨立探索分支。--resume 線性續接非分支。Task 呼叫是子 agent spawn 非分支。
**為什麼錯**: A 不共享先前分析；B --resume 不分支；D Task 呼叫是 spawn 非分支。
{來源}: HAMZA-Q10

---
---

# Domain 2: Tool Design & MCP Integration（18%）

---

## Task 2.1 — 工具介面設計與描述

### D2.1a — 擴充工具描述（根因解）/ expand tool descriptions
**🔑 觸發關鍵字**：`minimal descriptions` `accept similar identifier formats` `most effective first step` → 工具描述太短 + 選錯工具，改善工具選擇的第一步
**判定**：擴充工具描述（格式、範例、邊界、vs 相似工具），低成本高槓桿

**EN**: Agent frequently calls `get_customer` when users ask about orders. Both tools have minimal descriptions and accept similar identifier formats. Most effective first step?
- A) Add few-shot examples to system prompt  B) Expand each tool's description: input formats, example queries, edge cases, boundaries vs similar tools  C) Routing layer parsing user input  D) Consolidate both into single `lookup_entity` tool

**中**: agent 常在問訂單時叫 get_customer。兩工具描述太短、接受相似識別碼。最有效第一步？

**答案**: B

**為什麼對**: 工具描述是 LLM 工具選擇的主要機制。B 直接解根因，低成本高槓桿。
**為什麼錯**: A 加 token 沒治根因；C 過度工程繞過語意理解；D 是有效架構選擇但不是「第一步」該做的。
{來源}: GITHUB-Q2（同官方範例 Q2）

---

### D2.1a（變體）— 擴充工具描述
**🔑 觸發關鍵字**：`one-line descriptions` `Retrieves customer information / Retrieves order details` → 同上根因是描述不足
**判定**：擴充描述（格式、範例、邊界、vs 另一工具）

**EN**: Agent frequently calls get_customer for order queries. Both tools have one-line descriptions and similar identifier formats. Most effective first step?
- A) Pre-processing routing layer matching keywords  B) Merge both into lookup_entity  C) Eight few-shot examples in system prompt  D) Expand each tool's description with accepted formats, example queries, edge cases, guidance on when to use vs the other

**中**: agent 常在問訂單時叫 get_customer。兩工具一行描述、相似識別碼。最有效第一步？

**答案**: D

**為什麼對**: 工具描述是 LLM 選擇工具的主要機制；描述不足是根因。擴充是低投入高槓桿第一步。
**為什麼錯**: A 過度工程；B 改架構非第一步；C 加 token 沒治根因。
{來源}: TT-Q5

---

### D2.1b — 工具描述加格式限制 / format constraints in description
**🔑 觸發關鍵字**：`passes free-text descriptions` `required ISO-8601 timestamp format` `description reads "Retrieves order details"` → agent 亂傳格式，工具常出錯，怎麼修工具定義
**判定**：在工具描述加輸入格式限制、接受值格式、範例輸入

**EN**: `lookup_order` returns errors—agent passes "order from last Tuesday" instead of ISO-8601. Description: "Retrieves order details given a date or identifier." Most direct fix?
- A) Add input format constraints, accepted formats, example inputs to tool description  B) System prompt instruction "Always use ISO-8601"  C) Input schema validation rejecting malformed inputs  D) Split into `lookup_order_by_id` and `lookup_order_by_date`

**中**: lookup_order 常出錯——agent 傳「上週二的訂單」而非 ISO-8601。描述只寫 "Retrieves order details given a date or identifier"。最直接修法？
- A) 工具描述加格式限制、接受格式、範例輸入  B) system prompt 加 "Always use ISO-8601"  C) 加輸入 schema 驗證拒絕錯誤格式  D) 拆成 lookup_order_by_id 和 lookup_order_by_date

**答案**: A

**為什麼對**: 工具描述是模型了解如何呼叫工具的主要機制。加格式限制和範例給模型決策時需要的資訊。
**為什麼錯**: B 加 token 且比工具特定描述脆弱；C 加驗證但不防模型送錯，製造不必要錯誤循環；D 解的是消歧問題不是格式指引。
{來源}: GITHUB-Q30

---

### D2.1c — 重命名重疊工具 / rename overlapping tools
**🔑 觸發關鍵字**：`overlapping names and descriptions` `get_account_info` `fetch_account_details` `retrieve_customer_record` `frequently picks the wrong tool` → 名稱描述太像導致選錯工具
**判定**：重命名反映各自資料來源，重寫描述說明回傳什麼、查哪個後端、什麼場景用

**EN**: 3 tools with overlapping names/descriptions: `get_account_info`, `fetch_account_details`, `retrieve_customer_record`—all different backends. Agent picks wrong tool. Best fix?
- A) System prompt listing all three with usage rules  B) Rename to reflect distinct data sources, rewrite descriptions explaining what each returns, what backend, what use case  C) Consolidate all into one tool with `source` parameter  D) Randomize which tool agent calls, merge responses

**中**: 3 個工具名稱描述重疊、後端不同。agent 常選錯。最佳修法？
- A) system prompt 列出三個加使用規則  B) 重命名反映資料來源，重寫描述說明回傳什麼、查哪裡、何時用  C) 合併成一個帶 source 參數  D) 隨機選再合併回應

**答案**: B

**為什麼對**: 模糊或重疊的名稱描述造成錯誤路由。重命名反映不同後端、寫描述說明各回什麼/資料哪來/何時用是正確修法。
**為什麼錯**: A 可能減少錯誤但不修根因（描述仍無法區分）；C 把三個專業工具塌成一個通用工具+參數，把路由負擔丟回模型；D 不是可行架構。
{來源}: GITHUB-Q31

---

### D2.1c（變體）— 重命名重疊工具
**🔑 觸發關鍵字**：`analyze_content` `analyze_document` `misrouted constantly` `one processes web results, other processes PDFs` → 名字太像，一個處理網頁一個處理 PDF，怎麼修
**判定**：重命名反映用途 + 重寫描述

**EN**: Two tools—`analyze_content` ("Analyzes content and returns insights") and `analyze_document` ("Analyzes documents")—get misrouted. One processes web results, other PDFs. Right fix?
- A) Lower temperature for deterministic selection  B) System prompt rule "use analyze_content for anything from web"  C) Delete one, extend other for both inputs  D) Rename to reflect purpose (extract_web_results, analyze_pdf_document), rewrite descriptions with inputs/outputs/when-to-use

**中**: analyze_content 和 analyze_document 名字太像常被誤路由。一個處理網頁結果一個處理 PDF。正確修法？
- A) 降 temperature  B) system prompt 加規則  C) 刪一個擴充另一個  D) 重命名反映用途，重寫描述

**答案**: D

**為什麼對**: 名稱描述的功能重疊是誤路由根因；重命名 + 差異化描述消除它。
**為什麼錯**: A temperature 不解模糊；B 關鍵字規則脆弱；C 改架構而非修根因。
{來源}: TT-Q27

---

### D2.1d — 增強 MCP 工具描述勝過內建工具 / enhance MCP description
**🔑 觸發關鍵字**：`keeps using built-in Grep instead of the server's semantic search` `description "Searches code"` → agent 不用 MCP 語意搜尋而用內建 Grep
**判定**：增強 MCP 工具描述，詳細說明能力、輸入、輸出

**EN**: Agent keeps using built-in Grep instead of MCP server's semantic search tool (description: "Searches code"). What to do?
- A) Remove Grep from allowed tools  B) Lower MCP server latency  C) Enhance MCP tool's description explaining capabilities, inputs, outputs so agent sees why it beats Grep for semantic queries  D) System prompt rule "built-in tools deprecated"

**中**: agent 一直用內建 Grep 而非 MCP 語意搜尋（描述只寫 "Searches code"）。怎麼辦？
- A) 從 allowed tools 移除 Grep  B) 降 MCP 延遲  C) 增強 MCP 工具描述，詳述能力/輸入/輸出  D) system prompt 規則「內建工具已棄用」

**答案**: C

**為什麼對**: agent 靠描述選工具；三字描述無法與充分理解的內建工具競爭。增強描述是根因修法。
**為什麼錯**: A 移除 Grep 破壞正當內容搜尋；B agent 沒有延遲回饋迴圈；D 通用棄用規則靠關鍵字脆弱。
{來源}: TT-Q34

---

### D2.1a（變體 H）— 擴充工具描述
**🔑 觸發關鍵字**：`minimal descriptions` `accept similar identifier formats` `most effective first step` → 擴充工具描述
**判定**：擴充描述（格式/範例/邊界/vs 相似工具）

**EN**: Agent frequently calls get_customer when users ask about orders. Both tools have minimal descriptions and similar identifier formats. Most effective first step?
- A) Add few-shot examples  B) Expand each tool's description: input formats, example queries, edge cases, boundaries vs similar tools  C) Routing layer parsing user input  D) Consolidate both into single lookup_entity

**中**: agent 常在問訂單時叫 get_customer。兩工具描述太短、相似識別碼。最有效第一步？

**答案**: B

**為什麼對**: 工具描述是路由機制。最便宜層修根因——低成本高槓桿。`[過度工程]` for C/D
**為什麼錯**: A 加 token 治症狀；C 過度工程；D 成本遠高於描述編輯。
{來源}: HAMZA-Q12

---

### D2.1c（變體 H）— 重命名重疊工具
**🔑 觸發關鍵字**：`analyze_content` "analyzes content and extracts key information" `analyze_document` "analyzes documents" `45% misrouting` → 名稱太像
**判定**：重命名反映用途 + 重寫描述

**EN**: Web search has `analyze_content` ("analyzes content and extracts key information"), document analysis has `analyze_document` ("analyzes documents and extracts key information"). 45% misrouting. How to address?
- A) Few-shot examples  B) Rename analyze_content to extract_web_results, update both descriptions to specify input types and boundaries  C) Merge into single tool  D) System prompt instruction

**中**: 兩工具描述近似，45% 誤路由。怎麼修？

**答案**: B

**為什麼對**: 近似描述是根因。重命名 + 差異化描述消除功能重疊。
**為什麼錯**: A/D 不修根因；C 犧牲專業化。
{來源}: HAMZA-Q13

---

### D2.1e — 審計 system prompt 關鍵字衝突 / audit system prompt keywords
**🔑 觸發關鍵字**：`after expanding tool descriptions` `30% still route to the wrong tool` `what should you investigate next` → 描述改了仍誤路由
**判定**：審計 system prompt 中是否有關鍵字敏感指令覆蓋了改善的描述

**EN**: After expanding tool descriptions, 30% of requests still route to wrong tool. What to investigate next?
- A) Add 10-15 more few-shot examples  B) Audit system prompt for keyword-sensitive instructions creating unintended tool associations  C) Merge the two tools  D) Deploy routing classifier

**中**: 擴充描述後仍有 30% 誤路由。下一步查什麼？

**答案**: B

**為什麼對**: 即使改善了工具描述，system prompt 中的指令如 "Always look up the customer first" 會建立關鍵字-工具關聯覆蓋描述。修法是移除這些關聯。
**為什麼錯**: A 加更多範例不修衝突；C 改架構；D 過度工程。
{來源}: HAMZA-Q14

---

## Task 2.2 — MCP 工具結構化錯誤回應

### D2.2a — 結構化錯誤 context（智慧復原）/ structured error context
**🔑 觸發關鍵字**：`times out` `failure information flows back to the coordinator` `best enables intelligent recovery` → 子 agent 失敗 + 要讓 coordinator 智慧復原
**判定**：回傳結構化錯誤 context（失敗類型、嘗試查詢、部分結果、替代方案）

**EN**: Web search subagent times out. How should failure flow back to coordinator to best enable intelligent recovery?
- A) Structured error context: failure type, attempted query, partial results, potential alternative approaches  B) Auto retry with backoff, return generic "search unavailable" after exhaustion  C) Catch timeout, return empty result set marked successful  D) Propagate exception to top-level handler terminating entire workflow

**中**: 網搜子 agent timeout。失敗資訊怎麼流回 coordinator 以利智慧復原？

**答案**: A

**為什麼對**: 結構化錯誤 context 給 coordinator 做智慧復原決策所需的資訊。
**為什麼錯**: B generic status 隱藏 context；C 壓制錯誤偽裝成功阻斷復原（壓制錯誤陷阱）；D 不必要地終止整個工作流程。
{來源}: GITHUB-Q8（同官方範例 Q8）

---

### D2.2a（變體）— 結構化錯誤 context
**🔑 觸發關鍵字**：`times out mid-research` `best enables the coordinator to recover intelligently` → 同上
**判定**：回傳結構化錯誤 context

**EN**: Web search subagent times out mid-research. Which failure response best enables coordinator to recover intelligently?
- A) Uncaught exception terminating whole workflow  B) Generic "search unavailable" after internal retries  C) Structured error context: failure type, attempted query, partial results, alternative approaches  D) Empty result set marked successful

**中**: 網搜子 agent 研究中 timeout。哪個回應最能讓 coordinator 智慧復原？

**答案**: C

**為什麼對**: coordinator 只有在知道失敗了什麼、救回了什麼時才能選擇重試/換法/重路由/帶部分結果續行。
**為什麼錯**: A 全終止丟棄可恢復工作；B generic status 隱藏資訊；D 壓制錯誤靜默腐蝕報告。
{來源}: TT-Q29

---

### D2.2b — 結構化錯誤 metadata（區分類別）/ structured error metadata
**🔑 觸發關鍵字**：`same error response for all failures` `{"status": "error", "message": "Operation failed"}` `network timeouts, invalid refund amounts, fraud detection, expired order IDs` → 所有錯誤回同樣訊息，怎麼讓 agent 分辨
**判定**：回傳結構化 metadata：errorCategory（transient/validation/permission/business）、isRetryable、人類可讀說明

**EN**: `process_refund` returns same error for all failures. Triggered by: timeouts, invalid amounts, fraud blocks, expired IDs. Agent handles all by apologizing. Best error design?
- A) Different HTTP status codes per failure type  B) Structured metadata: `errorCategory` (transient/validation/permission/business), `isRetryable`, human-readable explanation  C) Verbose error log with full stack trace  D) Numeric error code mapped in system prompt

**中**: process_refund 所有錯誤回同訊息。涵蓋 timeout、無效金額、詐欺、過期 ID。agent 一律道歉。最佳錯誤設計？
- A) 不同 HTTP 狀態碼  B) 結構化 metadata：errorCategory、isRetryable、人類可讀說明  C) 詳細錯誤 log 含完整 stack trace  D) 數字錯誤碼在 system prompt 對應

**答案**: B

**為什麼對**: 結構化 metadata 給 agent 選正確復原路徑：暫時錯誤重試、驗證錯誤請客戶修正、業務規則封鎖則說明政策。
**為什麼錯**: A HTTP 語意不一定對應所有失敗類別；C 過度細節耗 context 不改善決策；D 把復原邏輯編碼在 system prompt 而非原則性錯誤結構。
{來源}: GITHUB-Q32

---

### D2.2b（變體）— 結構化錯誤 metadata
**🔑 觸發關鍵字**：`{"isError": true, "message": "failed"}` for every problem `oversized documents, malformed PDFs, permission-restricted files` → 同上所有錯誤回相同
**判定**：結構化 errorCategory + isRetryable + 說明

**EN**: MCP tool returns `{"isError": true, "message": "failed"}` for every problem—oversized docs, malformed PDFs, permission-restricted files. Agent responds identically. Fix?
- A) Structured metadata: errorCategory (validation/permission/transient), isRetryable, description—so agent can chunk, skip, or retry  B) Map every error to numeric code from internal wiki  C) Tool retries internally until it processes, hiding errors  D) Log server-side, always return success

**中**: MCP 工具所有問題都回相同錯誤——超大文件、壞 PDF、權限受限。agent 一律回應。怎麼修？
- A) 結構化 metadata：errorCategory、isRetryable、說明——讓 agent 選分塊/跳過/重試  B) 數字碼對應 wiki  C) 工具內部重試到成功，隱藏錯誤  D) 伺服器記 log，永遠回成功

**答案**: A

**為什麼對**: 統一錯誤回應阻止差異化復原：超大文件需分塊、權限錯誤需跳過/升級、timeout 該重試。結構化類別和 retryability 旗標啟用這些決策。靜默偽成功是典型反模式。
**為什麼錯**: B 數字碼查 wiki 維護困難；C 壓制錯誤（壓制錯誤陷阱）；D 偽裝成功。
{來源}: TT-Q57

---

### D2.2c — isError 旗標 vs 空結果 / distinguish access failure from empty result
**🔑 觸發關鍵字**：`{"results": [], "status": "success"}` `search API was actually down` `returning empty results for all queries` → timeout 和真的沒結果都回空 list，怎麼區分
**判定**：用 isError 旗標標記存取失敗，空結果只用於真正無匹配

**EN**: Web search returns `{"results": [], "status": "success"}`. Subagent reports "successful but no results." Later discover API was down returning empty. What change prevents confusion?
- A) Always return non-empty array with fallback content  B) Distinguish access failures (backend unreachable) from valid empty results (no matches), using `isError` for former  C) Add `confidence` field so agent infers real vs failure  D) Auto retry in MCP tool

**中**: 網搜回空結果。子 agent 報「成功但無結果」。後來發現 API 其實掛了。怎麼修？
- A) 永遠回非空陣列含 fallback 內容  B) 區分存取失敗（用 isError）和真正空結果（成功但無匹配）  C) 加 confidence 欄讓 agent 推斷  D) MCP 工具自動重試

**答案**: B

**為什麼對**: 存取失敗和真正空結果是根本不同的條件，需不同 agent 回應。isError 標存取失敗、空結果只用於真正無匹配。
**為什麼錯**: A 偽造內容遮蔽失敗；C 真正空結果上 confidence 無意義；D 本地重試不解 agent 無法區分兩條件的問題。
{來源}: GITHUB-Q33

---

### D2.2c（變體）— isError vs 空結果
**🔑 觸發關鍵字**：`sometimes times out, and sometimes legitimately finds no orders` `both cases currently return an empty list` → 同上
**判定**：結構化錯誤標失敗，正常空結果標真正無匹配

**EN**: `lookup_order` sometimes times out, sometimes legitimately finds no orders. Both return empty list. Why is this a problem?
- A) Timeouts should always terminate conversation  B) Empty lists consume more context tokens  C) Agent cannot distinguish access failure needing retry from valid empty result—may present incomplete data as truth  D) MCP spec forbids empty arrays from list-returning tools

**中**: lookup_order 有時 timeout 有時真的沒訂單，都回空 list。為什麼是問題？
- A) timeout 該終止對話  B) 空 list 消耗更多 token  C) agent 無法區分需重試的存取失敗和有效空結果——可能把不完整資料當真  D) MCP 規範禁止空陣列

**答案**: C

**為什麼對**: timeout 是暫時存取失敗；零匹配是成功查詢。混為一談表示 agent 既不能正確重試也不能信任資料。修法：失敗用結構化錯誤（isError、category、retryability），無匹配用正常空結果。
**為什麼錯**: A 不必終止；B 不正確；D 非規範。
{來源}: TT-Q7

---

### D2.2d — isRetryable: false（業務規則封鎖）/ isRetryable false
**🔑 觸發關鍵字**：`isError: true, "message": "Refund blocked"` `interprets as transient failure and retries three times` `each retry generates a separate fraud alert` → agent 把業務封鎖當暫時錯誤重試
**判定**：加 `isRetryable: false` + 客戶適當說明，區分業務封鎖與暫時系統錯誤

**EN**: `check_fraud_risk` returns `{"isError": true, "message": "Refund blocked"}`. Agent treats as transient, retries 3×, each generating fraud alert. Missing element?
- A) Add `retry_after` timestamp  B) Add `isRetryable: false` and customer-appropriate explanation distinguishing business block from transient error  C) Suppress isError for fraud blocks, return `blocked: true` as success  D) Include fraud risk score for agent to decide

**中**: check_fraud_risk 回退款被封鎖。agent 當暫時錯誤重試 3 次，每次生詐欺警報。缺什麼？
- A) 加 retry_after 時間戳  B) 加 isRetryable: false 和客戶適當說明，區分業務封鎖與暫時錯誤  C) 壓制 isError，改回 blocked: true 成功  D) 加詐欺風險分數

**答案**: B

**為什麼對**: 業務規則封鎖是不可重試錯誤。isRetryable: false 表示重試無效，防止觸發合規警報的冗餘嘗試。
**為什麼錯**: A 暗示封鎖是暫時可重試（相反）；C 隱藏錯誤性質使復原邏輯不清；D 提供 agent 可能無權處理的風險資料。
{來源}: GITHUB-Q34

---

### D2.2d（變體）— isRetryable: false（退款政策）
**🔑 觸發關鍵字**：`violates refund policy` `{\"isError\": true, \"message\": \"Operation failed\"}` `retries the identical call three times` → 業務封鎖被當暫時錯誤
**判定**：結構化業務錯誤 + retriable: false + 客戶友善說明

**EN**: When `process_refund` violates refund policy, returns `{"isError": true, "message": "Operation failed"}`. Agent retries identical call 3×. How to redesign error response?
- A) Return isError: false with empty result so agent moves on  B) Same message but add exponential backoff  C) Raise unhandled exception terminating conversation  D) Structured metadata: errorCategory "business", retriable: false, customer-friendly explanation of policy limit

**中**: process_refund 違反退款政策時回 Operation failed。agent 重試 3 次。怎麼重新設計？
- A) 回 isError: false 空結果讓 agent 跳過  B) 同訊息加 backoff  C) 拋未處理例外終止對話  D) 結構化 metadata：errorCategory "business"、retriable: false、客戶友善政策說明

**答案**: D

**為什麼對**: 統一 generic 錯誤阻止 agent 做復原決策。結構化業務錯誤 retriable: false 停止浪費重試，客戶友善描述讓 agent 正確傳達政策。偽裝成功或終止 session 都是反模式。
**為什麼錯**: A 壓制錯誤；B backoff 不解問題；C 過度終止。
{來源}: TT-Q6

---

### D2.2c（變體 H）— isError vs 空結果（統一問題）
**🔑 觸發關鍵字**：`{"isError": false, "results": []}` `{"isError": true, "message": "Database timeout"}` `unifying both to {"status": "no_results"}` `why is this problematic` → 提議統一存取失敗和空結果
**判定**：統一存取失敗和空結果會破壞 coordinator 的復原決策

**EN**: One tool returns `{"isError": false, "results": []}` for no papers. Another returns `{"isError": true, "message": "Database timeout"}` for failure. Teammate proposes unifying to `{"status": "no_results"}`. Why problematic?
- A) isError required by MCP spec  B) Conflating access failure with valid empty result prevents coordinator from knowing whether to retry—destroying recovery logic  C) Agents always retry on isError:true  D) status field not recognized MCP format

**中**: 一個工具無結果時回 isError:false+空陣列，另一個失敗時回 isError:true。同事提議統一成 {"status":"no_results"}。為什麼有問題？

**答案**: B

**為什麼對**: isError:true = 查不到（需重試/升級）；isError:false+空 = 查了沒有（繼續用替代方案）。統一使兩者看起來相同，完全破壞復原決策信號。`[壓制錯誤]`
**為什麼錯**: A/C/D 都不是核心原因。
{來源}: HAMZA-Q16

---

### D2.2e — 三種結果區分（成功/空/失敗）/ distinguish three outcomes
**🔑 觸發關鍵字**：`academic databases returned 15 papers` `industry reports returned '0 results found'` `patent databases returned 'Connection timeout'` → 三種不同結果需不同回應
**判定**：三種結果分開回傳——成功（results）、有效空（isError:false+空）、存取失敗（isError:true+結構化 context）

**EN**: Web search queries three categories: academic (15 papers), industry ("0 results found"), patent ("Connection timeout"). What error propagation enables best recovery decisions?
- A) Single combined error status for all three  B) Return only academic results, silently discard others  C) Return all three separately: academic as success, industry as isError:false with empty results, patent as isError:true with structured error context  D) Auto-retry patent internally, return unified result

**中**: 網搜查三類：學術（15 篇）、產業（0 結果）、專利（連線逾時）。什麼錯誤傳播最能支援復原決策？
- A) 合併三類單一狀態  B) 只回學術結果  C) 三類分開回：學術成功、產業 isError:false+空、專利 isError:true+結構化 context  D) 內部自動重試專利

**答案**: C

**為什麼對**: 每種結果需不同 coordinator 回應：成功=繼續、有效空=不需重試、存取失敗=可能值得重試。混淆（A/B）破壞精準復原。靜默重試（D）隱藏失敗 context。`[壓制錯誤]`
**為什麼錯**: A 合併破壞信號；B 靜默丟棄；D 隱藏 context。
{來源}: HAMZA-Q52

---

## Task 2.3 — 工具分配與 tool_choice

### D2.3a — 最小權限 + scoped 工具 / scoped verify_fact
**🔑 觸發關鍵字**：`2-3 round trips` `85% are simple fact-checks` `reduce overhead while maintaining reliability` → 大量簡單查證 + 少量複雜，怎麼減 round trip
**判定**：給 synthesis agent 一個 scoped verify_fact 工具處理 85% 簡單情況，複雜的仍走 coordinator

**EN**: Synthesis agent needs to verify claims—creates 2-3 round trips per task, +40% latency. 85% are simple fact-checks; 15% need deeper investigation. Most effective approach?
- A) Give synthesis agent scoped `verify_fact` tool for simple lookups; complex verifications still delegate to web search via coordinator  B) Accumulate all verification needs, batch to coordinator at end  C) Give synthesis agent access to all web search tools  D) Have web search agent proactively cache extra context

**中**: synthesis 常要驗證 claim，每任務多 2-3 趟、延遲 +40%。85% 簡單查證、15% 需深入。最有效做法？

**答案**: A

**為什麼對**: 最小權限原則——只給 85% 常見情況所需（簡單查證），複雜的仍走原協調。
**為什麼錯**: B 製造阻塞相依；C 過度配置 synthesis agent（違反最小權限）；D 靠投機式快取不可靠。
{來源}: GITHUB-Q9（同官方範例 Q9）

---

### D2.3a（變體）— scoped verify_fact
**🔑 觸發關鍵字**：`every verification routes back through the coordinator` `85% are simple lookups` `15% need real investigation` → 同上
**判定**：scoped verify_fact 工具給簡單情況，複雜仍走 coordinator

**EN**: Synthesis agent verification routes back through coordinator to search agent, adding round trips. 85% simple lookups, 15% need investigation. Best design?
- A) Give synthesis agent full web search toolset  B) Search agent proactively caches extra context  C) Give synthesis agent scoped `verify_fact` for simple lookups; keep complex through coordinator  D) Batch all verifications to end of synthesis pass

**中**: synthesis 驗證全繞 coordinator 加 round trip。85% 簡單、15% 需調查。最佳設計？

**答案**: C

**為什麼對**: 窄範圍跨角色工具服務高頻簡單情況且遵守最小權限，coordinator 路徑處理複雜少數。全工具存取 invite 跨專業誤用，batching 製造阻塞相依，投機快取無法預測驗證需求。
**為什麼錯**: A 違反最小權限；B 投機快取不可靠；D 製造阻塞相依。
{來源}: TT-Q26

---

### D2.3b — 工具過度配置降低選擇可靠度 / over-provisioning
**🔑 觸發關鍵字**：`access to all 18 tools` `web search, file reading, database queries, email sending` `more tools provide more flexibility` → 給 agent 過多工具
**判定**：限制每個 agent 到角色相關的 4-5 個工具——大工具集增加決策複雜度降低選擇可靠度

**EN**: Synthesis agent given all 18 tools reasoning "more tools = more flexibility." What problem does this introduce?
- A) Agent refuses to call tools—overwhelmed by choices  B) Access to tools outside specialization increases misuse likelihood (initiating searches instead of synthesizing)  C) 18 tools exceed context window limit for tool schemas  D) Additional tools slow agent because model must read all descriptions

**中**: synthesis agent 獲得全部 18 個工具。會引入什麼問題？
- A) 拒絕呼叫工具  B) 存取專業外工具增加誤用可能（如自己發起搜尋而非合成）  C) 18 個工具超過 schema context 上限  D) 額外工具讓模型讀描述變慢

**答案**: B

**為什麼對**: 給 agent 存取專業外工具降低工具選擇可靠度。synthesis agent 有網搜工具會自己搜而非用已提供的 findings。
**為什麼錯**: A 過度陳述（agent 仍會呼叫工具但可能選錯）；C 不是現實失敗模式；D 誤述描述如何影響延遲。
{來源}: GITHUB-Q35

---

### D2.3b（變體）— 限制工具數量
**🔑 觸發關鍵字**：`every subagent was configured with all 18 tools` `tool misuse and misselection are rising` → 同上
**判定**：每子 agent 限制到角色相關 4-5 個工具

**EN**: Every subagent configured with all 18 tools. Tool misuse/misselection rising. What does the design principle say?
- A) Keep all 18 but sort most relevant first  B) Consolidate 18 into 3 mega-tools with mode parameter  C) Restrict each subagent to 4-5 tools relevant to its role—large sets increase decision complexity  D) Keep all 18, add prompt instruction to use only role-appropriate

**中**: 每個子 agent 都配全部 18 工具。誤用上升。設計原則怎麼說？
- A) 保留 18 個但排序  B) 合併成 3 個帶 mode 參數的大工具  C) 限制每子 agent 到 4-5 個角色相關工具——大工具集增加決策複雜度降低可靠度  D) 保留全部，prompt 說只用角色相關的

**答案**: C

**為什麼對**: 工具數量直接影響選擇可靠度；給 agent 專業外工具會誤用。每角色 scoped 工具存取是原則。排序和 prompt 告誡留下決策複雜度，大工具把選擇錯誤換成參數錯誤。
**為什麼錯**: A 排序不解決策複雜度；B mega-tool 換參數錯誤；D prompt 告誡留下問題（prompt 代替程式）。
{來源}: TT-Q28

---

### D2.3c — tool_choice 強制特定工具 / force specific tool
**🔑 觸發關鍵字**：`guarantee the agent calls generate_summary on every invocation` `not optionally` → 如何保證每次必呼叫特定工具
**判定**：`tool_choice: {"type": "tool", "name": "generate_summary"}`

**EN**: Every response must include structured JSON summary via `generate_summary` tool. Guarantee it's called every time, not optionally. Which `tool_choice`?
- A) `tool_choice: "auto"`—model decides  B) `tool_choice: "any"`—must call some tool  C) `tool_choice: {"type": "tool", "name": "generate_summary"}`—force specific tool  D) Remove all other tools

**中**: 每次回應必須透過 generate_summary 產生 JSON 摘要。保證每次呼叫。哪個 tool_choice？
- A) auto  B) any  C) {"type": "tool", "name": "generate_summary"} 強制特定工具  D) 移除其他工具

**答案**: C

**為什麼對**: 強制特定工具選擇保證模型每次呼叫該工具。
**為什麼錯**: A 允許不呼叫工具；B 保證呼叫某工具但不保證哪個；D 間接達成但移除了其他正當工具。
{來源}: GITHUB-Q36

---

### D2.3a（變體 H）— scoped verify_fact
**🔑 觸發關鍵字**：`2-3 round trips` `85% simple fact-checks` `15% require deeper` `most effective approach` → 最小權限
**判定**：scoped verify_fact 工具給 85% 簡單情況，複雜走 coordinator

**EN**: Synthesis agent verification creates 2-3 round trips, +40% latency. 85% simple, 15% complex. Most effective approach?
- A) Give synthesis all web search tools  B) Batch all verifications to coordinator at end  C) Give synthesis scoped verify_fact for simple lookups; complex via coordinator  D) Web search proactively caches extra context

**中**: synthesis 驗證多 2-3 趟、延遲 +40%。85% 簡單、15% 複雜。最有效做法？

**答案**: C

**為什麼對**: 最小權限 + 比例修復——只給 85% 常見情況所需。`[違反最小權限]` for A
**為什麼錯**: A 違反分離職責；B 製造阻塞相依；D 投機快取不可靠。
{來源}: HAMZA-Q15

---

## Task 2.4 — MCP Server 整合

### D2.4a — .mcp.json + 環境變數擴充 / shared MCP with env var
**🔑 觸發關鍵字**：`shared GitHub MCP server` `every engineer who clones the repository` `avoid committing the actual token` → 共用 MCP server 怎麼配，token 不進版控
**判定**：project-scoped .mcp.json + 環境變數擴充（`${GITHUB_TOKEN}`），commit .mcp.json

**EN**: Shared GitHub MCP server for all engineers. Requires API token. Want every engineer to have it on clone, avoid committing token. Correct approach?
- A) Add to `~/.claude.json` with token hardcoded  B) Add to project-scoped `.mcp.json` with `${GITHUB_TOKEN}` env var expansion, commit `.mcp.json`  C) Add to root `CLAUDE.md` under `[mcp_servers]`  D) Setup script adding to each developer's `~/.claude.json`

**中**: 共用 GitHub MCP server 需 token。要每人 clone 就有、token 不進版控。正確做法？

**答案**: B

**為什麼對**: project-scoped .mcp.json + 環境變數擴充是共用 MCP server 的正確模式：commit 到 repo 讓所有成員自動取得，token 透過環境變數注入而非明文 commit。
**為什麼錯**: A 需手動且 hardcode token；C CLAUDE.md 無此機制（虛構功能）；D 需手動 setup。
{來源}: GITHUB-Q37

---

### D2.4a（變體）— .mcp.json vs ~/.claude.json 分層
**🔑 觸發關鍵字**：`shared Jira MCP server (authenticated by token each developer supplies)` `one engineer wants to trial an experimental profiling server privately` → 共用 vs 個人 MCP server 怎麼配
**判定**：共用的放 .mcp.json + env var；個人的放 ~/.claude.json

**EN**: Team needs shared Jira MCP server (each dev supplies token) + one engineer wants private experimental profiling server. How to configure?
- A) Both in .mcp.json, experimental commented out  B) Both in ~/.claude.json via wiki  C) Jira in project .mcp.json with `${JIRA_TOKEN}`; experimental in engineer's `~/.claude.json`  D) Jira in .mcp.json with shared token committed; experimental in feature branch

**中**: 團隊需共用 Jira MCP（每人給 token）+ 一工程師想私下試驗 profiling server。怎麼配？

**答案**: C

**為什麼對**: project scope（.mcp.json）給共用團隊工具，env var 擴充讓憑證不進版控；user scope（~/.claude.json）給個人/實驗 server。commit token 是安全失敗。
**為什麼錯**: A 註解掉不是正確分離；B wiki 分發團隊 config 繞過版控；D commit token 是安全失敗。
{來源}: TT-Q35

---

### D2.4b — MCP resources（暴露內容目錄）/ MCP resources for discovery
**🔑 觸發關鍵字**：`multiple exploratory tool calls to discover what data sources are available` `increases latency` → agent 要探索才知道有什麼資料，怎麼減少探索開銷
**判定**：用 MCP resources 暴露內容目錄，連線時就看得到

**EN**: Agent makes multiple exploratory tool calls to discover available data sources before answering. Increases latency. Which MCP feature addresses this?
- A) `list_tools` meta-tool returning all tool names/descriptions  B) Expose content catalogs as MCP resources, giving agent visibility at connection time  C) Reduce tools by merging similar ones  D) Caching layer for previous exploratory calls

**中**: agent 要多次探索才知道有什麼資料源才能回答。增加延遲。哪個 MCP 功能解決？
- A) list_tools meta-tool  B) 用 MCP resources 暴露內容目錄，連線時就看得到  C) 合併相似工具減少探索面  D) 快取層

**答案**: B

**為什麼對**: MCP resources 設計來暴露內容目錄，讓 agent 知道有什麼資料可用而不用探索呼叫。連線時就看得到。
**為什麼錯**: A 仍需工具呼叫來探索；C 為避結構問題減功能；D 治標不治本。
{來源}: GITHUB-Q38

---

### D2.4b（變體）— MCP resources
**🔑 觸發關鍵字**：`discover what documentation pages and database schemas exist` `burns many turns` → 同上
**判定**：MCP resources——暴露文件階層和 schema 目錄

**EN**: Agent burns many turns discovering what documentation pages and database schemas exist before answering. Which MCP capability addresses this?
- A) MCP prompts—templates embedding catalog into every request  B) `get_everything` tool returning full documentation corpus  C) Increase tool-call budget  D) MCP resources—expose documentation hierarchy and schema catalog so agent sees available content without exploratory calls

**中**: agent 要花很多輪才知道有什麼文件和 schema。哪個 MCP 功能解決？
- A) MCP prompts  B) get_everything 工具  C) 增加工具呼叫預算  D) MCP resources——暴露文件階層和 schema 目錄，不需探索呼叫

**答案**: D

**為什麼對**: Resources 是 MCP 暴露內容目錄的機制——issue 摘要、文件階層、資料庫 schema——讓 agent 不花輪次探索就看得到有什麼。
**為什麼錯**: A prompts 嵌入每次請求不對；B 傾倒全部爆 context；C 更大預算不解問題。
{來源}: TT-Q36

---

### D2.4c — 社群 MCP server vs 自建 / community vs custom MCP
**🔑 觸發關鍵字**：`writing a custom MCP server` for GitHub `what is the sound architectural guidance` → 標準整合該自建還是用社群
**判定**：標準整合用現有社群 MCP server，自建留給團隊獨特工作流程

**EN**: Team wants Claude Code connected to GitHub for issues/PRs. Engineer proposes custom MCP server. Sound guidance?
- A) Build custom—first-party always more maintainable  B) Use existing community MCP server for standard GitHub integration; reserve custom for team-specific workflows  C) Skip MCP, call GitHub REST API through Bash/curl  D) Wait for official first-party integration

**中**: 想把 Claude Code 接 GitHub。工程師提議自建 MCP server。合理建議？

**答案**: B

**為什麼對**: 標準整合如 GitHub/Jira，社群 MCP server 已編碼 API 面和邊界情況；自建應針對團隊獨特工作流程。raw curl through Bash 丟棄 MCP 的型別工具介面。
**為什麼錯**: A 非必要重做；C 丟棄 MCP 型別介面；D 無限期等待不合理。
{來源}: TT-Q37

---

### D2.4a（變體 H）— .mcp.json + 環境變數
**🔑 觸發關鍵字**：`share an MCP server configuration with your entire team via version control` `environment variable for the auth token` → 共用 MCP + token 不進版控
**判定**：.mcp.json + 環境變數擴充

**EN**: Want to share MCP server config with entire team via version control, using env var for auth token. Correct configuration?
- A) ~/.claude.json with token hardcoded  B) .mcp.json in project repo with `${GITHUB_TOKEN}` env var expansion  C) ~/.claude/CLAUDE.md with @import  D) .claude/settings.json with token as CI secret

**中**: 想透過版控分享 MCP server config，用環境變數放 token。正確配置？

**答案**: B

**為什麼對**: project-level .mcp.json 版控共享，環境變數擴充處理憑證不提交明文。~/.claude.json 是個人/實驗用。`[虛構功能]` for C/D
**為什麼錯**: A hardcode token 不版控；C/D 不存在的機制。
{來源}: HAMZA-Q17

---

## Task 2.5 — 內建工具選擇

### D2.5a — Grep（內容搜尋）/ Grep for content search
**🔑 觸發關鍵字**：`find every place the function is called` `import from a deprecated module` `across a large repository` → 跨程式庫找內容模式
**判定**：Grep 搜尋檔案內容

**EN**: Agent needs to find all TypeScript files importing from deprecated `legacy-auth` module, across thousands of files. Which built-in tool?
- A) Bash with `find` then `grep` on each file  B) Glob to find .ts files, then Read each to check import  C) Grep to search for import pattern across all TypeScript files  D) Read on project root directory for file listing

**中**: agent 要在數千檔中找所有從 deprecated legacy-auth 模組 import 的 TypeScript 檔。用哪個內建工具？

**答案**: C

**為什麼對**: Grep 是跨程式庫搜尋檔案內容的正確工具，高效搜尋 import 模式不需逐一列舉檔案。
**為什麼錯**: A 有專用工具時不該用 Bash；B Glob 列舉 + Read 每檔遠不如 Grep 高效；D Read 不支援目錄遍歷。
{來源}: GITHUB-Q39

---

### D2.5a（變體）— Grep（內容搜尋）
**🔑 觸發關鍵字**：`find every place the function calculateDiscount is called` `across a large repository` → 同上
**判定**：Grep

**EN**: Agent needs to find every place `calculateDiscount` is called across large repo. Which built-in tool?
- A) Read—load each file and scan within agent context  B) Grep—searches file contents for patterns like function names  C) Bash with find—enumerate files modified since function introduced  D) Glob—matches files whose names contain calculateDiscount

**中**: agent 要在大 repo 中找每個呼叫 calculateDiscount 的地方。用哪個工具？
- A) Read 每檔掃描  B) Grep 搜尋檔案內容的函數名模式  C) Bash find 找修改時間  D) Glob 匹配檔名含 calculateDiscount

**答案**: B

**為什麼對**: Grep 是內容搜尋工具——找呼叫者、錯誤訊息、import 語句。
**為什麼錯**: A 浪費 context；C 修改時間無關；D Glob 找路徑非內容。
{來源}: TT-Q31

---

### D2.5b — Glob（路徑模式匹配）/ Glob for file path matching
**🔑 觸發關鍵字**：`all Storybook story files` `naming pattern *.stories.tsx` `anywhere in the tree` → 依檔名模式跨目錄找檔案
**判定**：Glob 用 `**/*.stories.tsx` 匹配路徑

**EN**: Agent must operate on all Storybook story files following `*.stories.tsx` anywhere in tree. Which tool and pattern?
- A) Glob with `**/*.stories.tsx` to match file paths by name across directories  B) Bash with cat piped through filter for .tsx extension  C) Read on components directory to list files recursively  D) Grep for string "stories" across all file contents

**中**: agent 要操作所有 `*.stories.tsx` 故事檔。用哪個工具和模式？

**答案**: A

**為什麼對**: Glob 專為檔案路徑模式匹配而建——依名稱或副檔名找檔。
**為什麼錯**: B 用 Bash 不必要；C Read 非目錄遍歷工具；D Grep 搜內容非路徑。
{來源}: TT-Q32

---

### D2.5c — Edit 非唯一匹配 fallback / Edit non-unique fallback
**🔑 觸發關鍵字**：`Match not unique: found 3 occurrences` `nearly identical lines` `Edit` → Edit 找到多個匹配怎麼辦
**判定**：Read 完整檔案，找到足夠上下文使 old_string 唯一，重試 Edit

**EN**: Agent uses `Edit` on config value; returns "Match not unique: found 3 occurrences." Correct fallback?
- A) Bash with sed to replace all occurrences  B) Read full file, identify surrounding context, retry Edit with larger unique `old_string`  C) Use Write to overwrite entire file  D) Use Grep to find line numbers, Edit with line number parameter

**中**: agent 用 Edit 改 config，回「找到 3 個匹配」。正確 fallback？
- A) Bash sed 替換全部  B) Read 完整檔，找足夠上下文，用更大的唯一 old_string 重試 Edit  C) Write 覆寫整檔  D) Grep 找行號，Edit 帶行號參數

**答案**: B

**為什麼對**: Edit 因非唯一文字失敗時，正確第一步是 Read 檢查完整檔找到足夠上下文構造唯一 old_string。
**為什麼錯**: C Read+Write 是有效 fallback 但應在 Edit 加更多 context 仍找不到唯一錨點時才用；A 有內建工具時不該用 Bash 且會替換全部；D Edit 不支援行號參數（虛構功能）。
{來源}: GITHUB-Q40

---

### D2.5c（變體）— Edit fallback（Read + Write）
**🔑 觸發關鍵字**：`anchor text appears four times` `fails repeatedly` → 同上但選 Read+Write
**判定**：Read 完整檔再 Write 修改版回去

**EN**: Agent tries to Edit a config file but fails because anchor text appears 4 times. What is the reliable fallback?
- A) Read the full file, then Write the complete modified version back  B) Retry Edit with progressively longer anchor strings  C) Use Bash with sed to replace all 4 occurrences  D) Split the file into 4 smaller files

**中**: agent Edit config 失敗因錨文字出現 4 次。可靠 fallback？
- A) Read 完整檔，再 Write 完整修改版回去  B) 用漸進更長錨字串重試 Edit  C) Bash sed 替換全部 4 個  D) 拆成 4 個小檔

**答案**: A

**為什麼對**: Edit 找不到唯一匹配時，文件記載的 fallback 是 Read + Write：載入整檔再寫回修改版。
**為什麼錯**: B 錨加長重試脆弱；C sed 替換非你想要的全部；D 為滿足工具重構檔案是反過來的。
{來源}: TT-Q33

---

### D2.5c（變體 H）— Edit fallback Read + Write
**🔑 觸發關鍵字**：`Edit tool` `anchor text appears dozens of times` `not unique` `correct recovery approach` → Edit 非唯一匹配
**判定**：Read 完整檔 + Write 覆寫

**EN**: During refactor, Claude uses Edit on repeated helper pattern but fails—anchor appears dozens of times, not unique. Correct recovery?
- A) Grep to find instances, Edit once per match  B) Bash with sed global replace  C) Read full file, apply all modifications, Write complete updated file  D) Glob to identify files, edit one at a time

**中**: Claude 用 Edit 改重複模式但失敗——錨文字出現數十次不唯一。正確恢復？
- A) Grep 找實例逐一 Edit  B) Bash sed 全域替換  C) Read 完整檔，套用所有修改，Write 完整更新檔  D) Glob 找檔逐一改

**答案**: C

**為什麼對**: Edit 因非唯一錨失敗時，fallback 是 Read + Write：載入全檔、記憶體中修改、完整寫回。可靠且不管模式出現幾次。
**為什麼錯**: A 周圍也重複時仍失敗；B 繞過內建工具；D Glob 匹配路徑非內容修改。
{來源}: HAMZA-Q18

---
---

# Domain 3: Claude Code Configuration & Workflows（20%）

---

## Task 3.1 — CLAUDE.md 階層、範圍、模組化

### D3.1a — user-level CLAUDE.md 不共享 / user-level not shared
**🔑 觸發關鍵字**：`~/.claude/CLAUDE.md` `new team member joins and clones` `behaves differently` `does not follow team's standards` → 隊友 clone 後標準沒生效
**判定**：user-level（~/.claude/CLAUDE.md）只屬於個人、不版控；團隊標準要放 project-level

**EN**: Senior engineer adds coding standards to `~/.claude/CLAUDE.md`. New team member clones repo, reports Claude behaves differently. Most likely cause?
- A) New member's Claude Code version outdated  B) `~/.claude/CLAUDE.md` is user-scoped, not version-controlled—teammates don't receive it  C) CLAUDE.md must be in `.claude/` subdirectory to be recognized  D) Project-level file must `@import` from user-level

**中**: 資深工程師把標準寫在 ~/.claude/CLAUDE.md。新隊友 clone 後發現 Claude 行為不同。最可能原因？
- A) 版本過舊  B) ~/.claude/CLAUDE.md 是 user-scoped 不版控——隊友收不到  C) 必須放 .claude/ 子目錄  D) 需 @import

**答案**: B

**為什麼對**: user-level 設定只適用個人開發者，永不進版控。隊友 clone 不會看到。團隊標準要放 project-level CLAUDE.md 或 .claude/CLAUDE.md 並 commit。
**為什麼錯**: A/D 描述不存在的機制（虛構功能）；C 根級 CLAUDE.md 是有效的 project-level 位置。
{來源}: GITHUB-Q41

---

### D3.1a（變體）— user-level CLAUDE.md 不共享
**🔑 觸發關鍵字**：`coding standards apply perfectly in her own sessions` `new teammate reports Claude ignores them entirely` → 同上
**判定**：user-level 不共享，要放 project-level

**EN**: Senior engineer's coding standards work in her sessions but new teammate reports Claude ignores them. Most likely cause?
- A) File exceeds max size, silently truncated  B) CLAUDE.md requires explicit /reload each session  C) New teammate's version predates CLAUDE.md support  D) Standards live in her user-level `~/.claude/CLAUDE.md`, not shared through version control

**中**: 資深工程師的標準只在她 session 有效，新隊友說 Claude 完全不理。最可能原因？
- A) 檔太大被截斷  B) 需每次 /reload  C) 版本太舊  D) 標準在她的 ~/.claude/CLAUDE.md，不透過版控共享

**答案**: D

**為什麼對**: user-level 只適用該使用者。整團隊需要的指令要放 project-level（.claude/CLAUDE.md 或根 CLAUDE.md）commit 到 repo。/memory 是診斷工具。
**為什麼錯**: A 不正確；B 不需 /reload（虛構功能）；C 不正確。
{來源}: TT-Q12

---

### D3.1b — 拆分到 .claude/rules/ + glob 範圍 / split into .claude/rules/
**🔑 觸發關鍵字**：`root CLAUDE.md has grown to over 400 lines` `applies the wrong conventions to the wrong files` `difficult to maintain` → 單一大 CLAUDE.md 套錯規範
**判定**：拆成 .claude/rules/ 多檔，用 YAML frontmatter path scoping 只在相關檔載入

**EN**: Root CLAUDE.md grew to 400+ lines covering Python, TypeScript, infra, testing. Developers report wrong conventions applied to wrong files. Best reorganization?
- A) Split into multiple files in `.claude/rules/`, each covering focused topic, with path-scoped YAML frontmatter activating only for relevant files  B) Separate CLAUDE.md in each top-level package, delete root  C) Add inline section headers, use /memory to tell Claude which to prioritize  D) Break into topic files with `@import` unconditionally

**中**: 根 CLAUDE.md 長到 400+ 行涵蓋多種規範。開發者報告套錯規範。最佳重組？
- A) 拆到 .claude/rules/ 多檔，用 YAML frontmatter path scoping 只載入相關檔  B) 每個 package 放 CLAUDE.md，刪根檔  C) 加 section header 用 /memory 指定  D) 拆成 topic 檔用 @import 全載

**答案**: A

**為什麼對**: .claude/rules/ 設計用於 topic-specific rule files + YAML frontmatter path scoping，只在編輯相關檔時載入規則。減少無關 context 和 token。
**為什麼錯**: B 需在 package 間複製共享規則；C 靠手動介入不可維護；D @import 全載解決維護但不解套錯規範問題。
{來源}: GITHUB-Q42

---

### D3.1c — Monorepo @import 模組化 / monorepo @import
**🔑 觸發關鍵字**：`five packages` `root CLAUDE.md has grown to 600 lines` `rules intended for one package often bleed into sessions working on another` → monorepo 規範互沾
**判定**：每 package 自己 CLAUDE.md + 根 CLAUDE.md 用 @import 引入共享規範

**EN**: Monorepo with 5 packages (Python backend, TS frontend, Go service, Terraform, docs). Root CLAUDE.md 600 lines, rules bleed across packages. Most modular solution?
- A) CLAUDE.md in each package directory with that package's rules; `@import` in root CLAUDE.md for shared conventions  B) Keep 600-line root with section headers, tell developers which applies  C) Delete root, rely on package-level files, duplicate shared conventions  D) Move all to `.claude/rules/` with `projects:` key in frontmatter

**中**: Monorepo 5 個 package。根 CLAUDE.md 600 行，規範互沾。最模組化解法？
- A) 每 package 自己 CLAUDE.md；根 CLAUDE.md 用 @import 引共享規範  B) 保留大檔加 header  C) 刪根檔靠 package 級、複製共享  D) 全移到 .claude/rules/ 用 projects: key

**答案**: A

**為什麼對**: @import 語法專為此模組化模式：根檔放共享規範，各 package 自己 CLAUDE.md 放專屬規則，根檔 import 通用標準。保持各檔聚焦可維護，消除規範互沾。
**為什麼錯**: B 靠開發者紀律手動 scope 不可規模化；C 消除共享基準需複製；D 是有效方法但不解 package-level CLAUDE.md 隔離需求。
{來源}: GITHUB-Q54

---

### D3.1d — /memory 診斷工具 / /memory diagnostic
**🔑 觸發關鍵字**：`conventions in some sessions but not others` `suspect the wrong memory files are loading` `fastest diagnostic` → 規範時有時無，怎麼快速診斷
**判定**：用 /memory 命令看當前 session 載入了哪些記憶檔

**EN**: Claude applies conventions in some sessions but not others; you suspect wrong memory files loading. Fastest diagnostic?
- A) Enable verbose API logging, inspect raw system prompt  B) Run `/memory` to see exactly which memory files are loaded  C) Grep codebase for every CLAUDE.md and manually diff  D) Delete all CLAUDE.md files and re-add one at a time

**中**: Claude 在某些 session 套規範、某些不套。懷疑載入錯記憶檔。最快診斷？
- A) 開 verbose API log 檢查 system prompt  B) 跑 /memory 看載入了哪些記憶檔  C) grep 全部 CLAUDE.md 手動 diff  D) 刪全部 CLAUDE.md 逐一加回

**答案**: B

**為什麼對**: /memory 直接顯示當前 session 載入的記憶檔，是配置行為不一致的一線診斷工具。
**為什麼錯**: A/C 慢；D 破壞性且慢。
{來源}: TT-Q16

---

### D3.1a（變體 H）— user-level CLAUDE.md 不共享
**🔑 觸發關鍵字**：`Developer A's Claude faithfully follows team conventions` `Developer B gets inconsistent behaviour` `/memory output shows files loaded` → 同 repo 不同行為
**判定**：user-level（~/.claude/CLAUDE.md）不版控——Developer A 寫在那、git 沒追蹤

**EN**: Developer A's Claude follows conventions. Developer B on same repo gets inconsistent behavior. Both /memory show config files loaded. Root cause?
- A) Developer B hasn't installed required MCP servers  B) Developer A wrote conventions to ~/.claude/CLAUDE.md (user-level), git never tracked  C) Developer B's CLAUDE.md has YAML syntax error  D) Directory-level CLAUDE.md overriding project-root for B

**中**: Developer A 的 Claude 遵循規範，Developer B 同 repo 行為不一致。兩人 /memory 都顯示檔已載。根因？

**答案**: B

**為什麼對**: ~/.claude/CLAUDE.md 在 home 目錄——git 不追蹤。Developer A 寫在那，git 沒 commit，Developer B 的 clone 沒有。/memory 確認檔已載入與此一致——B 的 ~/.claude/CLAUDE.md 只是沒有相關內容。
**為什麼錯**: A/C/D 都不對。
{來源}: HAMZA-Q20

---

## Task 3.2 — Custom Slash Commands 和 Skills

### D3.2a — Slash command 放 .claude/commands/ / slash command location
**🔑 觸發關鍵字**：`available to every developer when they clone or pull the repository` `custom /review slash command` → 指令要在 clone 後所有人可用
**判定**：放 project repo 的 .claude/commands/，版控共享

**EN**: You want a custom `/review` command available to every developer when they clone/pull the repo. Where to create it?
- A) `.claude/commands/` directory in the project repository  B) `~/.claude/commands/` in each developer's home directory  C) `CLAUDE.md` at project root  D) `.claude/config.json` with a commands array

**中**: `/review` 要讓所有人 clone/pull 後都能用，檔案放哪？
- A) project repo 的 .claude/commands/  B) ~/.claude/commands/  C) CLAUDE.md  D) .claude/config.json commands array

**答案**: A

**為什麼對**: project-scoped custom slash commands 存在 .claude/commands/，版控且自動可用。
**為什麼錯**: B 是個人非共享；C 是指令/context 不是 command；D config.json + commands array 不存在（虛構功能）。
{來源}: GITHUB-Q4（同官方範例 Q4）

---

### D3.2a（變體）— Slash command 放 .claude/commands/
**🔑 觸發關鍵字**：`/deploy-check slash command` `every developer should get automatically when they clone or pull` → 同上
**判定**：放 .claude/commands/

**EN**: You create `/deploy-check` that every developer should get automatically on clone/pull. Where does the command file belong?
- A) Named section inside root CLAUDE.md  B) Each developer's ~/.claude/commands/, synced via onboarding  C) .claude/config.json under "commands" array  D) .claude/commands/ inside the project repository, version-controlled and shared

**中**: /deploy-check 要 clone/pull 後自動取得。檔案放哪？

**答案**: D

**為什麼對**: project-scoped commands 在 .claude/commands/ 且隨 repo 旅行。~/.claude/commands/ 是個人指令，CLAUDE.md 放指令非定義，config.json commands array 不存在。
**為什麼錯**: A 指令非定義；B 個人不共享；C 虛構機制。
{來源}: TT-Q11

---

### D3.2b — context: fork 隔離 skill 輸出 / context fork for skills
**🔑 觸發關鍵字**：`hundreds of lines of intermediate output` `pollutes their main conversation context` `frontmatter setting` → skill 產生大量探索輸出污染主對話
**判定**：設 `context: fork` 讓 skill 在隔離的 sub-agent context 執行

**EN**: `/scaffold` skill generates boilerplate, producing hundreds of lines of intermediate output. Teammates complain it pollutes main conversation. Which frontmatter resolves this?
- A) `allowed-tools: []` to prevent tool use  B) `context: fork` to run in isolated sub-agent context not affecting main session  C) Move skill from .claude/skills/ to .claude/commands/  D) `argument-hint: "service-name"` for clean input

**中**: /scaffold skill 產生大量中間輸出污染主對話。哪個 frontmatter 解決？
- A) allowed-tools: []  B) context: fork 在隔離 sub-agent context 執行  C) 移到 .claude/commands/  D) argument-hint

**答案**: B

**為什麼對**: context: fork 在隔離 sub-agent context 執行 skill。所有探索輸出、中間工具呼叫、推理都在 fork 中，不累積在主對話 context。只有最終輸出回傳。
**為什麼錯**: A 停用 skill 依賴的工具；C 不改變執行隔離；D 是提示輸入參數，與輸出隔離無關。
{來源}: GITHUB-Q43

---

### D3.2b（變體）— context: fork 隔離 skill 輸出
**🔑 觸發關鍵字**：`codebase-analysis skill produces thousands of lines of exploratory output` `crowd out the main conversation` `frontmatter option` → 同上
**判定**：context: fork

**EN**: Codebase-analysis skill produces thousands of lines of exploratory output crowding main conversation. Which frontmatter option?
- A) argument-hint  B) compact: true  C) allowed-tools: [Read]  D) context: fork—run in isolated sub-agent context so output doesn't pollute main session

**中**: codebase-analysis skill 產生大量探索輸出擠佔主對話。哪個 frontmatter？
- A) argument-hint  B) compact: true  C) allowed-tools: [Read]  D) context: fork 在隔離 sub-agent context 執行不污染主 session

**答案**: D

**為什麼對**: context: fork 專為隔離冗長或探索性 skill 輸出而存在，只回傳有用結果。allowed-tools 限制能力（安全控制），argument-hint 改善叫用 UX，compact: true 不是真實 frontmatter 選項。
**為什麼錯**: A 改善 UX 非隔離；B 不存在（虛構功能）；C 限制能力非隔離輸出。
{來源}: TT-Q14

---

### D3.2a（變體 H）— Slash command .claude/commands/
**🔑 觸發關鍵字**：`/review slash command` `available to every developer automatically when they clone or pull` → 指令版控共享
**判定**：.claude/commands/ in project repo

**EN**: Want /review command available to every developer automatically on clone/pull. Where to create it?
- A) ~/.claude/commands/ in each home  B) CLAUDE.md at project root  C) .claude/commands/ in the project repository  D) .claude/config.json with commands array

**中**: /review 要 clone/pull 後自動可用。放哪？

**答案**: C

**為什麼對**: ~/.claude/ 是個人不版控。.claude/commands/ 版控共享。CLAUDE.md 是指令非定義。config.json 不存在。`[虛構功能]`
**為什麼錯**: A 個人；B 指令非定義；D 不存在。
{來源}: HAMZA-Q19

---

### D3.2b（變體 H）— context: fork
**🔑 觸發關鍵字**：`/brainstorm skill` `extensive exploratory output` `floods their main conversation history` → skill 輸出污染主對話
**判定**：context: fork

**EN**: /brainstorm skill explores design alternatives, producing extensive output. Developers complain it floods main conversation. The fix is:
- A) Move skill to ~/.claude/skills/  B) Add allowed-tools: []  C) Add context: fork to SKILL.md frontmatter  D) Split into multiple smaller commands

**中**: /brainstorm skill 產生大量輸出淹沒主對話。修法是：
- A) 移到 ~/.claude/skills/  B) 加 allowed-tools: []  C) 加 context: fork  D) 拆成小指令

**答案**: C

**為什麼對**: context: fork = 隔離 sub-agent context。冗長輸出留在 fork，只有摘要回主對話。A 改存取不改輸出。B 限制工具非輸出。
**為什麼錯**: A 改誰有存取不改行為；B 限制工具呼叫非輸出量；D 拆碎不解根因。
{來源}: HAMZA-Q21

---

## Task 3.3 — Path-Specific Rules 條件載入

### D3.3a — glob rules 跨目錄散布檔案 / glob-scoped rules for scattered files
**🔑 觸發關鍵字**：`test files are spread throughout` `regardless of location` `most maintainable` `automatically applies` → 測試檔散布各處、要不分位置套用相同規範
**判定**：用 .claude/rules/ + YAML frontmatter glob patterns（`**/*.test.tsx`）

**EN**: Codebase has distinct areas with different conventions. Test files spread throughout alongside code. Want all tests to follow same conventions regardless of location. Most maintainable way?
- A) Rule files in `.claude/rules/` with YAML frontmatter specifying glob patterns to conditionally apply conventions based on file paths  B) Consolidate all in root CLAUDE.md under headers, rely on inference  C) Skills in `.claude/skills/` for each code type  D) Separate CLAUDE.md in each subdirectory

**中**: 測試檔散布各處、要不分位置套用相同規範，最易維護的做法？

**答案**: A

**為什麼對**: .claude/rules/ + glob patterns（`**/*.test.tsx`）讓規範依檔案路徑自動套用，不管目錄位置。
**為什麼錯**: B 靠推斷不可靠；C 需手動叫用；D directory-bound 處理不了散布檔案。
{來源}: GITHUB-Q6（同官方範例 Q6）

---

### D3.3a（變體）— glob rules 跨目錄散布檔案
**🔑 觸發關鍵字**：`Button.test.tsx beside Button.tsx` `regardless of directory` `most maintainable` → 同上
**判定**：.claude/rules/ + YAML frontmatter paths glob

**EN**: Test files sit next to components throughout codebase. All tests must follow one set of conventions regardless of directory. Most maintainable configuration?
- A) Skill in .claude/skills/ invoked manually  B) CLAUDE.md in every directory with test files  C) `.claude/rules/` file with YAML frontmatter `paths: ["**/*.test.tsx"]` so conventions load exactly when matching files are edited  D) Section in root CLAUDE.md relying on Claude to infer

**中**: 測試檔散布在程式碼旁，所有測試要不分目錄套相同規範。最易維護配置？

**答案**: C

**為什麼對**: glob-scoped rules 依檔案模式套規範不管位置——正好適合散布在樹中的測試檔。
**為什麼錯**: A 手動叫用違反自動要求；B 每目錄 CLAUDE.md 無法追蹤散布檔；D 靠推斷不可靠。
{來源}: TT-Q13

---

### D3.3b — .claude/rules/ 限定特定目錄 / terraform rules scoping
**🔑 觸發關鍵字**：`only in the infra/ directory` `only when editing .tf files` `without those rules appearing in unrelated sessions` → 規範只限特定目錄+副檔名
**判定**：.claude/rules/ + YAML frontmatter `paths: ["infra/**/*"]`

**EN**: Team uses Terraform only in `infra/` directory. Want Terraform conventions applied only when editing `.tf` files, without rules in unrelated sessions. Correct approach?
- A) CLAUDE.md inside `infra/` containing Terraform rules  B) Rules file in `.claude/rules/terraform.md` with YAML frontmatter `paths: ["infra/**/*"]` listing Terraform conventions  C) Add Terraform rules to root CLAUDE.md under marked section, instruct Claude to apply only to .tf  D) Skill in `.claude/skills/terraform.md` with allowed-tools restricted to infra/

**中**: Terraform 只在 infra/ 目錄用。想只在編輯 .tf 時套 Terraform 規範，不出現在無關 session。正確做法？
- A) infra/ 內放 CLAUDE.md  B) .claude/rules/terraform.md 用 YAML frontmatter paths: ["infra/**/*"]  C) 加到根 CLAUDE.md 靠推斷  D) skill 限制 infra/

**答案**: B

**為什麼對**: .claude/rules/ + YAML frontmatter path scoping 是條件載入規範的正確機制。`paths: ["infra/**/*"]` 確保只在編輯該目錄樹時載入。
**為什麼錯**: A infra/ 內有效但無法用 glob 進一步過濾檔案類型；C 靠推斷不一致；D 需手動叫用不自動。
{來源}: GITHUB-Q44

---

### D3.3a（變體 H）— glob rules 跨目錄散布檔案
**🔑 觸發關鍵字**：`Button.test.tsx next to Button.tsx` `across dozens of directories` `identical testing conventions regardless of location` → 測試檔散布
**判定**：.claude/rules/ + YAML frontmatter glob patterns

**EN**: Test files co-located alongside source across dozens of directories. Want identical conventions for all test files regardless of location. Most maintainable approach?
- A) Root CLAUDE.md under '## Testing' header  B) CLAUDE.md in each directory  C) .claude/rules/ with paths: ["**/*.test.*", "**/*.spec.*"] YAML frontmatter  D) /generate-tests skill

**中**: 測試檔散布數十目錄。要不分位置套相同規範。最易維護做法？

**答案**: C

**為什麼對**: path-scoped rules 在編輯匹配檔時自動載入——跨目錄、零手動。root CLAUDE.md 每次都載包括非測試工作。per-directory 需維護 N 檔不可規模化。skill 需手動叫不在 CI 觸發。
**為什麼錯**: A 靠推斷；B 不可規模化；D 需手動叫用。
{來源}: HAMZA-Q23

---

## Task 3.4 — Plan Mode vs Direct Execution

### D3.4a — Plan mode（大規模多可能）/ plan mode for large tasks
**🔑 觸發關鍵字**：`restructure a monolithic application into microservices` `dozens of files` `decisions about service boundaries` → 大規模、多種可能、架構決策
**判定**：用 plan mode 先探索再改

**EN**: Restructure monolithic app into microservices. Changes across dozens of files, requires decisions about service boundaries. Which approach?
- A) Enter plan mode to explore codebase, understand dependencies, design approach before making changes  B) Start with direct execution, let implementation reveal natural boundaries  C) Direct execution with comprehensive upfront instructions  D) Begin in direct execution, switch to plan mode if unexpected complexity

**中**: 單體拆微服務，跨數十檔、要決定服務邊界。該怎麼做？

**答案**: A

**為什麼對**: plan mode 為大規模變更、多種可能、架構決策設計。
**為什麼錯**: B 依賴後續發現可能 costly rework；C 假設已知結構未探索；D 複雜度題幹已說了不是「可能浮現」。
{來源}: GITHUB-Q5（同官方範例 Q5）

---

### D3.4a（變體）— Plan mode（ORM 遷移）
**🔑 觸發關鍵字**：`migrate the codebase from one ORM to another` `roughly 50 files` `at least two viable migration strategies` → 大規模、多種可能
**判定**：plan mode 先探索比較策略再改

**EN**: Must migrate codebase from one ORM to another, ~50 files, at least 2 viable strategies. How to begin?
- A) Enter plan mode to explore codebase, compare strategies, design approach before making changes  B) Start direct execution on smallest file, switch to plan mode if problems appear  C) Split across 3 parallel sessions  D) Write exhaustive upfront instructions, then direct execution

**中**: 要從一個 ORM 遷到另一個，約 50 檔，至少兩種可行策略。怎麼開始？

**答案**: A

**為什麼對**: 大規模變更、多種可能、架構影響正是 plan mode 的用途——安全探索和設計再投入。
**為什麼錯**: B 複雜度已說了不該等問題；C 平行 session 不適當；D 假設你已知一切。
{來源}: TT-Q15

---

### D3.4b — Direct execution（小範圍明確任務）/ direct execution for simple tasks
**🔑 觸發關鍵字**：`add a single null-check to one function` `function signature, expected behavior, and fix are all clear` → 小範圍、明確修復
**判定**：直接執行，不需 plan mode

**EN**: Developer asks Claude Code to add a single null-check to one function. Signature, expected behavior, fix all clear. Plan mode or direct execution?
- A) Plan mode—any change could have side effects  B) Direct execution—task is well-scoped with clear fix, no architectural decisions  C) Plan mode—exploring prevents assumptions  D) Direct execution first, then plan mode scan after

**中**: 開發者要 Claude 加一個 null-check。簽名、行為、修復都明確。plan mode 還是直接執行？

**答案**: B

**為什麼對**: direct execution 適用簡單、明確、單一位置、範圍清晰的變更。
**為什麼錯**: A/C 過度謹慎的啟發式不反映 plan mode 用途；D 反轉正確工作流程（plan mode 在執行前用來探索和決定，非事後檢查）。
{來源}: GITHUB-Q45

---

### D3.4c — Explore subagent 隔離探索輸出 / Explore subagent preserves context
**🔑 觸發關鍵字**：`main conversation context is filling up rapidly` `fears context exhaustion` `verbose exploration` `preserve main session context` → 探索輸出塞滿主 context
**判定**：用 Explore subagent 隔離冗長探索，回傳結構化摘要

**EN**: In plan mode exploring codebase for library migration. Claude generates dozens of tool results. Main context filling rapidly. Most appropriate technique to preserve context?
- A) Switch to direct execution partway  B) Use Explore subagent to isolate verbose discovery, returning structured summary rather than accumulating raw results  C) Run /compact after each tool call  D) Restrict Claude to reading only entry point files

**中**: plan mode 探索程式庫，Claude 產生大量工具結果。主 context 快滿。最適技術保留 context？
- A) 半途切直接執行  B) 用 Explore subagent 隔離探索，回傳結構化摘要  C) 每次工具呼叫後 /compact  D) 限制只讀入口檔

**答案**: B

**為什麼對**: Explore subagent 專為隔離冗長探索工作而設計，回傳結構化摘要，防止原始工具結果消耗主 session context。
**為什麼錯**: A 提早放棄架構探索；C 每次工具後 /compact 操作繁瑣且丟細節；D 人為限制探索產生不完整分析。
{來源}: GITHUB-Q46

---

### D3.4a（變體 H）— Plan mode（大規模）
**🔑 觸發關鍵字**：`restructuring a monolithic application into microservices` `45+ files` `decisions about service boundaries` `which mode` → 大規模 + 架構決策
**判定**：plan mode

**EN**: Restructuring monolith into microservices—45+ files, decisions about service boundaries, module dependencies, infrastructure. Which mode?
- A) Direct execution with comprehensive upfront instructions  B) Plan mode—explore codebase and design approach before changes  C) Direct execution incrementally  D) Direct execution, switch to plan mode only if unexpected complexity

**中**: 單體拆微服務——45+ 檔、服務邊界決策。用哪個模式？

**答案**: B

**為什麼對**: plan mode 為大規模變更、多種可能、架構決策設計。複雜度已知不需等浮現。
**為什麼錯**: A 假設已知結構；C 依賴後續發現風險 costly rework；D 複雜度題幹已說了。`[過度工程]` for A
{來源}: HAMZA-Q24

---

## Task 3.5 — 迭代精煉技術

### D3.5a — 具體 input/output 範例（格式不一致）/ concrete examples for formatting
**🔑 觸發關鍵字**：`partially correct but inconsistent` `YYYY-MM-DD` `MM/DD/YYYY` `prose instructions tried twice without improvement` → 文字指令試了沒用
**判定**：給 2-3 個具體 input/output 範例

**EN**: Claude reformats date strings—output partially correct but inconsistent (some YYYY-MM-DD, some MM/DD/YYYY). Prose "always use ISO 8601" tried twice. Most likely to resolve?
- A) Rewrite instruction more emphatic with capitalization  B) Provide 2-3 concrete input/output examples showing exact transformation, including edge cases  C) Switch to plan mode  D) Ask Claude to generate formatting function first

**中**: Claude 重整日期——部分正確但不一致。文字指令 "always use ISO 8601" 試了兩次沒改善。最能解決的做法？

**答案**: B

**為什麼對**: 具體 input/output 範例是文字指令被不一致解讀時最有效的溝通方式。`"3/15/2024" -> "2024-03-15"` 無歧義。
**為什麼錯**: A 強調不解歧義；C plan mode 是架構決策用非格式精煉；D 加複雜度仍未澄清正確轉換。
{來源}: GITHUB-Q47

---

### D3.5b — Interview pattern（浮現設計考量）/ interview pattern
**🔑 觸發關鍵字**：`before any implementation begins` `surfaces potential security considerations, edge cases, and design tradeoffs` `team may not have anticipated` → 實作前要浮現團隊未預期的考量
**判定**：用 interview pattern——叫 Claude 反問團隊需求、限制、假設

**EN**: Team using Claude Code for new auth module. Before implementation, team lead wants Claude to surface security considerations, edge cases, design tradeoffs team may not have anticipated. Which technique?
- A) Write detailed spec, pass for direct implementation  B) Use interview pattern: ask Claude to question team about requirements, constraints, assumptions before proposing design  C) Start minimal implementation, iterate by describing issues found in review  D) Provide complete test suite first, ask Claude to pass all tests

**中**: 新 auth module 實作前，想讓 Claude 浮現安全考量、邊界情況、設計取捨。用什麼技術？

**答案**: B

**為什麼對**: interview pattern 設計用來浮現設計考量、揭開開發者未預期的假設。特別適合安全等高風險領域。
**為什麼錯**: A 繞過實作前浮現缺口的機會；C 延後發現到實作後；D TDD 對已定義行為有效但無法浮現團隊尚未想到的考量。
{來源}: GITHUB-Q48

---

### D3.5b（變體）— Interview pattern（不熟悉程式碼）
**🔑 觸發關鍵字**：`unfamiliar to the current developer` `written two years ago by engineers who are no longer on the team` `surfaces all relevant design considerations` → 不熟悉舊服務、要浮現設計考量
**判定**：interview pattern——叫 Claude 反問服務架構、lifecycle hooks、需求

**EN**: Adding caching layer to microservice written 2 years ago by departed engineers. Internal patterns unfamiliar. Before writing code, wants Claude to surface design considerations. Which technique?
- A) Ask Claude to implement generic Redis cache with standard patterns  B) Use interview pattern: ask Claude to question about architecture, lifecycle hooks, caching requirements before proposing design  C) Provide entry point files, ask for design document  D) Start minimal proof-of-concept, iterate by describing failures

**中**: 加快取層到 2 年前離職工程師寫的微服務，內部模式不熟。寫碼前要浮現設計考量。用什麼技術？

**答案**: B

**為什麼對**: interview pattern 專為開發者可能未預期所有相關設計考量的情況而設計。叫 Claude 先問再實作，浮現 lifecycle、快取失效、DI 等假設。
**為什麼錯**: A 用通用模式可能不相容；C 產設計文件但不互動浮現未想到的考量；D 延後到執行時失敗才發現。
{來源}: GITHUB-Q52

---

### D3.5c — 序列迭代（獨立問題）/ sequential iteration for independent issues
**🔑 觸發關鍵字**：`three separate issues` `each in a completely different part` `none of them interact` → 多個獨立不互動的問題
**判定**：逐一序列修復，每個修完驗證再下一個

**EN**: Claude generated function with 3 separate issues: off-by-one in loop, missing null check, incorrect sort order. Each in different part, none interact. Recommended approach?
- A) Report all 3 in single message for full context  B) Fix sequentially: each in separate message, verify before next  C) Regenerate entire function  D) Fix off-by-one and null check together, sort order separately

**中**: Claude 生成的函數有 3 個獨立問題：off-by-one、缺 null check、排序錯。各在不同處、不互動。建議做法？
- A) 一次報全部  B) 序列逐一修，每個修完驗證再下一個  C) 整個重生成  D) off-by-one 和 null check 一起，排序分開

**答案**: B

**為什麼對**: 問題獨立時，序列迭代合適：分開修復並驗證降低互相干擾。一次報全部適用於互動的問題。
**為什麼錯**: A 適用互動問題非獨立問題；C 不必要丟棄可用程式碼；D 任意分組非基於實際互動。
{來源}: GITHUB-Q49

---

### D3.5d — 混合策略（互動+獨立問題）/ batching interacting issues
**🔑 觸發關鍵字**：`two logic bugs that interact` `five inconsistent variable names` `independent style issues` → 有些問題互動、有些獨立
**判定**：互動的一起報、獨立的序列逐一修

**EN**: Three issues: two interacting logic bugs (both affect same intermediate result) + five inconsistent variable names (independent style). How to address?
- A) Report all 8 in single message  B) Send two interacting bugs in one message, then address naming violations sequentially after verifying bug fixes  C) Fix all naming first (simpler), then logic bugs  D) Fix all 8 in 8 separate messages

**中**: 三類問題：兩個互動的邏輯 bug + 五個獨立命名違規。怎麼處理？
- A) 全部 8 個一次報  B) 互動的兩 bug 一起報，命名違規序列逐一修  C) 先修命名（較簡單）再修邏輯  D) 8 個分 8 次逐一修

**答案**: B

**為什麼對**: batching 基於是否互動。互動的需一起報給 Claude 完整 context；獨立的不影響正確性，序列迭代合適。
**為什麼錯**: A 全混增加噪音；C 按複雜度排序非按互動；D 對互動 bug 序列迭代有修不完整風險。
{來源}: GITHUB-Q51

---

### D3.5b（變體 H）— Interview pattern（不熟悉領域）
**🔑 觸發關鍵字**：`unfamiliar with cache invalidation strategies, stampede prevention` `implement the solution immediately` `what iterative technique` → 不熟悉領域實作前要浮現考量
**判定**：interview pattern——叫 Claude 反問

**EN**: Developer implementing Redis caching for first time—unfamiliar with cache invalidation, stampede prevention, failure modes. Asks Claude to implement immediately. Best technique to ensure concerns addressed before code?
- A) Direct execution—start implementing  B) Plan mode—explore Redis implementation  C) Interview pattern—Claude asks targeted questions to surface cache design considerations before code  D) Test-driven—write cache tests first

**中**: 開發者首次實作 Redis 快取，不熟悉失效策略/雪崩預防/失敗模式。要 Claude 直接實作。什麼技術確保寫碼前考量被浮現？

**答案**: C

**為什麼對**: interview pattern 為不熟悉領域：開發者不知道自己不知道什麼。Claude 反問浮現失效策略、TTL、失敗模式等非顯而易見的考量。plan mode 探索實作選項但不浮現開發者未陳述的需求。TDD 需開發者已知邊界情況。
**為什麼錯**: A 直接做會遺漏；B plan mode 不浮現未知的未知；D TDD 需已知邊界。
{來源}: HAMZA-Q30

---

## Task 3.6 — Claude Code 整合 CI/CD

### D3.6a — 非互動模式 -p 旗標 / non-interactive -p flag
**🔑 觸發關鍵字**：`job hangs indefinitely` `waiting for interactive input` `automated pipeline` → CI 中 Claude Code hang 等互動
**判定**：加 `-p`（或 `--print`）旗標

**EN**: Pipeline runs `claude "Analyze this PR for security issues"` but job hangs indefinitely. Logs show Claude Code waiting for interactive input. Correct approach?
- A) Add `-p` flag: `claude -p "Analyze..."`  B) Set env var `CLAUDE_HEADLESS=true`  C) Redirect stdin from `/dev/null`  D) Add `--batch` flag

**中**: CI 腳本跑 claude 卻無限 hang，在等互動輸入。正確做法？

**答案**: A

**為什麼對**: `-p`（`--print`）是文件指定的非互動模式，處理 prompt 後輸出 stdout 並退出。
**為什麼錯**: B/D 是虛構功能（`CLAUDE_HEADLESS`、`--batch` 不存在）；C 是 Unix workaround 沒正確處理 Claude Code 語法。
{來源}: GITHUB-Q10（同官方範例 Q10）

---

### D3.6a（變體）— 非互動模式 -p 旗標
**🔑 觸發關鍵字**：`hangs forever` `awaiting interactive input` `what fixes it` → 同上
**判定**：-p / --print 非互動模式

**EN**: CI job invokes `claude "Review this diff"` and hangs forever; logs show Claude Code awaiting interactive input. What fixes it?
- A) Use --batch flag  B) Export CLAUDE_HEADLESS=true  C) Use `-p` (or --print): `claude -p "Review this diff"`—non-interactive mode  D) Pipe /dev/null to stdin

**中**: CI 叫 claude "Review this diff" 卻 hang，在等互動。怎麼修？

**答案**: C

**為什麼對**: -p / --print 是文件記載的非互動模式：處理 prompt、印 stdout、退出。CLAUDE_HEADLESS 和 --batch 不存在——典型虛構功能 distractor——stdin 重導是不正確的 workaround。
**為什麼錯**: A/B 虛構功能；D 不正確 workaround。
{來源}: TT-Q41

---

### D3.6b — CLAUDE.md 文件化測試標準 / CLAUDE.md testing standards
**🔑 觸發關鍵字**：`consistently suggesting test scenarios that already exist` `duplicating existing coverage` `wasting review time` → CI 生成的測試重複已有
**判定**：在 CLAUDE.md 文件化測試標準/fixture，並在 context 中包含既有測試檔

**EN**: CI pipeline uses Claude Code to generate test cases for each PR. Claude consistently suggests scenarios that already exist. Which CLAUDE.md approach most directly addresses this?
- A) Add `-p` flag to CI invocation  B) Use `--output-format json` with `--json-schema` for dedup  C) Document testing standards, available fixtures in CLAUDE.md, instruct Claude to review existing test files before suggesting  D) Add post-processing script comparing suggestions against existing tests

**中**: CI 用 Claude 生成測試但常建議已有的場景。哪個 CLAUDE.md 做法最直接解決？
- A) 加 -p 旗標  B) --output-format json 去重  C) CLAUDE.md 文件化測試標準/fixture，指示 Claude 先看既有測試檔  D) 後處理腳本比較去重

**答案**: C

**為什麼對**: 在 context 中提供既有測試檔並在 CLAUDE.md 文件化標準，直接指示 Claude 在生成時避免重複。解根因：Claude 不知道已有什麼測試。
**為什麼錯**: A 防止 hang 但不影響測試內容；B 改善可解析但不防重複建議；D 是 workaround 不修根因。
{來源}: GITHUB-Q50

---

### D3.6b（變體）— CLAUDE.md 測試標準
**🔑 觸發關鍵字**：`technically valid but low-value` `duplicate existing coverage` `test trivial getters` `highest-leverage fix` → 同上
**判定**：CLAUDE.md 文件化標準 + 既有測試在 context

**EN**: Nightly generated tests are valid but low-value: duplicate existing coverage, test trivial getters. Highest-leverage fix?
- A) Restrict generation to files with zero existing coverage  B) Raise temperature for diverse tests  C) Generate 5× as many, keep subset humans like  D) Document testing standards, criteria for valuable tests, available fixtures in CLAUDE.md; include existing test files in context so duplicates are avoided

**中**: 每夜生成的測試有效但低價值：重複既有覆蓋、測 trivial getter。最高槓桿修法？
- A) 限制只生成零覆蓋檔  B) 升 temperature  C) 生成 5 倍保留人類喜歡的  D) CLAUDE.md 文件化標準/fixture + 既有測試在 context 避免重複

**答案**: D

**為什麼對**: CI 叫用的 Claude Code 從 CLAUDE.md 繼承 project context——文件化有價值測試標準 + 提供既有測試防空重複，同時打擊兩種失敗模式。
**為什麼錯**: A 只限零覆蓋漏掉弱覆蓋關鍵路徑；B temperature 加隨機性；C 過度生成浪費人工審查。
{來源}: TT-Q43

---

### D3.6c — --output-format json + --json-schema / structured CI output
**🔑 觸發關鍵字**：`post inline comments on specific lines in GitHub` `fragile regex parser` `format drifts between runs` → 要可靠機器可解析的結構化輸出
**判定**：用 `--output-format json` 搭配 `--json-schema`

**EN**: CI pipeline reviews PRs and needs to post inline comments on specific GitHub lines. Currently receives unstructured text requiring fragile regex parser that breaks as format drifts. Most robust solution?
- A) Stricter formatting instructions in system prompt with validation  B) Use `--output-format json` combined with `--json-schema` defining schema with `file`, `line`, `comment` fields  C) Second Claude call to normalize first response  D) Switch to single summary comment

**中**: CI 審 PR 要在 GitHub 逐行貼評論。目前收非結構化文字需脆弱 regex 解析器，常因格式漂移壞掉。最穩健解法？
- A) system prompt 加更嚴格格式指令  B) --output-format json + --json-schema 定義 file/line/comment 欄位  C) 第二次 Claude 呼叫正規化  D) 改單一摘要評論

**答案**: B

**為什麼對**: --output-format json + --json-schema 產生結構化輸出，by construction 符合 schema，完全消除格式漂移。pipeline 可直接 parse JSON 不需 regex 層。
**為什麼錯**: A prompt 指令更嚴格但仍靠 Claude 維持格式一致性（根因）；C 加延遲和成本；D 改變功能以繞過問題。
{來源}: GITHUB-Q53

---

### D3.6c（變體）— --output-format json + --json-schema
**🔑 觸發關鍵字**：`reliably machine-parseable output with a fixed structure` `inline PR comments` `which CLI capabilities apply` → 同上
**判定**：--output-format json + --json-schema

**EN**: You want review findings posted as inline PR comments requiring reliably machine-parseable output with fixed structure. Which CLI capabilities apply?
- A) Pipe text through regex extraction script  B) System prompt instructing "always respond in valid JSON"  C) `--output-format json` together with `--json-schema` to enforce structured, schema-conformant findings  D) The `--xml` flag

**中**: 要評論貼為 inline PR comment，需可靠機器可解析輸出。哪個 CLI 能力適用？
- A) 管道文字過 regex  B) system prompt 說 "always respond in valid JSON"  C) --output-format json + --json-schema 強制結構化  D) --xml 旗標

**答案**: C

**為什麼對**: --output-format json 加 --json-schema 是 CI 結構化輸出的支援機制。prompt 級 JSON 請求是機率的，regex 從散文提取脆弱，沒有 --xml 旗標。
**為什麼錯**: A regex 脆弱；B prompt 機率服從；D --xml 不存在（虛構功能）。
{來源}: TT-Q42

---

### D3.6a（變體 H）— 非互動模式 -p 旗標
**🔑 觸發關鍵字**：`job hangs indefinitely waiting for interactive input` `correct fix` → CI hang
**判定**：-p / --print

**EN**: CI runs `claude "Analyse this PR for security issues"` and hangs indefinitely waiting for interactive input. Correct fix?
- A) Set CLAUDE_HEADLESS=true  B) Add -p flag: claude -p "Analyse..."  C) Redirect stdin from /dev/null  D) Add --batch flag

**中**: CI 跑 claude 卻無限 hang 等互動。正確修法？

**答案**: B

**為什麼對**: -p (--print) 是非互動旗標。CLAUDE_HEADLESS/--batch 不存在。`[虛構功能]`
**為什麼錯**: A/D 虛構；C Unix workaround。
{來源}: HAMZA-Q22

---

### D3.6c（變體 H）— --output-format json + --json-schema
**🔑 觸發關鍵字**：`--print mode using CLAUDE.md` `narrative paragraphs` `automatically post each finding as a separate inline PR comment` → 結構化 CI 輸出
**判定**：--output-format json + --json-schema

**EN**: CI runs Claude Code with --print + CLAUDE.md. Reviews insightful but integrating difficult—narrative paragraphs need manual copy. Want auto-post as inline PR comments. Most effective approach?
- A) Regex parser  B) CLAUDE.md instruction "Always format findings as JSON"  C) --output-format json with --json-schema  D) Second Claude pass to convert

**中**: CI 用 --print + CLAUDE.md。想自動貼 inline PR 評論需結構化資料。最有效做法？

**答案**: C

**為什麼對**: --output-format json + --json-schema 強制機器可解析結構化輸出。
**為什麼錯**: A 脆弱；B 機率性；D 加成本。
{來源}: HAMZA-Q26

---

### D3.6c2（變體 H）— 重跑帶前次結果
**🔑 觸發關鍵字**：`second commit to a PR` `re-flags issues already addressed` `duplicate comments` → 重跑重複評論
**判定**：前次 findings 放入 context 只報新的

**EN**: After second commit to a PR, CI review re-flags issues already addressed, generating duplicate comments. How to fix?
- A) Run review on only incremental diff  B) Include prior review findings in context, instruct Claude to report only new or still-unaddressed  C) Separate independent instance per commit  D) Increase max_tokens

**中**: PR 第二 commit 後審查重複標記已解決的問題。怎麼修？

**答案**: B

**為什麼對**: 注入前次 findings 並指示只報新的直接防止重複評論。
**為什麼錯**: A 漏跨檔問題；C 不知已報什麼；D 不相關。
{來源}: HAMZA-Q25

---
---

# Domain 4: Prompt Engineering & Structured Output（20%）

---

## Task 4.1 — 明確標準提升精確度

### D4.1a — 明確分類標準（停用噪音類別）/ explicit categorical criteria
**🔑 觸發關鍵字**：`flags 60% of pull requests` `nearly all flags are false positives` `only report high-confidence findings` `no measurable effect` → 模糊「高信心」指令無效
**判定**：暫時停用噪音類別 + 定義明確標準（報什麼/跳過什麼）含具體範例

**EN**: CI code review flags 60% of PRs for "potential security vulnerabilities." Nearly all are false positives on acceptable patterns. "Only report high-confidence findings" had no effect. Most effective next step?
- A) Replace with rule-based static analysis with zero false positives  B) Temporarily disable security category and add explicit criteria defining reportable vulnerability vs acceptable practice, with concrete examples  C) Increase to larger model tier  D) Add confidence threshold, discard below 80%

**中**: CI 審查標記 60% PR 有安全漏洞。幾乎全是 false positive。「只報高信心」沒效果。最有效下一步？

**答案**: B

**為什麼對**: 「只報高信心」之類的一般指令無法減少 false positive，因為沒定義什麼算 positive。暫時停用噪音類別恢復信任，明確標準+範例給 Claude 區分能力。
**為什麼錯**: A 放棄 AI 審查；C 更大模型不改 false positive 率（根因是標準不明確）；D 靠自評 confidence（不可靠訊號陷阱）。
{來源}: GITHUB-Q55

---

### D4.1a（變體）— 明確分類標準
**🔑 觸發關鍵字**：`flags dozens of subjective style preferences` `only report important, high-confidence issues` → 模糊指令無效
**判定**：用具體分類標準取代 confidence 語言——定義報什麼（bugs/security）、跳過什麼（style preferences）

**EN**: Developers muting automated reviewer: flags dozens of subjective style preferences alongside occasional real bugs. Prompt already says "only report important, high-confidence issues." What actually improves precision?
- A) Route every finding through second model voting  B) Replace confidence language with specific categorical criteria—define which to report (bugs, security) and skip (style preferences, local idioms)  C) Attach confidence score, filter below threshold  D) Strengthen to "only report issues you are 95% certain about"

**中**: 開發者關閉自動審查器：標數十個主觀風格偏好。prompt 已說「只報重要高信心問題」。什麼才能真正提升精確度？
- A) 每個發現過第二模型投票  B) 用具體分類標準取代 confidence 語言——定義報什麼/跳過什麼  C) 加 confidence 分數過濾  D) 加強到「95% 確定」

**答案**: B

**為什麼對**: 模糊保守指令和自評 confidence 都失敗因模型 confidence 校準差。具體分類標準——報什麼、跳過什麼——是測試的修法。
**為什麼錯**: A 過度工程；C/D 不可靠訊號（模型自評 confidence 校準差）。
{來源}: TT-Q44

---

### D4.1b — magic number 明確標準 / magic number criteria
**🔑 觸發關鍵字**：`raises "magic number" warnings on every numeric literal` `HTTP status codes and standard buffer sizes` → 所有數字都報，太寬泛
**判定**：定義明確標準：business logic 無註解/命名常量的數字才報，排除 HTTP 狀態碼等

**EN**: Reviewer raises "magic number" warnings on every numeric literal including HTTP status codes and buffer sizes. Developers want flagged only in business logic without explanation. How to update prompt?
- A) Add "use good judgments about whether numbers are truly magic"  B) Define explicit criteria: flag in business logic calculations with no comment/named constant; exclude HTTP status codes, buffer sizes, documented values  C) Add severity field, omit "low"  D) Provide list of allowed values to never flag

**中**: 審查器對所有數字報 magic number 警告，包括 HTTP 狀態碼。開發者只想在 business logic 無說明時報。怎麼改 prompt？

**答案**: B

**為什麼對**: 明確特定標準定義報什麼和排除什麼，遠比一般指引或排除清單有效。
**為什麼錯**: A 是造成問題的模糊指令；C 嚴重性層不解定義問題；D 需維護不完整且脆弱的清單。
{來源}: GITHUB-Q56

---

### D4.1c — 文件品質一致標準 / documentation criteria consistency
**🔑 觸發關鍵字**：`inconsistent feedback on documentation quality` `sometimes flagging...sometimes not` `inconsistent, predictable documentation feedback` → 文件審查不一致
**判定**：定義明確標準：public API 函數必須有 docstring（摘要+參數+回傳值），private 函數排除

**EN**: Reviewer generates inconsistent documentation feedback: sometimes flagging private helpers, sometimes not; sometimes requiring full descriptions, sometimes accepting one-line. Want consistent feedback on public API only. Which change most directly addresses inconsistency?
- A) "apply documentation standards consistently and carefully"  B) Define explicit criteria: public API must have docstring with summary, params, return; private excluded  C) Run 3 parallel instances, accept majority  D) Restrict to one concern at a time

**中**: 文件審查不一致：有時報 private helper、有時不報；有時要完整描述、有時接受一行。想要 public API 一致審查。哪個改法最直接解決不一致？

**答案**: B

**為什麼對**: 明確標準指定哪些函數需要什麼細節，消除造成不一致的歧義。沒有「documented」的清楚定義，Claude 每次推斷閾值導致變動結果。
**為什麼錯**: A 是造成問題的一般指令；C 加開銷且壓制可能只出現一次的合法回饋；D 分離面向但不修文件標準定義。
{來源}: GITHUB-Q57

---

### D4.1d — 嚴重性標準 + 具體範例 / severity criteria with examples
**🔑 觸發關鍵字**：`severity labels are inconsistent` `near-identical issues are tagged "critical" one day and "minor" the next` `consistent classification` → 嚴重性標記不一致
**判定**：定義明確嚴重性標準 + 每個級別的具體程式碼範例

**EN**: Severity labels inconsistent: near-identical issues tagged "critical" one day, "minor" the next. What produces consistent classification?
- A) "think carefully about severity before labeling"  B) Explicit severity criteria with concrete code examples illustrating each level  C) Remove severity levels, report flat list  D) Sort findings by severity after generation so mislabels less visible

**中**: 嚴重性標記不一致：近似問題一天標 critical 一天標 minor。什麼產生一致分類？
- A) 「仔細想想嚴重性再標」  B) 明確嚴重性標準 + 每級具體程式碼範例  C) 移除嚴重性，報平面清單  D) 生成後按嚴重性排序讓誤標不明顯

**答案**: B

**為什麼對**: 一致分類需要用具體範例定義每個級別——模型有參考點而非每次重新推導判斷。
**為什麼錯**: A 沒標準仍重現不一致；C/D 放棄或隱藏需求。
{來源}: TT-Q45

---

### D4.1a（變體 H）— 明確分類標準取代 confidence 語言
**🔑 觸發關鍵字**：`"Only report high-confidence findings"` `false-positive rate stays unchanged` `why does this fail` → 模糊 confidence 指令無效
**判定**：用具體分類標準取代——定義報什麼（bugs/security）、跳過什麼（style preferences）

**EN**: Code review produces too many false positives on style. You add "Only report high-confidence findings." Rate stays unchanged. Why does this fail, and what's the correct fix?
- A) Model has no calibrated confidence—fix: reduce temperature to 0  B) Fails because confidence instructions are vague—fix: define explicit categorical criteria  C) Wrong position—fix: move to beginning of system prompt  D) Fix: separate style and security into separate passes

**中**: 審查 style false positive 太多。加「只報高信心」但率不變。為什麼失敗？正確修法？

**答案**: B

**為什麼對**: 「高信心」無操作定義。模型套用原本判斷——標記看起來可疑而非真正錯的。修法：用分類決策規則取代模糊形容詞。`[不可靠訊號]`
**為什麼錯**: A temperature 控制隨機性非輸出完整性；C 位置不影響；D 分離 pass 不修損壞的指令。
{來源}: HAMZA-Q31

---

### D4.1e — 暫時停用噪音類別恢復信任 / disable noisy category
**🔑 觸發關鍵字**：`'potential performance issues' has a very high false-positive rate` `dismiss all review output including accurate security findings` `counterintuitive but correct` → 噪音類別污染所有類別信任
**判定**：暫時完全停用噪音類別，恢復信任後再改善重啟

**EN**: One category—"potential performance issues"—has very high false-positive rate, causing developers to dismiss ALL review output including accurate security findings. Counterintuitive but correct short-term fix is:
- A) Lower confidence threshold for performance  B) Add more detailed prompt for performance  C) Temporarily disable performance category entirely while improving its prompt, restoring developer trust  D) Run performance as separate pass

**中**: 一個類別噪音極高，導致開發者忽略所有輸出包括正確的安全發現。反直覺但正確的短期修法？
- A) 降 performance confidence 閾值  B) 加更詳細 prompt  C) 暫時完全停用 performance 類別  D) performance 另跑一 pass

**答案**: C

**為什麼對**: 一個噪音類別污染所有類別信任。反直覺修法：從輸出中完全移除噪音類別——恢復開發者對剩餘的信任——再改善重啟。留著加更多指令（A/B）保持噪音流動。
**為什麼錯**: A/B 保持噪音流動；D 分離 pass 不修 prompt 且仍訓練開發者忽略。
{來源}: HAMZA-Q32

---

### D4.1f — 內聯理由減少調查時間 / inline rationale
**🔑 觸發關鍵字**：`40% false positive rate` `bottleneck is investigation time` `must click into each finding` `stakeholders rejected any approach that filters` → 不能過濾但要減少調查時間
**判定**：每個 finding 加簡短內聯理由（違反的規則 + 為何此例不是已知可接受模式）

**EN**: Code review averages 15 findings/PR with 40% false positive rate. Bottleneck is investigation time—developers must click into each finding. CLAUDE.md has comprehensive rules. Stakeholders rejected filtering before review. What change best addresses investigation time?
- A) Add confidence score (1-10) for sorting  B) Require Claude to include brief inline rationale with each finding—specific rule violated and why this instance isn't acceptable  C) Reduce scope to security/correctness only  D) Run two independent instances, surface only consensus

**中**: 審查平均 15 finding/PR，40% false positive。瓶頸是調查時間——要逐一點開看推理。CLAUDE.md 已有完整規則。利益相關者拒絕過濾。什麼改動最能減少調查時間？

**答案**: B

**為什麼對**: 內聯理由消除點開瓶頸而不過濾。開發者直接在列表中讀規則+推理。confidence 分數仍需點開驗證。scope 縮減和共識過濾是 pre-review 過濾——被利益相關者否決。
**為什麼錯**: A 仍需點開驗證分數是否合理；C/D 是過濾——被否決。
{來源}: HAMZA-Q39

---

### D4.1g（變體 H）— 註釋文件分類標準
**🔑 觸發關鍵字**：`'check that comments are accurate and up-to-date'` `flag acceptable patterns (TODO markers, straightforward descriptions)` `missing comments that describe behavior the code no longer implements` → 模糊「準確」無操作定義
**判定**：用具體分類準則取代——只在描述行為與程式碼矛盾時標記

**EN**: Review prompt says 'check that comments are accurate.' Findings flag acceptable patterns (TODO, straightforward descriptions) while missing stale comments describing behavior code no longer implements. What addresses root cause?
- A) Few-shot examples  B) Replace vague instruction with specific categorical criterion: flag when described behavior contradicts code; skip TODOs and style  C) Add second review pass for comments  D) Expand scope to all inline comments

**中**: prompt 說「檢查註釋準確」。標記可接受模式卻漏過時註釋。什麼解根因？

**答案**: B

**為什麼對**: 「檢查註釋準確」無操作定義——模型套用原本判斷標記看起來可疑的。修法：用分類決策規則取代。few-shot (A) 治症狀；二次 pass (C) 加成本不修損壞指令。
**為什麼錯**: A 治症狀；C 加成本；D 擴大範圍不解根因。
{來源}: HAMZA-Q42

---

## Task 4.2 — Few-Shot Prompting

### D4.2a — Few-shot 範例一致格式 / few-shot for output format
**🔑 觸發關鍵字**：`vary widely in format` `some include file paths and line numbers, others are vague` `consistent, actionable format` → 輸出格式不一致
**判定**：提供 2-4 個 few-shot 範例展示確切期望格式

**EN**: Code review comments vary in format: some with paths/line numbers, some vague summaries, some bullets, some prose. Want consistent format: file path, line number, issue, suggested fix. Most effective way?
- A) Add format specification to system prompt  B) Provide 2-4 few-shot examples showing exact desired output format for different issue types  C) Use --output-format json and parse  D) Ask Claude to self-review and reformat

**中**: 程式碼審查評論格式不一致：有的含路徑行號、有的模糊、有的條列、有的散文。想要一致格式。最有效做法？

**答案**: B

**為什麼對**: 展示確切格式的 few-shot 範例是達成一致格式輸出的最有效技術。看到具體範例使要求無歧義。
**為什麼錯**: A 是可能已試過的格式規格；C 引入解析複雜度；D 加 round-trip 仍可能產生不一致中間輸出。
{來源}: GITHUB-Q58

---

### D4.2b — 針對性 few-shot（模糊邊界案例）/ targeted few-shot for ambiguous cases
**🔑 觸發關鍵字**：`misclassifies ambiguous clauses that could fit two or more categories` `termination conditions and force majeure language` → 標準案例沒問題，模糊邊界錯
**判定**：建立針對性 few-shot 展示模糊案例的推理過程

**EN**: Contract clause extraction handles standard clauses well but misclassifies ambiguous ones (both termination + force majeure). Which few-shot approach most effective?
- A) More examples of standard, unambiguous clauses  B) Targeted examples demonstrating ambiguous-case handling: showing reasoning for why a clause belongs to one category not the other  C) Switch from classification to extraction + rule-based classifier  D) Add confidence score, route low-confidence to human review

**中**: 合約條款抽取標準條款沒問題但模糊條款常分錯（同時含終止和不可抗力）。哪種 few-shot 最有效？
- A) 更多標準條款範例  B) 針對性範例展示模糊案例處理推理  C) 改抽取 + 規則分類器  D) 加 confidence 路由人工

**答案**: B

**為什麼對**: 針對模糊場景的定向 few-shot 展示分類決策背後的推理，是改善邊界案例的最有效技術。標準範例不教模型處理跨類別邊界。
**為什麼錯**: A 強化已有行為不解缺口；C 繞過問題不解；D 是操作防護但不改善模型準確度。
{來源}: GITHUB-Q59

---

### D4.2c — Few-shot 針對特定格式（prose 提取）/ few-shot for prose extraction
**🔑 觸發關鍵字**：`tabular data is high (94%) but prose-only documents show only 72%` `most targeted approach to improve prose extraction` → 某格式準確度低
**判定**：加針對該格式（prose）的 few-shot 範例

**EN**: Financial extraction: tabular accuracy 94%, prose-only 72%. Most targeted approach to improve prose accuracy?
- A) Increase emphasis with stronger language  B) Add few-shot examples showing correct extraction from prose-formatted documents, including numbers in sentence form  C) Pre-process prose into table format  D) Separate prompt for prose: identify number sentences first

**中**: 財務提取：表格 94% 準確、純散文只有 72%。最精準改善散文提取的做法？
- A) 加強語氣  B) 加 few-shot 展示正確從散文提取，包括句子中的數字  C) 預處理散文轉表格  D) 為散文用不同 prompt

**答案**: B

**為什麼對**: 展示各種格式正確提取的 few-shot 直接解決散文文件的準確度缺口。模型已能泛化表格；缺口在散文，針對性格式範例最有效率。
**為什麼錯**: A 強調不解結構模式差異；C 需可靠預處理任意散文（非平凡）；D 加複雜度且可能漏數字。
{來源}: GITHUB-Q60

---

### D4.2a（變體 H）— Few-shot 格式示範（可操作回饋）
**🔑 觸發關鍵字**：`feedback isn't actionable` `'complex ticket allocation logic'` `'potential null pointer'` `detailed instructions still produce inconsistent output` → 詳細指令仍不一致
**判定**：2-4 個 few-shot 範例展示完整可操作 finding 格式

**EN**: Reviews identify valid issues but feedback isn't actionable—"complex ticket allocation logic" without fix suggestions. Adding "always include specific fix suggestions" still produces inconsistent output. What technique most reliably produces consistently actionable feedback?
- A) More step-by-step instructions  B) Reduce temperature to 0  C) Add 2-4 few-shot examples showing complete actionable findings—location, issue, root cause, specific suggested fix with corrected code  D) Post-processing filter

**中**: 審查有效但不Actionable——無具體修復建議。加「總是含具體修復」仍不一致。什麼技術最可靠產生一致可操作回饋？

**答案**: C

**為什麼對**: 散文指令永遠留詮釋空間——邊界情況比指令成長更快。2-4 個完整範例給模型輸出模式來一致複製。temperature 控制隨機性非完整性。過濾隱藏不一致不修復。
**為什麼錯**: A 繼續失敗方法；B temperature 控制隨機性非完整性；D 隱藏不一致。
{來源}: HAMZA-Q38

---

### D4.2d（變體 H）— Few-shot 結構多樣性（提取）
**🔑 觸發關鍵字**：`returns null for methodology_section` `methodology is clearly described inline in document prose` `not in a dedicated section header` → 結構變化導致空提取
**判定**：加 few-shot 展示不同文件結構的正確提取

**EN**: Pipeline frequently returns null for methodology_section even when methodology is described inline in prose (not in dedicated header). Most effective fix?
- A) Make methodology_section required  B) Add more max_tokens  C) Add 2-4 few-shot examples showing correct extraction from inline methodology vs dedicated headers  D) Use tool_choice: "any"

**中**: pipeline 常回 null 因為方法論在散文中而非專門標題。最有效修法？

**答案**: C

**為什麼對**: 文件結構變化時，展示兩種模式的範例大幅減少空欄位提取。模型學會跨格式的有效提取形狀。required (A) 是虛構工廠——模型會編造方法論。
**為什麼錯**: A 必填+缺失 = 虛構；B max_tokens 與提取邏輯無關；D tool_choice 不解此問題。
{來源}: HAMZA-Q33

---

### D4.2e — ORIGINAL：Few-shot 減少 false positive 同時啟用泛化
**🔑 觸發關鍵字**：`false positives on acceptable patterns` `distinctive code shapes that are fine` `reduce false positives while enabling generalization` → 要減 false positive 但保持泛化
**判定**：用 few-shot 區分可接受模式和真正問題，讓模型泛化判斷到新模式

**EN**: Your security review prompt flags acceptable patterns (input sanitization wrappers, ORM parameterized queries) as vulnerabilities. You want Claude to distinguish acceptable patterns from genuine issues AND generalize judgment to novel code, not just memorize an allowlist. What approach works?
- A) Compile an exhaustive allowlist of acceptable code patterns and add "never flag any of these" to the prompt  B) Provide 2-4 few-shot examples distinguishing acceptable patterns from genuine issues, each showing the reasoning for why one is safe and the other is a real vulnerability  C) Add a confidence threshold below which findings are auto-dismissed  D) Switch to a rule-based static analysis tool

**中**: 安全審查把可接受模式（輸入消毒、ORM 參數化查詢）標為漏洞。要 Claude 區分可接受和真正問題，且泛化到新程式碼而不只背白名單。什麼做法有效？

**答案**: B

**為什麼對**: few-shot 範例區分可接受 vs 真正問題並展示推理——讓模型泛化判斷到新模式而非只匹配預設清單。窮舉白名單 (A) 無法泛化到新值。confidence (C) 是不可靠訊號。rule-based (D) 放棄 AI。
**為什麼錯**: A 無法泛化新模式；C 模型 confidence 校準差 `[不可靠訊號]`；D 放棄 AI 審查。
{來源}: ORIGINAL-4.2

---

### D4.2f — ORIGINAL：Few-shot token 開銷取捨
**🔑 觸發關鍵字**：`few-shot examples add token overhead` `every request pays the cost` `when does the tradeoff justify the overhead` → few-shot 每次都要付 token 成本，何時值得
**判定**：用於重複高頻工作流程（每次結果一致性重要）時值得；低頻或一次性任務不值得

**EN**: Your team debates whether to add 4 few-shot examples (totaling ~800 tokens) to an extraction pipeline that processes 10,000 documents/day. A colleague argues the per-request token cost is wasteful. When does the few-shot tradeoff clearly justify the overhead?
- A) Never—few-shot examples are always replaceable by longer prose instructions  B) When the task is high-frequency and output consistency directly affects downstream parsing reliability—the token cost is outweighed by reduced reprocessing and manual review  C) Only when the model is a smaller tier that needs examples to compensate for lower capability  D) Only for one-off tasks where you can afford the tokens

**中**: 團隊辯論是否加 4 個 few-shot（共約 800 token）到日處理 10,000 文件的 pipeline。同事說每次 token 成本浪費。何時 few-shot 取捨明顯值得開銷？

**答案**: B

**為什麼對**: 高頻工作流程中，few-shot 一次定義但每次重複帶來一致性——減少下游解析失敗和人工審查的成本遠超 token 開銷。考試指南明確指出 few-shot 在指令單獨不一致時最有效。
**為什麼錯**: A 散文指令的詮釋空間使其不如具體範例；C 大模型也受益於 few-shot；D 一次性任務 token 成本比例更高但不重複受益。
{來源}: ORIGINAL-4.2

---

### D4.2g — ORIGINAL：Few-shot vs 重新 prompt（邊界情況處理）
**🔑 觸發關鍵字**：`ambiguous clause that contains both termination conditions and force majeure language` `prose instructions alone` `consistently misclassifies` → 標準沒問題但邊界錯
**判定**：針對模糊案例的 few-shot 展示分類推理

**EN**: Your contract clause classifier handles standard clauses well but consistently misclassifies ambiguous clauses spanning two categories. Prose instructions ("when a clause has both termination and force majeure, classify by the dominant theme") produce inconsistent results. What works better?
- A) Add more standard, unambiguous clause examples to reinforce the schema  B) Create targeted few-shot examples specifically for ambiguous cases, showing the reasoning for why each belongs to one category  C) Switch from classification to extraction—extract text without categorizing  D) Add a confidence score and route low-confidence to human

**中**: 合約分類器標準條款沒問題但模糊條款常分錯。散文指令也不一致。什麼更好？

**答案**: B

**為什麼對**: 針對模糊場景的定向 few-shot 展示分類推理是最有效的邊界案例改善技術。標準範例 (A) 不教模型處理跨類別邊界。confidence 路由 (D) 是操作防護但不改善模型判斷。
**為什麼錯**: A 強化已有行為；C 繞過問題；D 不改善準確度 `[不可靠訊號]`。
{來源}: ORIGINAL-4.2

---

### D4.2h — ORIGINAL：Few-shot 展示不同文件結構的提取
**🔑 觸發關鍵字**：`inline citations vs bibliographies` `methodology sections vs embedded details` `varied document structures` → 文件結構多樣化
**判定**：加 few-shot 展示不同結構格式的正確提取

**EN**: Your research extraction system processes papers with varied structures—some use inline citations, some use bibliographies; some have dedicated methodology sections, others embed methodology in prose. Extraction accuracy varies by structure type. What few-shot strategy best addresses this?
- A) Add more examples of the most common structure type  B) Create few-shot examples showing correct extraction from each distinct structure pattern  C) Normalize all papers to a standard format before extraction  D) Use separate extraction models per structure type

**中**: 提取系統處理結構多樣的論文。不同結類型準確度差。什麼 few-shot 策略最佳？

**答案**: B

**為什麼對**: 考試指南指出 few-shot 展示不同文件結構的正確處理（內聯引用 vs 書目、方法論段 vs 內嵌細節）是降低結構相關錯誤的正確做法。模型學會跨結構泛化。
**為什麼錯**: A 只強化最常見結構；C 預處理任意結構非平凡 `[過度工程]`；D 多模型增加維護負擔。
{來源}: ORIGINAL-4.2

---

## Task 4.3 — Tool Use + JSON Schema 結構化輸出

### D4.3a — Tool use + JSON schema 消除語法錯誤 / tool use guarantees valid JSON
**🔑 觸發關鍵字**：`3% of responses have JSON syntax errors` `missing commas, unescaped characters, truncated objects` `break downstream parser` → 要求 JSON 但常有語法錯
**判定**：改用 tool use + JSON schema，從 tool_use block 讀結構化資料

**EN**: Extraction pipeline requests JSON via prompt code block. ~3% have syntax errors: missing commas, unescaped chars, truncated objects. Most reliable way to eliminate JSON syntax errors?
- A) Validation step re-running prompt up to 3 retries  B) Switch to tool use with defined JSON schema as input parameter; extract from `tool_use` response block  C) Add instruction "Your response must be valid JSON"  D) Regex post-processor to fix common errors

**中**: 抽取 pipeline 用 prompt 要求 JSON code block。約 3% 有語法錯誤。最可靠消除 JSON 語法錯誤的方法？
- A) 驗證步驟最多重試 3 次  B) 改 tool use + JSON schema，從 tool_use block 提取  C) 加指令 "必須是有效 JSON"  D) regex 後處理修常見錯

**答案**: B

**為什麼對**: tool use + JSON schema by construction 保證 schema-compliant 結構化輸出，完全消除語法錯誤。模型填入工具呼叫的 input 參數而非生成自由文字 JSON。
**為什麼錯**: A 降低頻率不消除；C 靠模型自檢不提供確定性保證；D 脆弱 workaround 無法處理所有錯誤模式。
{來源}: GITHUB-Q61

---

### D4.3a（變體）— Tool use + JSON schema
**🔑 觸發關鍵字**：`malformed JSON: trailing commas, unquoted keys, markdown fences` `guarantee schema-compliant output` → 同上
**判定**：定義抽取工具其 input schema = 你的 output schema，從 tool_use block 讀

**EN**: Downstream parsing fails on malformed JSON: trailing commas, unquoted keys, markdown fences. Most reliable way to guarantee schema-compliant output?
- A) Lower temperature to zero  B) Add "return only valid JSON, no markdown" in system prompt  C) Post-process with lenient JSON repair library  D) Define an extraction tool whose input schema is your output schema and read structured data from tool_use block

**中**: 下游解析因畸形 JSON 失敗：尾逗號、未引號 key、markdown 圍欄。最可靠保證 schema-compliant 輸出的方法？
- A) temperature 降零  B) system prompt 加 "return only valid JSON"  C) 後處理 JSON 修復庫  D) 定義抽取工具 input schema = output schema，從 tool_use block 讀

**答案**: D

**為什麼對**: tool use + JSON schema 是保證語法有效、schema-shaped 輸出的路徑——完全消除畸形 JSON 類別。prompt 指令和低 temperature 降低但不消除錯誤，修復庫猜測意圖。
**為什麼錯**: A 降低不消除；B 機率服從；C 猜測意圖。
{來源}: TT-Q51

---

### D4.3b — tool_choice: "any"（未知文件類型）/ tool_choice any
**🔑 觸發關鍵字**：`two extraction tools` `do not know in advance which type` `30% returns text description instead of calling either tool` → 多個有效工具但模型常回文字
**判定**：設 `tool_choice: "any"` 保證呼叫某工具但不指定哪個

**EN**: Two extraction tools: `extract_invoice_schema` and `extract_receipt_schema`. Document type unknown in advance. After `tool_choice: "auto"`, 30% returns text instead of calling either tool. Correct fix?
- A) Set `tool_choice: "any"` to guarantee model calls one of the available tools without specifying which  B) Set `tool_choice: {"type": "tool", "name": "extract_invoice_schema"}`  C) Add system prompt "Always call one of the tools"  D) Merge both schemas into single tool

**中**: 兩個抽取工具，文件類型未知。auto 模式下 30% 回文字。正確修法？
- A) tool_choice: "any" 保證呼叫某工具不指定哪個  B) 強制 invoice 工具  C) system prompt 加「永遠呼叫工具」  D) 合併兩 schema

**答案**: A

**為什麼對**: tool_choice: "any" 保證模型呼叫工具而非回文字，不需指定哪個。多個有效工具且要確保呼叫一個的正確用法。
**為什麼錯**: B 強制特定工具在不知類型時不對；C 機率服從已失敗；D 有效架構改動但比配置更改費工。
{來源}: GITHUB-Q62

---

### D4.3b（變體）— tool_choice: "any"（多種文件類型）
**🔑 觸發關鍵字**：`separate extraction tools for invoices, receipts, and purchase orders` `unknown type` `never a conversational text reply` → 同上
**判定**：tool_choice: "any"

**EN**: Separate extraction tools for invoices, receipts, POs; documents arrive unknown type. Need guaranteed structured output—never conversational text. Which tool_choice?
- A) "any"—model must call some tool, selects schema matching document  B) "none" relying on system prompt  C) Force invoice tool since most common  D) "auto"—model naturally prefers tools

**中**: 發票、收據、PO 各有抽取工具，文件類型未知。需保證結構化輸出——絕不回文字。哪個 tool_choice？

**答案**: A

**為什麼對**: tool_choice: "any" 保證工具呼叫同時把 schema 選擇留給模型——正好適合未知類型多 schema。auto 允許文字回覆，強制 invoice 工具會誤抽收據和 PO。
**為什麼錯**: B "none" 阻止工具呼叫；C 強制單一工具誤抽其他類型；D auto 允許文字。
{來源}: TT-Q53

---

### D4.3c — Nullable 欄位防止虛構 / nullable field prevents hallucination
**🔑 觸發關鍵字**：`vendor_tax_id as required` `fills the field with plausible-looking fabricated values` `schema-level fix` → 必填欄位 + 文件缺資料 → 模型虛構
**判定**：把欄位改為 optional/nullable，讓模型在資訊不存在時回 null

**EN**: Invoice schema marks `vendor_tax_id` as required. For documents lacking tax ID, model fills with fabricated values. Schema-level fix?
- A) Add prompt instruction "never invent tax IDs"  B) Fine-tune on invoices lacking tax IDs  C) Post-validate tax IDs against checksum  D) Make field optional/nullable so model returns null when information absent

**中**: invoice schema 把 vendor_tax_id 標為必填。文件缺 tax ID 時模型填入虛構值。schema 層修法？

**答案**: D

**為什麼對**: 必填欄位 + 文件缺資訊 = 模型被迫虛構以滿足 schema——設計創造了幻覺。nullable 欄位移除壓力。
**為什麼錯**: A prompt 告誡對抗 schema 而非修它；B 微調不必要；C 只抓可偵測的無效虛構。
{來源}: TT-Q52

---

### D4.3c（變體 H）— Nullable 欄位防止虛構
**🔑 觸發關鍵字**：`tax_id as a required string` `40% include tax_id; 60% do not` `what happens on the 60%` → 必填欄位 + 文件缺 → 虛構
**判定**：改 nullable 讓模型回 null

**EN**: Schema extracts contractor info. 40% of invoices include tax_id; 60% do not. You define tax_id as required string. What happens on the 60%?
- A) Model returns error  B) Model skips field  C) Model fabricates a value to satisfy required field  D) Entire extraction fails

**中**: schema 把 tax_id 標為必填。60% 的發票沒有。那 60% 會怎樣？

**答案**: C

**為什麼對**: 必填欄位 + 來源不含資訊 = 模型壓力虛構以滿足 schema——設計創造幻覺。修法：nullable 欄位讓模型誠實回 null。
**為什麼錯**: A/B/D 都不正確——模型會嘗試滿足 schema。
{來源}: HAMZA-Q35

---

## Task 4.4 — 驗證、重試、回饋迴圈

### D4.4a — 重試帶錯誤回饋 / retry with error feedback
**🔑 觸發關鍵字**：`line item amounts does not equal the total_amount field` `semantic errors, not schema syntax errors` `how should you implement the retry loop` → schema 通過但語義錯（行項加總≠總額）
**判定**：重試時附上原始文件 + 失敗的抽取 + 具體驗證錯誤讓模型自修正

**EN**: Invoice extraction passes JSON schema but 8% fail business rule: line items don't sum to `total_amount`. Semantic errors, not syntax. Well-formed documents. How to implement retry loop?
- A) Retry up to 3 times with same prompt  B) On failure, append original document, failed extraction, and specific validation error ("line items sum to X but total_amount is Y") to follow-up prompt  C) Flag as missing data, route to human review  D) Add `calculated_total` field, populate in post-processing

**中**: 發票抽取通過 schema 但 8% 失敗業務規則：行項加總不等於 total_amount。語義錯誤非語法。文件完整。怎麼實作重試迴圈？
- A) 同 prompt 重試 3 次  B) 失敗時附上原始文件 + 失敗抽取 + 具體驗證錯誤讓模型自修正  C) 標記缺資料送人工  D) 加 calculated_total 欄後處理填入

**答案**: B

**為什麼對**: retry-with-error-feedback 給模型需自修正的具體差異。文件完整、資料在，模型有修算術對齊的資訊。
**為什麼錯**: A 無回饋重試會重現同樣錯誤；C 過早送人工；D 靜默替換模型抽取值，若行項本身錯會傳播錯誤。
{來源}: GITHUB-Q63

---

### D4.4a（變體）— 重試帶錯誤回饋
**🔑 觸發關鍵字**：`dates in the wrong format and a missing currency code` `Pydantic validation` `how should the retry request be constructed` → 同上
**判定**：附上原始文件 + 失敗抽取 + 具體驗證錯誤

**EN**: Extraction fails Pydantic validation: wrong date format and missing currency code. How should retry request be constructed?
- A) Include original document, failed extraction, and specific validation errors so model can self-correct  B) Send only validation errors to minimize tokens—model remembers document  C) Switch to different model family for retry  D) Resend identical request—failures are transient sampling noise

**中**: 抽取失敗 Pydantic 驗證：日期格式錯、缺貨幣碼。重試請求怎麼建構？
- A) 附上原始文件 + 失敗抽取 + 具體驗證錯誤讓模型自修正  B) 只送驗證錯誤省 token——模型記得文件  C) 換模型家族重試  D) 重送相同請求

**答案**: A

**為什麼對**: retry-with-error-feedback 有效因模型看到它產生了什麼和精確哪裡錯。API 是 stateless——模型跨請求不記得，文件必須重送。相同重送會重現結構錯誤。
**為什麼錯**: B API stateless 模型不記得；C 不必要；D 重現結構錯誤。
{來源}: TT-Q54

---

### D4.4b — detected_pattern 欄位（false positive 分析）/ detected_pattern field
**🔑 觸發關鍵字**：`which specific code constructs are being flagged incorrectly` `systematic false positive analysis` `schema change` → 要知道是什麼 pattern 觸發 false positive
**判定**：加 `detected_pattern` 欄位記錄觸發 finding 的具體程式碼構造

**EN**: CI review pipeline generating high false positive rate. Team wants to understand which code constructs are flagged incorrectly. Current findings only have `file`, `line`, `description`. Which schema change best enables false positive analysis?
- A) Add `confidence` field (0-100)  B) Add `detected_pattern` field recording specific code construct that triggered finding  C) Add `category` field for grouping  D) Add `is_false_positive` boolean, instruct Claude to self-label

**中**: CI 審查 false positive 率高。團隊想知道哪些程式碼構造被錯標。目前只有 file/line/description。哪個 schema 變更最利系統分析 false positive？
- A) 加 confidence 欄  B) 加 detected_pattern 欄記錄觸發的程式碼構造  C) 加 category 欄分組  D) 加 is_false_positive boolean 讓 Claude 自標

**答案**: B

**為什麼對**: detected_pattern 直接捕捉什麼程式碼構造觸發每個 finding，讓團隊識別哪些 pattern 產生最多 false positive 並更新 prompt 標準。
**為什麼錯**: A confidence 不識別觸發原因；C 允許分組但非 pattern 級除錯；D 叫 Claude 自標 false positive 不可靠（無 ground truth）。
{來源}: GITHUB-Q64

---

### D4.4c — 檢查欄位是否在文件中（資訊缺失）/ check if field is present
**🔑 觸發關鍵字**：`field still extracts as null` `after 3 retry attempts` `each retry prompt includes original document and validation error` `what should you investigate` → 重試 3 次仍 null
**判定**：先查欄位是否真的在文件中——重試無法恢復不存在的資訊

**EN**: Pipeline failing on "guarantor address" field. After 3 retry attempts with error feedback, still extracts as null. What should you investigate before further retries?
- A) Increase retry limit from 3 to 5  B) Check whether guarantor address is actually present in the loan summary, or only referenced via external exhibit  C) Switch to larger model tier  D) Make guarantor address optional

**中**: pipeline 在 guarantor address 欄失敗。重試 3 次仍 null。進一步重試前該查什麼？
- A) 增加重試上限到 5  B) 查 guarantor address 是否真的在文件中，或只引用外部附件  C) 換大模型  D) 改 optional

**答案**: B

**為什麼對**: 重試只在文件含滿足驗證所需資訊時有效。引用外部附件的 loan summary 不含地址。再多重試也抽不出不存在的資訊。
**為什麼錯**: A 加重試不診斷為何失敗；C 大模型不解資料缺失；D 移除驗證而非診斷根因。
{來源}: GITHUB-Q67

---

### D4.4c（變體）— 重試無法恢復缺失資訊
**🔑 觸發關鍵字**：`contract_effective_date field consistently empty` `date genuinely appears only in a separate amendment document you never provide` `will retry fix this` → 同上欄位在另一份文件
**判定**：不會——重試無法恢復不在來源中的資訊；修法是提供該文件或讓欄位 nullable

**EN**: `contract_effective_date` consistently empty—inspection shows date appears only in separate amendment document you never provide. Will retry-with-error-feedback fix this?
- A) No—date fields categorically require regex post-processing  B) No—retries cannot recover information absent from source; fix is supplying amendment document or making field nullable  C) Yes—after enough retries model will locate date  D) Yes—with error highlighted, model will infer from context clues

**中**: contract_effective_date 一致為空——檢查顯示日期只在另一份附件文件中（你從未提供）。retry-with-error-feedback 能修嗎？
- A) 否——日期欄一律需 regex 後處理  B) 否——重試無法恢復缺失資訊；修法是提供附件文件或讓欄位 nullable  C) 是——重試夠多次會找到  D) 是——標出錯誤後模型會從 context 推斷

**答案**: B

**為什麼對**: retry 修格式和結構錯，不修缺失來源資訊。資料不在提供的文件中時，每次重試都相同失敗（或更糟，虛構）。retryable 格式錯 vs unretryable 缺資訊錯的區別直接被測。
**為什麼錯**: A 不是日期欄的特性；C/D 重試不會找到或推斷不在的資訊。
{來源}: TT-Q55

---

### D4.4d — 語義驗證設計進 schema / semantic validation in schema
**🔑 觸發關鍵字**：`extractions pass schema validation` `line items don't sum to the stated total` `what does this illustrate` → schema 通過但值互相矛盾
**判定**：嚴格 schema 消除語法錯但不消除語義錯——加 self-check 欄（calculated_total vs stated_total + conflict_detected boolean）

**EN**: Extractions pass schema validation, yet invoices regularly arrive downstream where line items don't sum to stated total. What does this illustrate, and what is the design response?
- A) Strict schemas eliminate syntax errors but not semantic errors—add self-check fields such as `calculated_total` alongside `stated_total` with `conflict_detected` boolean  B) Tool use wrong for numeric data—extract with regex  C) Schema under-constrained—stricter type annotations on amount fields  D) Model too small—route to larger model

**中**: 抽取通過 schema 驗證，但發票行項加總不等於總額。這說明了什麼？設計回應是？
- A) 嚴格 schema 消除語法錯但不消除語義錯——加 self-check 欄 calculated_total + stated_total + conflict_detected  B) tool use 不適合數值——用 regex  C) schema 限制不足——加嚴格型別  D) 模型太小——換大模型

**答案**: A

**為什麼對**: schema 一致性保證形狀不保證真實性：值可以是 well-typed 且互相矛盾。在 schema 中設計語義驗證（calculated vs stated totals、conflict flags）浮現差異供路由。更嚴格型別無法表達跨欄算術。
**為什麼錯**: B regex 不適當；C 更嚴格型別不解跨欄矛盾；D 模型大小不解此問題。
{來源}: TT-Q56

---

### D4.4e — 審查重跑帶前次結果（避免重複評論）/ re-run with prior findings
**🔑 觸發關鍵字**：`re-runs on the whole PR and reposts the same comments` `burying new findings` `correct re-run design` → 新 commit 觸發重跑，舊評論重複淹沒新發現
**判定**：把前次審查 findings 放入 context，指示 Claude 只報新的或仍末解決的問題

**EN**: When developer pushes new commits, review re-runs on whole PR and reposts same comments, burying new findings. Correct re-run design?
- A) Review only newest commit's diff in isolation  B) Include prior review findings in context and instruct Claude to report only new or still-unaddressed issues  C) Debounce reviews to once per day regardless of push frequency  D) Delete all previous review comments before each re-run

**中**: 開發者推新 commit 時，審查重跑整個 PR 並重貼相同評論，淹沒新發現。正確重跑設計？
- A) 只審最新 commit 的 diff  B) 把前次 findings 放入 context，指示 Claude 只報新的或仍末解決的問題  C) 每天只跑一次  D) 每次重跑前刪所有舊評論

**答案**: B

**為什麼對**: 把前次 findings 放入 context 並要求只報新的或仍開的問題消除重複同時保留連續性。
**為什麼錯**: A 只看最新 commit 漏與早期變更的互動；C 延遲回饋；D 刪歷史破壞審計軌跡。
{來源}: TT-Q46

---

### D4.4a（變體 H）— 重試帶錯誤回饋（日期格式）
**🔑 觸發關鍵字**：`dates formatted as MM/DD/YYYY` `schema requires ISO 8601` `rest of extraction looks correct` `most effective fix` → 格式錯誤用 retry-with-feedback
**判定**：重試附上文件 + 失敗結果 + 具體驗證錯誤讓模型自修正

**EN**: Extraction returns structured JSON but dates are MM/DD/YYYY when schema requires ISO 8601. Rest correct. Most effective fix?
- A) Add 'return dates in ISO 8601' to system prompt and re-run full extraction  B) Post-processing regex to reformat  C) Follow-up request including original invoice, failed output, specific error ('date must be YYYY-MM-DD, got MM/DD/YYYY') for model self-correction  D) Make date nullable, handle in app layer

**中**: 提取 JSON 但日期格式錯（MM/DD/YYYY vs ISO 8601）。其餘正確。最有效修法？

**答案**: C

**為什麼對**: 格式錯誤是輸出錯誤（錯結構）不是缺失資料——retry-with-error-feedback 正好適用：模型看到原始文件、失敗輸出、具體錯誤訊息後自修正。比全重跑便宜。
**為什麼錯**: A 全重跑浪費；B regex 修症狀不在模型內修正；D nullable 解虛構不是格式錯。
{來源}: HAMZA-Q44

---

### D4.4d（變體 H）— tool_use 語義錯誤
**🔑 觸發關鍵字**：`tool_use with strict schema` `line items don't sum to stated total` `dates in wrong fields` `why does this happen despite strict schema` → schema 通過但語義錯
**判定**：tool_use 只保證語法有效——不防止語義錯（算術不一致、欄位放錯）

**EN**: Using tool_use with strict JSON schema, validation still catches errors: line items don't sum to total, dates in wrong fields. Why despite strict schema?
- A) Schema not applied to nested arrays  B) tool_use eliminates syntax errors but not semantic errors like arithmetic inconsistency or wrong-field placement  C) Schema needs tool_choice: "any"  D) strict: true must be explicitly set

**中**: 用 tool_use + strict schema，驗證仍抓到行項加總不等、日期放錯欄。為什麼嚴格 schema 下仍發生？

**答案**: B

**為什麼對**: tool_use 只保證語法有效。schema 驗證結構和型別——無法強制算術關係（行項加總=總額）、語義欄位放置（對值在對欄位）、邏輯一致性。這些是語義錯誤需應用層驗證。
**為什麼錯**: A/C/D 都不正確。
{來源}: HAMZA-Q34

---

## Task 4.5 — Batch 處理策略

### D4.5a — Batch vs 即時（評估提案）/ batch vs real-time evaluation
**🔑 觸發關鍵字**：`blocking pre-merge check` `technical debt report generated overnight` `Message Batches API for 50% cost savings` `evaluate this proposal` → 評估是否兩個都換 batch
**判定**：只把不怕延遲的（過夜報告）換 batch；阻塞式 pre-merge 留即時

**EN**: Two workflows: (1) blocking pre-merge check, (2) overnight technical debt report. Manager proposes switching both to Batches API for 50% savings. How to evaluate?
- A) Batch for technical debt reports only; keep real-time for pre-merge checks  B) Switch both to batch with status polling  C) Keep real-time for both to avoid ordering issues  D) Switch both to batch with timeout fallback

**中**: 阻塞式 pre-merge check + 過夜技術債報告。主管提議兩個都換 batch 省 50%。如何評估？

**答案**: A

**為什麼對**: Message Batches API 最多 24 小時處理、無保證延遲 SLA。不適合阻塞式 pre-merge 但適合過夜批次。
**為什麼錯**: B 「通常更快」不可接受用於阻塞工作流程；C batch 可用 custom_id 對應順序（誤解）；D 不必要複雜化。
{來源}: GITHUB-Q11（同官方範例 Q11）

---

### D4.5a（變體）— Batch vs 即時
**🔑 觸發關鍵字**：`pre-merge check developers wait on` `nightly technical-debt report` `50% savings` → 同上
**判定**：過夜報告用 batch，pre-merge 留即時

**EN**: Finance asks to cut API costs. Two workflows: pre-merge check developers wait on, and nightly technical-debt report. Where does Batches API (50% savings) fit?
- A) Both, with fallback re-sending pre-merge synchronously if batch slow  B) Nightly report only—batch has up to 24-hour processing with no latency SLA, fine overnight but unacceptable for blocking check  C) Both—batches usually complete within an hour  D) Neither—batch results cannot be matched to requests

**中**: 財務要減 API 成本。兩工作流程：pre-merge check 和過夜報告。Batches API（省 50%）適用哪裡？

**答案**: B

**為什麼對**: batch 適合延遲容忍、非阻塞工作；「通常快」不是阻塞開發者合併的基礎。結果用 custom_id 清楚對應，所以 C 的前提錯，fallback 設計在簡單匹配 API 到工作流程即可的地方加複雜度。
**為什麼錯**: A 不必要複雜化；C 「通常快」不夠；D custom_id 可對應。
{來源}: TT-Q49

---

### D4.5b — custom_id 處理部分批次失敗 / custom_id for partial failures
**🔑 觸發關鍵字**：`50,000 contract documents` `what if a batch fails partway through` `partial batch failures` → 大批次部分失敗怎麼處理
**判定**：用 custom_id 對應請求和回應，只重送失敗的文件

**EN**: Compliance team runs weekly audit of 50,000 contracts via Batches API. Concern: "What if batch fails partway?" How to handle partial failures?
- A) Always resubmit entire batch  B) Use `custom_id` to correlate each request with response, identify error responses, resubmit only those  C) Set shorter processing window timeout  D) Switch to real-time API with retry

**中**: 合規團隊每週用 Batches API 審 50,000 份合約。擔心「批次中途失敗」。怎麼處理部分失敗？
- A) 全部重送  B) 用 custom_id 對應請求/回應，找出錯誤回應只重送那些  C) 設更短處理逾時  D) 改即時 API

**答案**: B

**為什麼對**: custom_id 專為對應批次請求和回應而設計，讓團隊識別哪些文件失敗只重送那些，避免重送整批的成本。
**為什麼錯**: A 浪費省下的 50% 重送成功的；C 處理窗口由 Anthropic 管理不能縮短（誤解）；D 過度保守。
{來源}: GITHUB-Q65

---

### D4.5a（變體 H）— Batch vs 即時（阻塞 vs 延遲容忍）
**🔑 觸發關鍵字**：`blocking pre-merge code review developers wait on` `nightly technical debt audit` `50% cost savings` `how should you evaluate` → 評估 batch 提案
**判定**：阻塞式留即時；延遲容忍的（過夜）用 batch

**EN**: Two workflows: (1) blocking pre-merge code review, (2) nightly technical debt audit. Manager proposes switching both to Batches API for 50% savings. How to evaluate?
- A) Switch both—savings applies equally  B) Keep both real-time  C) Use Batches API for nightly audit only; keep real-time for pre-merge  D) Switch both with 10-min polling fallback

**中**: 阻塞式 pre-merge + 過夜技術債審計。主管提議都換 batch。如何評估？

**答案**: C

**為什麼對**: Message Batches API: 50% 省、最多 24 小時、無保證延遲 SLA。pre-merge 阻塞 → 即時。nightly 延遲容忍 → batch。polling (D) 在 batch 需 24 小時時無助。
**為什麼錯**: A 「常在數分鐘完成」不可接受阻塞工作流程；B 無 SLA 誤解（custom_id 可對應）；D 不必要複雜化。
{來源}: HAMZA-Q36

---

### D4.5a2（變體 H）— Batch（延遲容忍的 deep analysis）
**🔑 觸發關鍵字**：`pre-merge commit hook that blocks PR merging` `'deep analysis' mode that runs overnight` `50% cost savings but requires polling` `which mode should use batch` → 哪個模式該用 batch
**判定**：延遲容忍的 deep analysis 用 batch；阻塞的 pre-merge 留即時

**EN**: CI has two modes: pre-merge hook blocking PR merge, and 'deep analysis' running overnight with polling. Which should use Batches API (50% savings, up to 24h)?
- A) Both  B) Pre-merge hook—it has polling infra  C) Deep analysis only—latency-tolerant, designed around async  D) Neither

**中**: CI 有兩模式：阻塞 pre-merge 和過夜 deep analysis。哪個該用 batch？

**答案**: C

**為什麼對**: pre-merge hook 阻塞合併——有人在等。Batches API 無保證延遲 SLA 可能最多 24 小時。deep analysis 已設計為非同步完成。batch 省 50% 完美適合延遲容忍非阻塞工作。
**為什麼錯**: A 阻塞工作流程不適合無 SLA batch；B 有人等的工作不該 batch；D 放棄省成本的機會。
{來源}: HAMZA-Q40

---

### D4.5c — ORIGINAL：Batch API 不支援多回合工具呼叫
**🔑 觸發關鍵字**：`multi-turn tool calling` `batch API does not support` `agent needs to call tools mid-request` → batch 不支援中途工具呼叫
**判定**：需要工具呼叫的 agent 工作流程不能用 batch——用即時 API

**EN**: Your compliance audit agent needs to extract clauses, then call a validation tool to check them against regulations, then refine extraction based on validation results—all within a single request. A colleague proposes moving this to the Batches API. What's the fundamental limitation?
- A) The Batches API limits requests to 4096 tokens, insufficient for multi-step work  B) The Batches API does not support multi-turn tool calling within a single request—you cannot execute tools mid-request and return results in the same batch item  C) The Batches API requires custom_id for tool calls, which adds complexity  D) The Batches API can support this if each tool call is submitted as a separate batch item

**中**: 合規審計 agent 需在單一請求內提取條款、呼叫驗證工具、依結果精煉。同事提議移到 Batches API。根本限制是什麼？

**答案**: B

**為什麼對**: 考試指南明確：batch API 不支援單一請求內的多回合工具呼叫——不能在請求中途執行工具並回傳結果。需要工具呼叫的 agent 工作流程必須用即時 API。
**為什麼錯**: A token 限制不是問題；C custom_id 與工具呼叫無關；D 每個工具呼叫作為獨立 batch item 破壞了單一 agent 的多回合流程。
{來源}: ORIGINAL-4.5

---

### D4.5d — ORIGINAL：大量批次前先在小樣本上精煉 prompt
**🔑 觸發關鍵字**：`50,000 documents` `before batch-processing large volumes` `maximize first-pass success rates` → 大批次前先小樣本測試
**判定**：先在小樣本集上測試和精煉 prompt，確認高首過成功率再大批次

**EN**: Your team plans to batch-process 50,000 contracts with a new extraction prompt. Each failed document costs reprocessing time and resubmission overhead. What should you do before submitting the full batch?
- A) Submit all 50,000 immediately—batch processing is cheap and failed documents can be resubmitted  B) Refine the prompt on a representative sample set first, verify first-pass success rate is high, then submit the full batch  C) Use a different model tier for the sample to evaluate quality  D) Submit in 10 batches of 5,000 to identify failures progressively

**中**: 團隊計畫用新提取 prompt 批次處理 50,000 份合約。每份失敗需重處理。提交全批次前該做什麼？

**答案**: B

**為什麼對**: 考試指南明確指出：在大批次處理前先用樣本集精煉 prompt 以最大化首過成功率並減少迭代重送成本。50,000 份 * 失敗率的重送成本遠超小樣本測試。
**為什麼錯**: A 直接提交浪費重處理成本 `[過度工程]` 反面——不夠工程；C 不同模型層的結果不代??? 表生產模型；D 漸進提交仍不先驗證 prompt 品質。
{來源}: ORIGINAL-4.5

---

### D4.5e — ORIGINAL：custom_id + chunking 處理批次失敗
**🔑 觸發關鍵字**：`some documents exceeded context limits` `resubmitting only failed documents` `custom_id` `appropriate modifications` → 批次中部分失敗（含超 context）怎麼精準重送
**判定**：用 custom_id 識別失敗文件，只重送那些並對超限文件分塊

**EN**: Your 50,000-document batch completes. 48,200 succeeded; 1,800 failed. Investigation shows 1,200 had corrupted metadata, 400 exceeded the model's context limit, and 200 hit transient API errors. How should you handle each failure category?
- A) Resubmit all 1,800 as-is in a new batch  B) Use custom_id to identify each failed document; resubmit the 200 transient errors as-is, chunk the 400 oversized documents, and route the 1,200 corrupted ones to a pre-processing step  C) Resubmit all 1,800 with increased max_tokens  D) Discard all failed documents and report them as unprocessable

**中**: 50,000 文件批次完成。48,200 成功、1,800 失敗：1,200 元資料損壞、400 超 context 限制、200 暫時 API 錯。怎麼處理每類失敗？

**答案**: B

**為什麼對**: 考試指南：用 custom_id 識別失敗文件，只重送那些並做適當修改（如對超 context 限制的文件分塊）。不同失敗類型需不同處理——暫時錯直接重送、超大文件分塊、損壞文件預處理。
**為什麼錯**: A 全重送不區分失敗類型 `[壓制錯誤]`；C max_tokens 不解 context 限制或損壞；D 放棄可恢復文件。
{來源}: ORIGINAL-4.5

---

### D4.5f — ORIGINAL：計算批次提交頻率以符合 SLA
**🔑 觸發關鍵字**：`calculate batch submission frequency` `SLA constraints` `4-hour windows` `24-hour batch processing` → 要保證 30 小時內完成需多少時間窗口
**判定**：根據 SLA 約束計算批次提交窗口——batch 最多 24 小時處理

**EN**: Your compliance team must deliver audit results within 30 hours of receiving documents. The Batches API processes within 24 hours with no guaranteed lower bound. How should you schedule batch submissions to guarantee the 30-hour SLA?
- A) Submit one large batch immediately—it will complete within 24 hours  B) Use 4-hour submission windows: submit the first batch immediately, if results haven't returned after 4 hours, resubmit via real-time API as fallback  C) Submit batches every hour to overlap processing windows  D) Use the Batches API with a 24-hour timeout, then switch to real-time for remaining documents

**中**: 合規團隊需在收到文件後 30 小時內交付結果。Batches API 最多 24 小時。怎麼安排批次提交以保證 30 小時 SLA？

**答案**: B

**為什麼對**: 考試指南建議根據 SLA 約束計算批次提交頻率（如用 4 小時窗口在 24 小時批次處理下保證 30 小時 SLA）。留 6 小時緩衝給即時 fallback。假設 batch 在 t=0 提交但 t=24 才回，fallback 有 6 小時。
**為什麼錯**: A 「24 小時內」不等於保證——可能剛好 24 小時留 6 小時給 fallback 但無緩衝；C 每小時提交浪費資源；D timeout 不消除已花時間。
{來源}: ORIGINAL-4.5

---

## Task 4.6 — 多實例與多 pass 審查架構

### D4.6a — 拆 pass 解注意力稀釋 / split passes for attention dilution
**🔑 觸發關鍵字**：`14 files` `single-pass review` `inconsistent results` `contradictory feedback` `attention dilution` → 多檔單 pass 審查不一致/矛盾
**判定**：拆成逐檔 local pass + 另一個 cross-file integration pass

**EN**: PR modifies 14 files. Single-pass review produces inconsistent results: detailed for some, superficial for others, obvious bugs missed, contradictory feedback. How to restructure?
- A) Split into focused passes: analyze each file individually for local issues, then separate integration-focused pass examining cross-file data flow  B) Require developers to split into 3-4 files  C) Switch to higher-tier model with larger context window  D) Run 3 independent passes, only flag issues in at least 2

**中**: PR 改 14 檔。單 pass 審查不一致、漏 bug、自相矛盾。怎麼重組？

**答案**: A

**為什麼對**: 拆成聚焦 pass 直接解決注意力稀釋。
**為什麼錯**: B 把負擔推給開發者；C 更大 context window 不解注意力品質（大模型解注意力陷阱）；D 共識制會壓制間歇抓到的真實 bug。
{來源}: GITHUB-Q12（同官方範例 Q12）

---

### D4.6a（變體）— 拆 pass 解注意力稀釋
**🔑 觸發關鍵字**：`14-file PR reviewed in one pass` `uneven depth, missed obvious bugs, and contradictory verdicts` → 同上
**判定**：逐檔 pass + integration pass

**EN**: A 14-file PR reviewed in one pass yields uneven depth, missed bugs, contradictory verdicts on identical code. What restructuring fixes this?
- A) Larger context window so all 14 files receive full attention  B) Three full-PR passes, keeping only findings at least twice  C) Per-file passes for local issues plus a separate integration pass for cross-file data flow  D) Repository rule capping PRs at 4 files

**中**: 14 檔 PR 一次審查產生不均深度、漏 bug、矛盾判定。怎麼重組修復？

**答案**: C

**為什麼對**: 失敗是注意力稀釋，context window 大小不解。逐檔聚焦 pass 確保均勻深度，integration pass 覆蓋跨檔關注。共識投票壓制間歇抓到的真實 bug，PR 大小限制把負擔推給開發者。
**為什麼錯**: A context window 不解注意力品質；B 共識壓制真實 bug；D 推給開發者。
{來源}: TT-Q48

---

### D4.6b — 獨立實例審查（自審盲點）/ independent review instance
**🔑 觸發關鍵字**：`same session to review` `misses two logic errors` `colleague catches in manual review` `reviewing its own code` → 同 session 自審漏 bug
**判定**：用獨立第二次 Claude 實例（無生成 context）審查

**EN**: Developer generates 300-line module, asks same session to review. Returns "looks good" but misses 2 logic errors a colleague catches. Most likely cause, and what architectural change addresses it?
- A) Context window too large—limit generation to smaller chunks  B) Reviewing instance retains reasoning context from generation, less likely to question own decisions. Use second independent Claude instance without generation context  C) Review prompt too vague—add more explicit criteria to same session  D) Generation model more capable than review model—switch to same tier

**中**: 開發者生成 300 行模組，叫同 session 審查。回「看起來沒問題」但漏 2 個邏輯錯。最可能原因？什麼架構變更解決？

**答案**: B

**為什麼對**: 自審限制是已知模式：模型保留生成推理 context 時較不可能找出自己輸出的錯。獨立審查實例無先前假設，能抓出生成實例忽略的問題。
**為什麼錯**: A 解 context 長度非推理 context 偏差；C 改善 prompt 但不解根本自審限制；D 解模型選擇非結構問題。
{來源}: GITHUB-Q66

---

### D4.6b（變體）— 獨立實例審查
**🔑 觸發關鍵字**：`same session reviews the generated code` `misses a logic error` `second developer reviewing manually finds the bug immediately` → 同上
**判定**：用獨立 Claude 實例無生成 context 審查

**EN**: Developer builds pipeline where Claude generates 200-line module, then same session reviews. Review returns minor style suggestions, misses logic error. Second developer finds bug immediately manually. What architectural change makes review more effective?
- A) Add more explicit review criteria to generation session's system prompt  B) Use second independent Claude instance without generation context to review—generating instance retains reasoning context making it less likely to question own decisions  C) Run review immediately after generation before other tool calls accumulate  D) Switch to larger model tier for review

**中**: 開發者建 pipeline：Claude 生成 200 行模組後同 session 審查。審查只回風格建議、漏邏輯錯。第二開發者手動立即找到。什麼架構變更讓審查更有效？

**答案**: B

**為什麼對**: 模型審查同 session 生成的程式碼時，保留生成推理 context，較不可能找出自己輸出的錯。獨立審查實例無先前假設，能抓出生成實例忽略的問題。
**為什麼錯**: A 改善 prompt 但不解根本自審限制；C 管理 context 長度但不移除偏差；D 改善能力但不改變結構問題。
{來源}: GITHUB-Q68

---

### D4.6b（變體）— 獨立實例審查
**🔑 觸發關鍵字**：`add "review your own work critically"` `same session's self-review` `generated bugs still slip through` → 同上自審指令無效
**判定**：用獨立第二次 Claude 實例無 context 審查

**EN**: You add "review your own work critically before finalizing" to code-generation prompt, but generated bugs still slip through same session's self-review. Why, and what works better?
- A) Model needs test suite passing before self-review  B) Self-review needs extended thinking  C) Instruction must appear at start of prompt  D) Generating session retains its own reasoning and won't question its decisions—use second, independent Claude instance without that context

**中**: 你在生成 prompt 加「最終前批判性自審」，但 bug 仍穿過同 session 自審。為什麼？什麼更好？
- A) 模型需測試通過才能自審  B) 自審需 extended thinking  C) 指令要在 prompt 開頭  D) 生成 session 保留自己的推理不會質疑自己——用獨立第二次 Claude 實例無 context 審查

**答案**: D

**為什麼對**: 模型在同 session 審查時繼承產生 bug 的推理，所以確認而非質疑。獨立審查實例缺那個 context，能抓到自審指令和 extended thinking 漏掉的細微問題。
**為什麼錯**: A/B/C 都不解自審盲點的結構問題。
{來源}: TT-Q47

---

### D4.6a（變體 H）— 拆 pass 解注意力稀釋
**🔑 觸發關鍵字**：`14 files` `inconsistent review depth` `contradictory findings` `flagging identical pattern as problematic in one file, acceptable in another` → 注意力稀釋
**判定**：拆逐檔 local pass + integration pass

**EN**: PR spanning 14 files produces inconsistent review depth—detailed on some, superficial on others, contradictory findings. Root cause and fix?
- A) Context window too small—larger model  B) Attention dilution—split into per-file local passes plus cross-file integration pass  C) Inconsistent formatting—auto-format first  D) Overly broad scope—restrict to security only

**中**: 14 檔 PR 審查不一致——深度不一、自相矛盾。根因和修法？

**答案**: B

**為什麼對**: 注意力稀釋——更大 context window 不解注意力品質。`[大模型解注意力]` for A
**為什麼錯**: A 更大窗口不解品質；C 格式化不修注意力；D 限範圍丟失覆蓋。
{來源}: HAMZA-Q37

---
---

# Domain 5: Context Management & Reliability（15%）

---

## Task 5.1 — 長對話 Context 保留

### D5.1a — Case facts block（交易事實持久化）/ persistent case facts block
**🔑 觸發關鍵字**：`20+ turns` `references the charge as "the overcharge from last month"` `without the specific amount` `customer disputes` → 長對話中精確數值被模糊化
**判定**：把交易事實（金額、日期、訂單號、狀態）提取到持久 case-facts block，每次 prompt 都含

**EN**: Customer support agent handles billing dispute over 20+ turns. Early on, customer stated charged $847.50 on March 3rd. Midway, agent references "the overcharge from last month" without specific amount. What context management technique prevents this?
- A) Use `/compact` at start to summarize prior turns  B) Extract transactional facts (amounts, dates, order numbers, statuses) into persistent "case facts" block included at beginning of every subsequent prompt  C) Increase context window by switching to larger tier  D) Instruct agent to re-read full conversation history before each response

**中**: 客服 agent 處理跨 20+ 輪的帳單爭議。早期客戶說被收 $847.50。中途 agent 稱「上個月那筆超收」沒帶金額。什麼 context 管理技術能防止？

**答案**: B

**為什麼對**: 把精確交易事實提取到持久 case-facts block，確保每次 prompt 都有特定數值、日期、細節，而非埋在不斷增長的歷史中。漸進摘要風險把這些壓成模糊引用。
**為什麼錯**: A /compact 有用但會失去交易事實精確度；C 不防止漸進摘要；D 長對話不實際。
{來源}: GITHUB-Q69

---

### D5.1a（變體）— Case facts block
**🔑 觸發關鍵字**：`beyond ~25 turns` `citing wrong refund amounts` `progressive summarization` `exact figures being blurred` → 同上漸進摘要失精確數值
**判定**：提取交易事實到持久 case-facts block

**EN**: Beyond ~25 turns, agent starts citing wrong refund amounts. Progressive summarization blurs exact figures into "a refund of around $50." Standard fix?
- A) Summarize more aggressively  B) Ask customer to restate amounts when >25 turns  C) Extract transactional facts (amounts, dates, order numbers, statuses) into persistent case-facts block included in every prompt outside summarized history  D) Switch to model with larger context window

**中**: 超過約 25 輪後 agent 開始引用錯誤退款金額。漸進摘要把精確數值模糊成「約 $50 的退款」。標準修法？

**答案**: C

**為什麼對**: 漸進摘要特徵性地失去精確數值。模式是把精確交易事實持久化在結構化 block 中，隨摘要旁邊跑，免疫壓縮。更大窗口延遲但不移除問題，重問客戶損信任。
**為什麼錯**: A 更激進摘要更不準；B 損信任；C 更大窗口延遲不解。
{來源}: TT-Q10

---

### D5.1b — Lost in the middle 效應 / lost in the middle effect
**🔑 觸發關鍵字**：`omits or contradicts findings that appeared in the middle sections` `single large message` `six subagents each returning 800-1,200 tokens` → 合成遺漏/矛盾中間段落
**判定**：lost in the middle 效應——把關鍵摘要放開頭 + 用明確 header 組織段落

**EN**: Multi-agent pipeline aggregates findings from 6 subagents (800-1200 tokens each) in single large message. Final report consistently omits/contradicts findings from middle sections. Most likely cause and mitigation?
- A) Subagents returning conflicting info—add dedup  B) Synthesis hitting output token limit—increase max_tokens  C) "Lost in the middle" effect—models process beginning/end reliably but miss middle. Place key findings at beginning, organize with explicit headers  D) Context window exhausted—route through secondary summarization agent

**中**: 多 agent pipeline 把 6 個子 agent 的 findings 合成一則大訊息。最終報告一致遺漏/矛盾中間段落的 findings。最可能原因和緩解？
- A) 子 agent 衝突——加去重  B) 輸出 token 上限——增 max_tokens  C) lost in the middle 效應——把關鍵放開頭、用 header 組織  D) context window 耗盡——二次摘要 agent

**答案**: C

**為什麼對**: lost in the middle 效應是有文獻的限制：模型可靠處理長輸入的開頭和結尾但忽略中段。把關鍵 findings 放開頭 + 明確 section header 大幅緩解。
**為什麼錯**: A 解資料一致性非位置注意力問題；B 解輸出長度非輸入注意力；D 加 pipeline 複雜度但不直接解位置注意力。
{來源}: GITHUB-Q70

---

### D5.1a（變體 H）— Case facts block（漸進摘要毀精確值）
**🔑 觸發關鍵字**：`15-turn support session` `"a recent refund"` `"prompt processing"` `$247.83 refund promised by Friday` → 精確數值被漸進摘要壓成模糊散文
**判定**：提取交易事實到持久 case-facts block，每次 prompt 含

**EN**: After 15-turn support session, agent refers to "a recent refund" and "prompt processing" but customer's original claim specified $247.83 refund promised by Friday. What context management failure caused this?
- A) Token budget exceeded, silently dropped tool result  B) Progressive summarization compressed specific transactional facts into vague prose  C) Lost-in-the-middle effect on conversation history  D) Tool result truncated

**中**: 15 輪後 agent 稱「最近一筆退款」但客戶原稱 $247.83 退款承諾週五前。什麼 context 管理失敗造成？

**答案**: B

**為什麼對**: 漸進摘要首先毀高價值 token。$247.83 + 週五 → 「一筆退款」+「及時」。修法：提取交易事實（金額、日期、訂單 ID）到持久 case-facts block，每次 prompt 注入，不壓縮。
**為什麼錯**: A/C/D 誤認原因。
{來源}: HAMZA-Q46

---

### D5.1c — 子 agent 回傳結構化資料非冗長鏈 / subagents return structured data
**🔑 觸發關鍵字**：`subagents return verbose reasoning chains and full source text` `coordinator hitting context limits` `synthesis quality degrading` → 子 agent 回傳冗長推理+全文撐爆 coordinator context
**判定**：修改子 agent 回傳結構化資料（key facts、citations、relevance scores）而非冗長散文和推理鏈

**EN**: Research subagents return verbose reasoning chains and full source text to coordinator. Coordinator hitting context limits, synthesis quality degrading. Most effective fix?
- A) Increase coordinator's max_tokens  B) Instruct coordinator to summarize incoming results before processing  C) Modify subagents to return structured data (key facts, citations, relevance scores) instead of verbose prose and reasoning chains  D) Reduce number of subagents

**中**: 子 agent 回傳冗長推理鏈和全文給 coordinator。coordinator 撐 context 上限、synthesis 品質降。最有效修法？

**答案**: C

**為什麼對**: 考試指南：修改上游 agent 回傳結構化資料（key facts、citations、relevance scores）而非冗長內容和推理鏈——當下游 agent context 預算有限時。推理在子 agent context 內發生——只有蒸餾結論應跨 agent 邊界。coordinator 摘要 (B) 加處理不修來源。
**為什麼錯**: A max_tokens 是創可貼；B coordinator 摘要不解來源；D 減子 agent 降覆蓋。
{來源}: HAMZA-Q51

---

### D5.1d — ORIGINAL：傳遞完整對話歷史維持連貫性
**🔑 觸發關鍵字**：`passing complete conversation history in subsequent API requests` `maintain conversational coherence` `dropping earlier turns` → API 是 stateless——需每次傳完整歷史
**判定**：每次 API 請求傳遞完整對話歷史以維持連貫性

**EN**: Your support agent uses the Claude API directly (not the Agent SDK). After 12 turns, the agent starts repeating questions it already asked and ignoring commitments it made earlier. Investigation shows your code sends only the last 3 turns to the API to "save tokens." What's the correct fix?
- A) Summarize turns 1-9 and send the summary + turns 10-12  B) Send the complete conversation history in each API request—the API is stateless and needs full context to maintain coherence  C) Increase max_tokens so the model can hold more in working memory  D) Store prior turns in a database and have the agent query them via a tool when needed

**中**: agent 直接用 API。12 輪後開始重複問題、忽略先前承諾。程式碼只送最後 3 輪「省 token」。正確修法？

**答案**: B

**為什麼對**: 考試指南明確：在後續 API 請求中傳遞完整對話歷史以維持對話連貫性的重要性。API 是 stateless——每次需完整 context。只送最近幾輪會遺失先前承諾和事實。
**為什麼錯**: A 摘要可能遺失精確事實（同 D5.1a）；C max_tokens 控制 output 非輸入記憶；D 工具查詢增加延遲和 token 開銷 `[過度工程]`。
{來源}: ORIGINAL-5.1

---

### D5.1e — ORIGINAL：裁剪冗長工具輸出只留相關欄位
**🔑 觸發關鍵字**：`tool results accumulate in context` `consume tokens disproportionately to their relevance` `40+ fields per order lookup when only 5 are relevant` → 工具回傳過多欄位消耗 context
**判定**：裁剪工具輸出只留相關欄位再累積到 context

**EN**: Your support agent calls `lookup_order` which returns 42 fields including internal IDs, warehouse codes, and logistics metadata. Only 5 fields (order_id, status, total, items, shipping_date) are relevant to support conversations. After 8 lookups, context is bloated. What's the most effective fix?
- A) Increase the context window by switching to a larger model tier  B) Trim the tool output to return only the 5 support-relevant fields before accumulating in context, using a PostToolUse hook or modified tool definition  C) Summarize the 42 fields into a paragraph after each lookup  D) Reduce the number of order lookups per session

**中**: agent 呼叫 lookup_order 回傳 42 欄，只有 5 欄與客服相關。8 次查詢後 context 膨脹。最有效修法？

**答案**: B

**為什麼對**: 考試指南：裁剪冗長工具輸出只留相關欄位再累積到 context（如從訂單查詢只留退貨相關欄位）。PostToolUse hook 或修改工具定義在結果進入 context 前裁剪——根源解決。
**為什麼錯**: A 更大窗口不解 token 消耗速度 `[大模型解注意力]`；C 摘要 42 欄比裁剪浪費更多處理；D 減查詢影響功能。
{來源}: ORIGINAL-5.1

---

### D5.1f — ORIGINAL：子 agent 在結構化輸出中含 metadata
**🔑 觸發關鍵字**：`subagents to include metadata` `dates, source locations, methodological context` `structured outputs to support accurate downstream synthesis` → 子 agent 輸出缺 metadata 導致 synthesis 不準
**判定**：要求子 agent 在結構化輸出中包含 metadata（日期、來源位置、方法論 context）

**EN**: Your synthesis agent produces reports with factual claims but no dates, source locations, or methodological context. When downstream consumers try to verify claims, they can't trace them back to sources. What should you require subagents to include?
- A) A separate "References" section at the end of the report  B) Metadata (dates, source locations, methodological context) embedded in each structured output so the synthesis agent can preserve attribution through to the final report  C) Full source documents stored in a database for later lookup  D) A confidence score on each claim

**中**: synthesis 產報告有 claim 但無日期、來源位置、方法論 context。下游無法驗證。該要求子 agent 包含什麼？

**答案**: B

**為什麼對**: 考試指南：要求子 agent 在結構化輸出中包含 metadata（日期、來源位置、方法論 context）以支援準確的下游合成。metadata 嵌入每個結構化輸出確保 synthesis 能保留屬性到最終報告。
**為什麼錯**: A 末尾參考段不連結個別 claim；C 存資料庫不整合溯源入報告；D confidence 不提供溯源 `[不可靠訊號]`。
{來源}: ORIGINAL-5.1

---

### D5.1g — ORIGINAL：要求子 agent 回傳結構化資料限制 context 預算
**🔑 觸發關鍵字**：`downstream agents have limited context budgets` `structured data instead of verbose content` `verbose reasoning chains` → 下游 context 有限，上游回傳太多
**判定**：修改上游 agent 回傳結構化蒸餾結果（key facts、citations、relevance scores）

**EN**: In your multi-agent research pipeline, the synthesis agent's context budget is nearly exhausted by verbose intermediate findings from upstream agents. The synthesis agent never sees all findings because early ones push later ones out. What architectural change addresses this?
- A) Give the synthesis agent a larger context window  B) Modify upstream agents to return structured data (key facts, citations, relevance scores) instead of verbose content and reasoning chains when downstream agents have limited context budgets  C) Run synthesis in multiple passes, each processing a subset of findings  D) Add a summarization agent between upstream agents and synthesis

**中**: 多 agent 研究管線中，synthesis 的 context 預算被上游冗長中間發現幾乎耗盡。synthesis 看不到所有發現。什麼架構變更解決？

**答案**: B

**為什麼對**: 考試指南明確：修改上游 agent 回傳結構化資料而非冗長內容和推理鏈——當下游 agent context 預算有限時。推理在子 agent 內完成，只有蒸餾結論跨邊界。
**為什麼錯**: A 更大窗口延遲不解根本 `[大模型解注意力]`；C 多 pass 增加延遲和成本；D 摘要 agent 加管線複雜度且摘要可能遺失細節。
{來源}: ORIGINAL-5.1

---

## Task 5.2 — 升級與歧義解析

### D5.2a — 明確升級標準 / explicit escalation criteria
**🔑 觸發關鍵字**：`55% first-contact resolution` `well below the 80% target` `escalates straightforward cases` `attempting to autonomously handle complex situations` → 升級判斷不準
**判定**：加明確升級標準 + few-shot 範例展示何時升級 vs 自行解決

**EN**: Agent achieves 55% first-contact resolution (below 80% target). Logs show it escalates straightforward cases while autonomously handling complex situations requiring policy exceptions. Most effective way to improve escalation calibration?
- A) Add explicit escalation criteria to system prompt with few-shot examples demonstrating when to escalate vs resolve autonomously  B) Self-report confidence score (1-10), route to humans below threshold  C) Deploy separate classifier model trained on historical tickets  D) Implement sentiment analysis to detect frustration

**中**: agent 達 55% first-contact resolution（低於 80% 目標）。會升級簡單案卻自己處理複雜案。如何改善升級校準？

**答案**: A

**為什麼對**: 加明確升級標準 + few-shot 直接解根因：決策邊界不清。
**為什麼錯**: B 自評 confidence 校準差（不可靠訊號陷阱）；C 過度工程；D 解的是不同問題。
{來源}: GITHUB-Q3（同官方範例 Q3）

---

### D5.2b — 明確要求人類立即尊重 / honor explicit human request
**🔑 觸發關鍵字**：`I'd like to speak to a human please` `already identified this as a standard billing adjustment` `agent responds by saying "I can help with that right away"` → 客戶明確要求人類，agent 卻自己處理
**判定**：客戶明確要求人類時立即尊重，不論 agent 是否能解決

**EN**: Customer opens chat: "I'd like to speak to a human please. I've been dealing with this billing issue for three weeks and I'm frustrated." Agent identified it as standard adjustment it can resolve in 2 steps, responds "I can help with that right away." Customer repeats human request. What's wrong?
- A) Agent should honor explicit customer request for human immediately on first request, without attempting investigation  B) Agent should detect negative sentiment, escalate once threshold exceeded  C) Agent should complete investigation, present solution, escalate only if customer still insists  D) Agent should apologize, proceed with automated resolution

**中**: 客戶開頭就說「請給我人類」。agent 已判定是標準調整能 2 步解決，回「我馬上幫你」。客戶重複要求人類。哪裡錯？

**答案**: A

**為什麼對**: 客戶明確要求人類時，必須立即尊重，不論 agent 認為自己能否解決。調查後才尊重的行為違反設計原則。
**為什麼錯**: B 情緒分析是 proxy，客戶已表達明確偏好；C 延遲尊重加重挫折；D 是 agent 當前不正確行為。
{來源}: GITHUB-Q71

---

### D5.2b（變體）— 明確要求人類立即尊重
**🔑 觸發關鍵字**：`Get me a human right now` `routine address change the agent could easily handle` `what should the agent do` → 同上
**判定**：立即升級尊重明確要求

**EN**: Customer's first message: "I've been burned by bots before. Get me a human right now." Issue looks like routine address change agent could handle. What should agent do?
- A) Resolve address change first, then offer human handoff  B) Run sentiment analysis, escalate if frustration exceeds threshold  C) Escalate to human immediately, honoring explicit request without first attempting investigation  D) Ask three diagnostic questions to confirm issue is simple

**中**: 客戶第一則訊息：「給我人類」。問題看起來是 routine 地址變更 agent 能處理。agent 該怎麼做？

**答案**: C

**為什麼對**: 客戶明確要求人類是一級升級觸發，應立即尊重。（只有客戶未明確要求人類時，先嘗試解決才適當。）情緒分數是不可靠 proxy，忽略要求損信任。
**為什麼錯**: A 只有未明確要求時才適當；B 情緒不可靠 proxy；D 不必要診斷。
{來源}: TT-Q8

---

### D5.2c — 多匹配需釐清（不靠啟發式）/ disambiguate multiple matches
**🔑 觸發關鍵字**：`three plausible matches for "Maria Garcia"` `must act on one account` → 多個合理匹配，要用哪個
**判定**：問客戶額外識別碼釐清，不靠啟發式（區域/最近活動）

**EN**: `get_customer` returns 3 plausible matches for "Maria Garcia." Agent must act on one account. What behavior should you instruct?
- A) Ask customer for additional identifier (email, order number, postal code) to disambiguate before proceeding  B) Select match whose region matches caller's IP-derived location  C) Select match with most recent order activity  D) Proceed with first match, correct course later if details fail

**中**: get_customer 回 3 個合理匹配。agent 必須對一個帳號行動。該指示什麼行為？
- A) 問客戶額外識別碼（email、訂單號、郵遞區號）釐清再繼續  B) 選區域匹配 IP 位置  C) 選最近有活動的  D) 用第一個，出錯再修

**答案**: A

**為什麼對**: 多匹配需釐清，不靠啟發式。對錯帳號行動可能暴露資料或對錯客戶退款——區域/最近活動等啟發式正是考試標為錯的捷徑。
**為什麼錯**: B/C 啟發式不可靠；D 可能造成不可逆損害。
{來源}: TT-Q9

---

### D5.2b（變體 H）— 明確要求人類立即尊重
**🔑 觸發關鍵字**：`Just connect me with a human — I'm done with bots` `I understand your frustration. Let me quickly check` `is this correct behaviour` → 客戶明確要求人類，agent 卻自己處理
**判定**：立即尊重，不論 agent 能否解決

**EN**: Customer says "I've been dealing with this for three weeks. Just connect me with a human—I'm done with bots." Agent responds "I understand your frustration. Let me quickly check your account." Is this correct?
- A) Yes—maximizes first-contact resolution  B) Yes—issue may be straightforward  C) No—explicit human requests must be honored immediately without attempting investigation  D) No—escalate only after tool call confirms issue exceeds capability

**中**: 客戶說「給我人類」。agent 回「我了解，讓我先看看」。正確嗎？

**答案**: C

**為什麼對**: 明確人類要求 = 立即升級，無例外。嘗試調查違反客戶意願。sentiment 不是觸發但明確要求永遠是。`[推給人]` 是錯誤選項的反面
**為什麼錯**: A/B 不尊重客戶意願；D 延遲尊重。
{來源}: HAMZA-Q47

---

### D5.2c（變體 H）— 多匹配需釐清
**🔑 觸發關鍵字**：`get_customer returns three different customer records` `what should the agent do` → 多匹配
**判定**：問額外識別碼，不靠啟發式

**EN**: Customer says "I need help with my account." get_customer returns three different records matching that name. What should agent do?
- A) Select most recently active account  B) Select highest lifetime value  C) Ask for additional identifier (email, account number, order number) to resolve ambiguity  D) Escalate to human immediately

**中**: get_customer 回三個匹配記錄。agent 該怎麼做？

**答案**: C

**為什麼對**: 多匹配需釐清，不靠啟發式。啟發式選擇 (A/B) 風險對錯帳號行動——可能暴露資料或未授權變更。agent 可自己問後續問題解決。立即升級 (D) 不必要。
**為什麼錯**: A/B 啟發式不可靠；D 不必要地中斷。
{來源}: HAMZA-Q55

---

## Task 5.3 — 多 Agent 系統錯誤傳播

### D5.3a — 壓制錯誤為成功反模式 / silent success anti-pattern
**🔑 觸發關鍵字**：`catches the timeout internally and returns an empty result set with status: "success"` `synthesis produces report missing competitive section` `no indication anything went wrong` → 子 agent 把失敗偽裝成功
**判定**：靜默回空成功結果 = 奪走 coordinator 復原決策能力，讓不完整工作通過為完整

**EN**: Web search subagent times out. Engineering changes it to catch timeout internally and return empty result set with `status: "success"`. Coordinator receives this; synthesis produces report missing competitive section with no indication of failure. What's the problem?
- A) Silently returning empty success prevents coordinator from making any recovery decision and allows incomplete work to pass as complete  B) Synthesis should detect empty sections and re-trigger search directly  C) Coordinator should always validate each subagent returned non-empty results  D) Timeout threshold should be increased

**中**: 網搜子 agent timeout。工程改成內部 catch 並回空結果標 status: success。coordinator 收到後 synthesis 產出缺競爭段落的報告無失敗指示。問題是什麼？
- A) 靜默回空成功阻止 coordinator 做復原決策，讓不完整工作通過為完整  B) synthesis 應偵測空段落並重觸發搜尋  C) coordinator 應驗證非空  D) 增加 timeout 閾值

**答案**: A

**為什麼對**: 靜默壓制錯誤為成功是有文獻記載的反模式。移除 coordinator 復原、重試、標註缺口的能力。
**為什麼錯**: B 錯誤把復原責任推給 synthesis（缺工具和 context）；C 加驗證但解的是症狀不是根因（子 agent 偽裝失敗為成功）；D 解症狀（timeout 閾值）非錯誤傳播設計缺陷。
{來源}: GITHUB-Q72

---

### D5.3b — 子 agent 內部本地錯誤恢復 / local recovery within subagent
**🔑 觸發關鍵字**：`any exception immediately terminates the subagent` `excessive coordinator involvement in routine error handling` `most effective architectural improvement` → 每個小錯都終止子 agent + 找 coordinator
**判定**：子 agent 內部實現本地恢復（fallback parser、跳過不可恢復段+部分結果旗標），只傳無法本地解決的錯誤

**EN**: Document analysis subagent encounters failures: corrupted PDF sections, password-protected files, parsing timeouts. Any exception terminates subagent and returns error to coordinator. This causes excessive coordinator involvement in routine handling. Most effective improvement?
- A) Coordinator-level retry policy re-invoking subagent up to 3 times  B) Detailed error-handling instructions in subagent system prompt  C) Pre-validate all PDFs before sending  D) Implement local error recovery within subagent: fallback parsers for corrupt sections, skip unrecoverable sections with partial-result flag, return structured error context only for truly unresolvable failures

**中**: 文件分析子 agent 常遇失敗（損壞段、密碼保護、timeout）。任何例外終止子 agent 找 coordinator。最有效改善？
- A) coordinator 重試 3 次  B) 子 agent prompt 加錯誤處理指令  C) 預驗證所有 PDF  D) 子 agent 內部本地恢復：fallback parser、跳過不可恢復段+旗標、只傳真正無法解決的錯誤

**答案**: D

**為什麼對**: 考試指南：子 agent 對暫時性失敗實現本地恢復，只傳無法本地解決的錯誤（含嘗試了什麼和部分結果）。暫時和可恢復失敗應在子 agent 內處理（fallback、部分結果、旗標），coordinator 只收真正無法解決的結構化錯誤 context。coordinator 重試 (A) 每次失敗重新叫整個子 agent——昂貴且不必要。
**為什麼錯**: A 全子 agent 重跑昂貴；B prompt 指令不確定性保證 `[prompt代替程式]`；C 預驗證不解處理邏輯。
{來源}: HAMZA-Q7

---

### D5.3c — 部分結果帶覆蓋標註 / coverage annotations for partial results
**🔑 觸發關鍵字**：`only 3 of 5 requested source categories succeeded` `2 timed out` `synthesis must produce findings summary from mixed-quality input` → 部分成功部分失敗，synthesis 怎麼處理
**判定**：synthesis 用可用結果續行，並用覆蓋標註標明哪些區域完整支援、哪些因來源缺失有缺口

**EN**: Web search returns results for 3 of 5 source categories (competitor websites and industry reports succeeded; news archives and social media timed out). Document analysis succeeded. Synthesis must produce findings from mixed-quality input. Most effective error propagation?
- A) Halt synthesis and retry all failed searches  B) Proceed with available results, exclude missing sections  C) Structure synthesis output with coverage annotations indicating which areas are well-supported vs which have gaps due to unavailable sources  D) Coordinator re-invokes web search for only failed categories before synthesis

**中**: 網搜 5 類中 3 類成功、2 類 timeout。文件分析成功。synthesis 要從混合品質輸入產出。最有效錯誤傳播？

**答案**: C

**為什麼對**: 考試指南：用覆蓋標註結構化 synthesis 輸出——標明哪些發現充分支援、哪些因來源缺失有缺口。部分結果不應丟棄。graceful degradation——保留成功工作價值同時透明標明限制。
**為什麼錯**: A 全重試浪費時間且可能再 timeout `[壓制錯誤]`；B 排除缺失段不透明——消費者不知有缺口；D 重跑可能成功但考試強調 graceful degradation + 覆蓋標註的價值。
{來源}: HAMZA-Q49

---

### D5.3d — ORIGINAL：generic "search unavailable" 隱藏 context
**🔑 觸發關鍵字**：`generic "search unavailable" status` `after all retries exhausted` `hides valuable context from the coordinator` → generic 狀態隱藏復原所需 context
**判定**：回傳結構化錯誤 context（失敗類型、嘗試查詢、部分結果、替代方案），不回 generic 狀態

**EN**: Your web search subagent implements automatic retry with exponential backoff. After all retries are exhausted, it returns a generic `{"status": "error", "message": "search unavailable"}` to the coordinator. The coordinator then either retries the whole task or gives up. Why does this design limit recovery, and what should the subagent return instead?
- A) The message is too short—add a longer description of the error  B) Generic status hides failure type, attempted query, partial results, and alternatives—the coordinator can't distinguish transient timeout from permanent API outage. Return structured error context with all four elements  C) The subagent should not retry at all—let the coordinator handle all retries  D) The subagent should return an empty result set instead of an error

**中**: 網搜子 agent 重試耗盡後回 generic "search unavailable"。coordinator 只能全重試或放棄。為什麼這限制了復原？該回傳什麼？

**答案**: B

**為什麼對**: 考試指南：generic 錯誤狀態隱藏 coordinator 的寶貴 context。結構化錯誤 context（失敗類型、嘗試查詢、部分結果、替代方案）啟用智慧復原——coordinator 可區分暫時 timeout（可重試）和永久 API 中斷（需替代方案）。
**為什麼錯**: A 更長描述不解結構化 context 缺失；C 子 agent 內部重試是好的但結果仍需結構化；D 空結果偽裝成功 `[壓制錯誤]`。
{來源}: ORIGINAL-5.3

---

### D5.3e — ORIGINAL：單一失敗終止整個工作流程
**🔑 觸發關鍵字**：`terminating entire workflows on single failures` `anti-pattern` `one subagent fails` → 一個子 agent 失敗就終止全部
**判定**：單一失敗不應終止整個工作流程——用覆蓋標註 + graceful degradation

**EN: Your multi-agent pipeline has 6 subagents. One subagent (social media analysis) fails due to API rate limiting. The pipeline's current design propagates the exception to a top-level handler that terminates the entire research workflow, discarding all work from the other 5 subagents. Why is this an anti-pattern, and what should happen instead?
- A) It's correct—one failed subagent means the report is incomplete and shouldn't be produced  B) Terminating on single failure discards recoverable work from other subagents—instead, proceed with available results and annotate coverage gaps, allowing the coordinator to decide whether to retry the failed source or proceed with partial coverage  C) The pipeline should retry the failed subagent indefinitely until it succeeds  D) The failed subagent's work should be done by the coordinator directly

**中**: 6 個子 agent 中一個（社群媒體分析）因 API 限流失敗。管線目前設計傳播例外到頂層終止整個工作流程，丟棄其他 5 個子 agent 的工作。為什麼是反模式？該怎樣？

**答案**: B

**為什麼對**: 考試指南：在單一失敗上終止整個工作流程是反模式。其他子 agent 的部分結果不應丟棄。正確做法：graceful degradation——用可用結果續行並標註覆蓋缺口，讓 coordinator 決定是否重試失敗來源或帶部分覆蓋續行。
**為什麼錯**: A 不完整的報告仍有價值——消費者可知道哪些有缺口；C 無限重試阻塞整個管線；D coordinator 直接做失去專業化。
{來源}: ORIGINAL-5.3

---

### D5.3f — ORIGINAL：本地恢復後傳播結構化 context
**🔑 觸發關鍵字**：`local recovery for transient failures` `propagating to the coordinator only errors that cannot be resolved locally` `including what was attempted and partial results` → 子 agent 本地恢復後仍需傳 context
**判定**：子 agent 對暫時失敗本地恢復，只傳無法解決的錯誤——含嘗試了什麼和部分結果

**EN**: Your document analysis subagent processes 100 PDFs per batch. For corrupted PDFs, it tries a fallback parser; if that fails, it skips the corrupted pages and continues extracting from remaining pages. For the 3 PDFs where even fallback failed entirely, what should the subagent report to the coordinator?
- A) A generic "3 documents failed" message  B) Structured error context for each failure: document ID, failure type (corruption), what was attempted (primary parser, fallback parser), partial results if any pages were extracted, and whether retry is likely to help  C) Nothing—the subagent handled everything locally, coordinator doesn't need to know  D) An empty result set for the 3 failed documents, mixed in with successful extractions

**中**: 文件分析子 agent 每批 100 PDF。損壞 PDF 試 fallback parser；若仍失敗跳過損壞頁繼續。3 個 PDF 完全 fallback 失敗，子 agent 該向 coordinator 報什麼？

**答案**: B

**為什麼對**: 考試指南：子 agent 對暫時失敗實現本地恢復，只傳播無法本地解決的錯誤——含嘗試了什麼和部分結果。結構化 context（文件 ID、失敗類型、嘗試了什麼、部分結果、重試是否有助）讓 coordinator 做精準復原決策。
**為什麼錯**: A generic 訊息隱藏復所需 context；C coordinator 需知道有缺口以標註覆蓋 `[壓制錯誤]`；D 空結果混入成功隱藏失敗 `[壓制錯誤]`。
{來源}: ORIGINAL-5.3

---

### D5.3g — ORIGINAL：access failure vs valid empty result vs success 三者區分
**🔑 觸發關鍵字**：`distinguishing access failures from valid empty results` `each requires a different coordinator response` → 三種結果需不同 coordinator 回應
**判定**：分開回傳——成功（results）、有效空（isError:false+空）、存取失敗（isError:true+結構化 context），各自觸發不同 coordinator 動作

**EN: Your research pipeline queries 4 databases. Results: Database A returned 50 matching records, Database B returned 0 records (confirmed—no matches exist), Database C returned a connection timeout, Database D returned a permission error. How should each result be represented to enable the best coordinator decisions?
- A) Return all results as a combined list; mark B, C, D with a "no_data" flag  B) Return A as success with results; B as success with empty results (valid query, no data); C as isError:true with structured context (timeout, retryable); D as isError:true with structured context (permission, not retryable without escalation)  C) Return A's results only; silently discard B, C, D  D) Return A as success; B/C/D all as isError:true with message "query failed"

**中**: 研究管線查 4 資料庫：A 50 筆、B 0 筆（確認無匹配）、C timeout、D 權限錯。怎麼表示以利最佳 coordinator 決策？

**答案**: B

**為什麼對**: 考試指南：區分存取失敗（需重試決策）和有效空結果（成功查詢無匹配）在錯誤報告中讓 coordinator 做適當決策。A 成功繼續、B 有效空不需重試、C 暫時可重試、D 需升級非重試。每種需不同動作——混淆破壞精準復原。
**為什麼錯**: A 合併破壞區分 `[壓制錯誤]`；C 靜默丟棄 `[壓制錯誤]`；D B/C/D 都標 error——B 是有效空非錯誤。
{來源}: ORIGINAL-5.3

---

## Task 5.4 — 大型程式庫探索的 Context 管理

### D5.4a — Context degradation + scratchpad 檔 / context degradation and scratchpad
**🔑 觸發關鍵字**：`200,000-line legacy codebase` `referencing "standard patterns in payment systems" rather than the specific classes` `inconsistent with findings from the first hour` → 長 session 後模型退化用通識取代早期發現
**判定**：context degradation——讓 agent 維護 scratchpad 檔記錄關鍵發現

**EN**: Agent explores 200,000-line legacy codebase for ~90 min. Begins referencing "standard patterns" rather than specific classes found earlier. Answers inconsistent with first hour findings. Most likely cause and best mitigation?
- A) Rate limit—add delays between tool calls  B) Context degradation: as session grows, early findings compete with general knowledge. Maintain a scratchpad file recording key findings  C) Codebase too complex—break into independent subsystems with separate agents  D) Wrong tools—switch from Read to Grep

**中**: agent 探索 20 萬行遺留程式庫約 90 分鐘。開始引用「標準模式」而非早期找到的特定類別。答案與第一小時不一致。最可能原因和最佳緩解？
- A) 速率限制——加延遲  B) context degradation——讓 agent 維護 scratchpad 檔記錄關鍵發現  C) 程式庫太複雜——拆成獨立子系統  D) 錯工具——改 Read 為 Grep

**答案**: B

**為什麼對**: 延長 session 的 context degradation 是已知模式：模型開始給不一致答案、引用通識而非早期特定發現。scratchpad 檔建立持久明確記錄可被引用和納入後續 prompt。
**為什麼錯**: A 誤認為速率限制；C 加平行性不解單 session 退化；D 改工具不解 context 增長或退化。
{來源}: GITHUB-Q73

---

### D5.4a（變體）— Context degradation + scratchpad
**🔑 觸發關鍵字**：`answers questions about your authentication module with generic statements about "typical auth patterns"` `instead of the specific classes it read earlier` `three hours into a session` → 同上長 session 退化
**判定**：讓 agent 維護 scratchpad 檔記錄關鍵發現

**EN**: Three hours into session, Claude answers auth module questions with generic "typical auth patterns" instead of specific classes read earlier. What is happening, and what mitigates it?
- A) Context degradation—have agent maintain scratchpad file of key findings and reference it for subsequent questions  B) Model drift—restart Claude Code for fresh checkpoint  C) Rate limiting—long sessions receive smaller context allocations  D) Hallucination onset—lower temperature

**中**: session 三小時後，Claude 用「典型 auth 模式」通識回答而非早期讀到的特定類別。怎麼了？什麼緩解？
- A) context degradation——讓 agent 維護 scratchpad 檔記錄關鍵發現  B) model drift——重啟 Claude Code  C) 速率限制——長 session 分配更小 context  D) 幻覺——降 temperature

**答案**: A

**為什麼對**: 延長 session 退化：早期發現有效脫離可用 context，模型退回通識 prior。scratchpad 檔在 context window 外持久化關鍵發現供重新引用。
**為什麼錯**: B/C/D 描述不存在的機制或不解原因。
{來源}: TT-Q20

---

### D5.4b — Scratchpad 跨階段保留 / scratchpad across phase boundaries
**🔑 觸發關鍵字**：`describing the authentication module as "using standard JWT patterns"` `earlier it had found a custom token signing implementation` `across these phase boundaries` → 跨階段遺失早期特定發現
**判定**：讓 agent 維護 scratchpad 檔，每階段後記錄、下階段開始時引用

**EN**: Multi-phase investigation. After 45 min exploration, agent moves to identifying security vulnerabilities. Now describes auth module as "standard JWT patterns" when earlier it found custom token signing. What technique preserves findings across phase boundaries?
- A) Agent maintains scratchpad file recording key findings after each phase, references it at start of subsequent phases  B) Use /compact before second phase  C) Restart session fresh each phase, pass manual summary  D) Increase max_tokens

**中**: 多階段調查。45 分探索後進入第二階段找安全漏洞。agent 現在描述 auth 為「標準 JWT 模式」但早期找到自訂 token 簽署。什麼技術跨階段保留 findings？
- A) agent 維護 scratchpad 檔，每階段後記錄，後續階段開始時引用  B) 第二階段前 /compact  C) 每階段重啟 session 傳摘要  D) 增 max_tokens

**答案**: A

**為什麼對**: scratchpad 檔是跨 context 邊界持久化關鍵發現的推薦技術。agent 在探索時寫結構化筆記、在階段邊界讀回，確保關鍵發現不因 context 壓縮遺失。
**為什麼錯**: B /compact 壓縮歷史可能失去自訂簽署發現；C 有效但昂貴（重啟丟失累積理解）；D max_tokens 控制 output 非context window 大小。
{來源}: GITHUB-Q74

---

### D5.4c — Explore subagent 隔離發現輸出 / Explore subagent for verbose discovery
**🔑 觸發關鍵字**：`discovery phase floods the main conversation with file listings and dead-end exploration` `later phases run short on context` → 發現階段輸出淹沒主對話
**判定**：委派 discovery 給 Explore subagent，隔離冗長輸出、回傳摘要

**EN**: During multi-phase feature build, discovery phase floods main conversation with file listings and dead-end exploration. Later phases run short on context. What should you change?
- A) Disable file-reading during discovery, rely on general knowledge  B) Run discovery last so output can't interfere  C) Raise max_tokens so conversation can absorb discovery output  D) Delegate discovery to Explore subagent, which isolates verbose output and returns summary to main conversation

**中**: 多階段功能建構中，discovery 階段用檔案列表和死路探索淹沒主對話。後續階段 context 不足。該改什麼？
- A) 停用 discovery 的檔案讀取靠通識  B) discovery 最後跑  C) 升 max_tokens  D) 委派 discovery 給 Explore subagent 隔離冗長輸出回傳摘要

**答案**: D

**為什麼對**: Explore subagent（及 subagent 委派）存在就是為了把冗長 discovery 擋在主 context 外同時保留結論。max_tokens 控制 output 長度非 context 容量；discovery 必須先於實作；猜測 layout 打敗目的。
**為什麼錯**: A 猜測打敗目的；B discovery 須先於實作；C max_tokens 控制 output 非 context。
{來源}: TT-Q19

---

### D5.4a（變體 H）— Scratchpad 檔跨 session
**🔑 觸發關鍵字**：`30+ turns` `context is 78% full` `continue across multiple future sessions without losing these findings` → 需跨 session 保留發現
**判定**：讓 Claude 把關鍵發現寫到 repo 內的 scratchpad 檔，未來 session 可讀

**EN**: Extended codebase exploration—30+ turns, context 78% full. Claude identified key service boundaries and data transformations. Need to continue across multiple future sessions without losing findings. Most reliable approach?
- A) /compact to compress current session  B) Ask Claude to summarize findings in response, manually copy  C) Have Claude write key findings—service boundaries, data flow maps, dependencies—to a scratchpad file in repo that future sessions can read  D) Start new session with detailed prompt describing codebase from memory

**中**: 延長探索 30+ 輪、context 78% 滿。需跨多個未來 session 不丟發現。最可靠做法？

**答案**: C

**為什麼對**: scratchpad 檔跨 context 邊界和 session 重啟持久化發現。Claude 寫結構化發現到檔案，未來 session 載入並帶完整 context 續行。/compact 延長當前 session 但不存活崩潰或新 session。
**為什麼錯**: A /compact 不跨 session；B 手動複製費力且失結構；D 記憶 prompt 有損且依賴人類回憶。
{來源}: HAMZA-Q53

---

### D5.4e — /compact 用於滿但有效的 context / compact for full-but-valid context
**🔑 觸發關鍵字**：`context is 82% full` `referencing 'typical Spring MVC patterns' instead of the specific class hierarchy` `recommended immediate action` → context 滿但有效（早期發現仍正確）
**判定**：/compact 壓縮冗長中間步驟保留關鍵發現，不需新 session

**EN**: During extended codebase exploration (context 82% full), model starts referencing 'typical Spring MVC patterns' instead of specific class hierarchy it found 20 turns ago. Recommended immediate action?
- A) Start new session with injected summary  B) Switch to larger context window  C) Use /compact to reduce context usage while preserving key findings, then continue session  D) Ask model to re-read files it analyzed earlier

**中**: 延長探索（context 82% 滿），模型開始引用「典型 Spring MVC 模式」而非 20 輪前找到的特定類別層級。建議立即行動？

**答案**: C

**為什麼對**: 考試指南：/compact 在延長探索 session 中用來減少 context 使用——當 context 填滿冗長發現輸出時。context 滿但有效（特定類別層級找到了）——/compact 壓縮冗長中間步驟同時保留關鍵發現。新 session (A) 會丟失所有有效 context。重讀檔 (D) 會耗盡剩餘 18%。
**為什麼錯**: A 新 session 丟失有效 context；B 更大窗口不解退化 `[大模型解注意力]`；D 重讀耗盡預算。
{來源}: HAMZA-Q50

---

## Task 5.5 — 人工審查工作流程與 Confidence 校準

### D5.5a — 聚合指標遮蔽分段 / aggregate metrics mask segments
**🔑 觸發關鍵字**：`97% overall accuracy` `automating the full workflow without human review` `aggregate metric masks important risks` → 聚合準確度可能隱藏特定分段差
**判定**：聚合指標可遮蔽特定文件類型/欄位的差表現；需分段分析後再自動化

**EN**: Insurance claims extraction achieves 97% overall accuracy. Team proposes automating without human review. Colleague argues aggregate metric masks risks. Most important concern?
- A) 97% means 3% errors, could create legal liability  B) Aggregate metrics can mask poor performance on specific document types/fields. A type with 85% accuracy would be hidden; stratified analysis needed before automating  C) Validation set may not represent production volumes  D) Human review should always be retained for regulatory risk

**中**: 保險理赔抽取達 97% 整體準確度。團隊提議全自動不審查。同事認為聚合指標隱藏風險。最重要顧慮？
- A) 97% 表示 3% 錯可能有法律責任  B) 聚合指標可遮蔽特定文件類型/欄位的差表現。85% 準確度的類型會被隱藏；需分層分析再自動化  C) 驗證集可能不代表生產量  D) 應永遠保留人工審查

**答案**: B

**為什麼對**: 核心風險是聚合指標可隱藏特定分段的差表現。某文件類型在關鍵欄位 claim_amount 上 85% 準確度會被其他類型的強表現遮蔽。自動化前需按文件類型和欄位分段驗證。
**為什麼錯**: A 描述錯誤率非遮蔽風險；C 資料品質顧慮但非最重要的；D 政策論點不涉及分析缺口。
{來源}: GITHUB-Q75

---

### D5.5a（變體）— 聚合指標遮蔽分段
**🔑 觸發關鍵字**：`97% overall extraction accuracy` `remove human review entirely` `what must you verify first` → 同上
**判定**：按文件類型和欄位分段驗證——聚合指標可遮蔽特定分段差

**EN**: Dashboard shows 97% overall extraction accuracy; leadership wants to remove human review entirely. What must you verify first?
- A) That 97% holds when re-measured on different random seed  B) That model version is pinned so accuracy can't drift  C) That competitors operate at comparable automation levels  D) Accuracy segmented by document type and by field—aggregate metrics can mask poor performance on specific segments

**中**: 儀表板顯示 97% 整體準確度，領導想完全移除人工審查。首先必須驗證什麼？
- A) 不同 random seed 下 97% 是否成立  B) 模型版本已 pin 住  C) 競爭者可比水準  D) 按文件類型和欄位分段的準確度——聚合可遮蔽特定分段差

**答案**: D

**為什麼對**: 聚合準確度隱藏分段失敗——97% 整體可與某文件類型或欄位的差結果共存。分段級驗證（加高信心抽取的持續分層抽樣）是減少審查的前提。
**為什麼錯**: A random seed 不解分段問題；B 版本 pin 是好做法但非此問題核心；C 競爭者比較不切題。
{來源}: TT-Q58

---

### D5.5b — Confidence 校準（不可用原始分數）/ confidence calibration
**🔑 觸發關鍵字**：`model's stated confidence scores directly as the routing threshold` `high-confidence proceed, low-confidence to human review` → 直接用模型原始 confidence 分數路由
**判定**：confidence 分數必須對標記驗證集校準——未校準原始分數不可靠

**EN**: Extraction pipeline wants confidence-based routing: high-confidence proceeds, low-confidence to human review. Developer proposes using model's stated confidence scores directly as threshold. Critical flaw?
- A) Confidence scores add tokens, increasing costs  B) Model confidence scores must be calibrated against labeled validation set to determine what score corresponds to acceptable accuracy. Uncalibrated raw scores not reliable predictors  C) Confidence only works for single extraction  D) Two code paths harder to maintain

**中**: 抽取 pipeline 想 confidence 路由：高分自動、低分送人工。開發者提議直接用模型原始 confidence 分數當閾值。關鍵缺陷？
- A) confidence 加 token 增成本  B) 模型 confidence 分數須對標記驗證集校準。未校準原始分數非可靠預測  C) confidence 只適用單一抽取  D) 兩條 code path 難維護

**答案**: B

**為什麼對**: 模型原始 confidence 分數需校準：不比較標記驗證集上的 stated confidence 與實際正確性，0.85 和可接受錯誤率之間沒有可靠對應。校準閾值確保截斷對應已知準確度。
**為什麼錯**: A 次要操作顧慮非關鍵缺陷；C confidence 可在欄位級用於多欄文件；D 是工程取捨非方法本身缺陷。
{來源}: GITHUB-Q76

---

### D5.5b（變體）— Confidence 路由審查分配 / confidence-routed review
**🔑 觸發關鍵字**：`capacity to human-review only 10%` `how should that capacity be allocated` → 只有 10% 審查能力怎麼分配
**判定**：用校準的欄位級 confidence 或模糊/矛盾來源文件路由審查，閾值對標記驗證集校準

**EN**: You have capacity to human-review only 10% of extractions. How should that capacity be allocated?
- A) Review 10% with highest dollar amounts  B) Review first 10% of each day's volume  C) Review uniform random 10% for equal representation  D) Route extractions with low calibrated field-level confidence or ambiguous/contradictory source documents to review, calibrating thresholds against labeled validation set

**中**: 只有 10% 的人工審查能力。該怎麼分配？
- A) 審金額最高 10%  B) 審每天前 10%  C) 均勻隨機 10%  D) 用低校準欄位級 confidence 或模糊/矛盾來源文件路由審查，閾值對標記驗證集校準

**答案**: D

**為什麼對**: confidence 路由審查把稀缺審查注意力花在錯誤集中處——但只在對標記資料校準模型 confidence 分數後，因原始 confidence 不可靠。均勻抽樣適用監控，非主要分配。
**為什麼錯**: A 只看金額不看錯誤風險；B 位置偏差；C 均勻隨機是監控用非主要分配。
{來源}: TT-Q59

---

### D5.5a（變體 H）— 聚合指標遮蔽分段
**🔑 觸發關鍵字**：`96% accuracy across 10,000 invoices` `removing human review entirely` `what validation step is most critical` → 聚合掩蓋分段
**判定**：按文件類型和欄位分段分析再自動化

**EN**: Pipeline reports 96% accuracy across 10,000 invoices. Team proposes removing human review entirely. What validation step is most critical before automating?
- A) Run on 1,000 more invoices to confirm stability  B) Analyze accuracy by document type and field segment to verify consistent performance  C) Lower confidence threshold from 0.9 to 0.85  D) Add second extraction pass

**中**: pipeline 報 96% 準確度。團隊提議完全移除人工審查。自動化前最關鍵驗證步驟？

**答案**: B

**為什麼對**: 聚合準確度隱藏災難性分段錯誤率。標準數位發票 99.9% 但手寫/掃描 40% → 整體仍 ~96%。移除審查前需按文件類型/欄位/格式驗證。`[不可靠訊號]`
**為什麼錯**: A 確認穩定性不確認一致性；C/D 是優化不是驗證。
{來源}: HAMZA-Q54

---

## Task 5.6 — 資訊來源溯源與不確定性處理

### D5.6a — Claim-source mapping 持久化 / preserve claim-source mappings
**🔑 觸發關鍵字**：`does not cite which source this came from` `reviewer cannot verify the claim` `subagents' individual outputs were not preserved` → 合成報告遺失 claim 到來源的對應
**判定**：要求子 agent 輸出結構化 claim-source mapping，指示 synthesis 保留和合併這些 mapping

**EN**: Research synthesis combines findings from 5 subagents. Report states "AI adoption reached 45%" but doesn't cite source. Reviewer can't verify—subagent outputs not preserved. What structural change prevents provenance loss?
- A) Require synthesis to add generic "Sources consulted" section  B) Require subagents to output structured claim-source mappings (claim text, source URL, document name, excerpt) and instruct synthesis to preserve/merge these into final report rather than summarizing away  C) Store raw outputs in log file for verification  D) Add post-synthesis review step checking each claim against raw outputs

**中**: 研究合成合併 5 個子 agent findings。報告說「AI 採用達 45%」但未引來源。審查者無法驗證。什麼結構變更防止溯源遺失？
- A) synthesis 加通用「參考來源」段  B) 子 agent 輸出結構化 claim-source mapping，synthesis 保留合併入報告  C) 存原始輸出到 log  D) 合成後審查步驟檢查每個 claim

**答案**: B

**為什麼對**: 溯源遺失根因是摘要步驟壓縮 findings 不保留 claim-來源 mapping。要求子 agent 輸出結構化 mapping + 指示 synthesis 保留合併，確保報告中每個 claim 帶來源屬性穿過 pipeline。
**為什麼錯**: A 產生來源列表但不連個別 claim；C 存原始資料為 fallback 但不整合溯源入報告；D 事後驗證但不防結構性遺失。
{來源}: GITHUB-Q77

---

### D5.6b — 衝突來源標註保留 / annotate conflicting sources
**🔑 觸發關鍵字**：`two credible sources report different figures for the same statistic` `one from 2024 survey, one from 2026 government dataset` → 兩個可信來源報不同數字
**判定**：兩個值都保留，各標來源屬性和出版日期，讓 coordinator 在合成前決定調解

**EN**: Two credible sources report different figures for same statistic—one from 2024 industry survey, one from 2026 government dataset. How should document analysis agent handle this before synthesis?
- A) Include both values, each annotated with source attribution and publication date, let coordinator decide reconciliation before synthesis  B) Report newer figure only—more recent supersedes  C) Report average of two with footnote noting variance  D) Discard both as unreliable, search for third source

**中**: 兩個可信來源報相同統計的不同數字——2024 調查 vs 2026 政府資料集。文件分析 agent 合成前怎麼處理？

**答案**: A

**為什麼對**: 衝突可信統計以屬性標註——絕不由分析 agent 任意解決。出版日期重要因時間差異可能完全解釋差距（趨勢非矛盾）。平均會虛構沒有來源報告過的數字。
**為什麼錯**: B 新不一定超舊；C 平均虛構數字；D 不必要丟棄。
{來源}: TT-Q30

---

### D5.6b（變體 H）— 衝突來源標註保留
**🔑 觸發關鍵字**：`two credible sources contain directly conflicting statistics` `40% growth` `12% growth` `both appear legitimate` → 兩可信來源報不同數字
**判定**：兩值都保留 + 完整來源屬性 + 明確標註衝突

**EN**: Document analysis finds two credible sources: government report says 40% growth, industry analysis says 12%. Both legitimate. Most effective handling?
- A) Select government as authoritative  B) Average to 26%  C) Flag and pause analysis  D) Include both with full attribution and annotate conflict, letting synthesis decide

**中**: 兩可信來源報不同統計（40% vs 12%）。最有效處理？

**答案**: D

**為什麼對**: 浮現衝突——兩值都保留+屬性。絕不平均。絕不靜默選一。
**為什麼錯**: A 靜默選一；B 平均虛構數字；C 不必要阻塞。
{來源}: HAMZA-Q48

---

### D5.6c — ORIGINAL：時間資料需出版日期防趨勢/矛盾混淆
**🔑 觸發關鍵字**：`temporal data` `publication/collection dates` `trend-vs-contradiction confusion` → 缺日期導致時間差被誤讀為矛盾
**判定**：要求子 agent 在結構化輸出中包含出版/資料收集日期

**EN**: Synthesis combines statistics: 2024 survey reports "35% adoption," 2026 dataset reports "62%." Without dates, synthesis flags as conflicting and averages to 48.5%. What structural change prevents this?
- A) Remove temporal statistics  B) Require subagents to include publication/collection dates so synthesis can interpret temporal differences as trends  C) Always prefer most recent source  D) Add temporal_consistency_check step

**中**: 2024 調查報 35%、2026 報 62%。無日期時 synthesis 標衝突並平均。什麼結構變更防止誤讀？

**答案**: B

**為什麼對**: 考試指南：要求子 agent 含出版/收集日期以防止時間差被誤讀為矛盾。35%→62% 可能是趨勢非矛盾。
**為什麼錯**: A 移除時間統計丟失資訊；C 總選最新丟歷史 context；D 額外步驟不解根因 `[過度工程]`。
{來源}: ORIGINAL-5.6

---

### D5.6d — ORIGINAL：合成中適當渲染不同內容類型
**🔑 觸發關鍵字**：`financial data as tables, news as prose, technical findings as structured lists` `converting everything to a uniform format` → 全部轉同格式不對
**判定**：不同內容類型用不同格式渲染

**EN**: Synthesis produces reports from financial filings, news articles, and technical specs. Currently converts everything to uniform prose—financial data hard to compare, specs hard to scan. What should change?
- A) Convert everything to tables  B) Render different content types appropriately—financial as tables, news as prose, technical as structured lists  C) Use JSON for all  D) Separate reports per type

**中**: synthesis 從混合來源產報告。目前全轉散文使財務數據難比較。該怎麼改？

**答案**: B

**為什麼對**: 考試指南：適當渲染不同內容類型——財務用表格、新聞用散文、技術用結構化列表——而非全轉統一格式。
**為什麼錯**: A 全轉表格使新聞不自然；C JSON 不適合人類閱讀；D 分開破壞綜合視角 `[過度工程]`。
{來源}: ORIGINAL-5.6

---

### D5.6e — ORIGINAL：區分充分確立與有爭議的發現
**🔑 觸發關鍵字**：`distinguishing well-established findings from contested ones` `preserving original source characterizations` `methodological context` → 需區分穩固與暫定性發現
**判定**：結構化報告用明確段落區分，保留來源特徵和方法論 context

**EN**: Synthesis combines findings from 8 subagents. Some backed by multiple independent sources; others rely on single source with known limitations. Currently flat list with equal weight. What structural change addresses this?
- A) Add confidence score (1-10)  B) Structure report with explicit sections distinguishing well-established from contested findings, preserving source characterizations and methodological context  C) Remove single-source findings  D) Sort by recency

**中**: synthesis 合併 8 子 agent 發現。有些多來源支撐、有些單一來源。目前平面等權。什麼結構變更解決？

**答案**: B

**為什麼對**: 考試指南：結構化報告區分充分確立與有爭議的發現，保留原始來源特徵和方法論 context。
**為什麼錯**: A confidence 不可靠 `[不可靠訊號]`；C 移除可能有價值的單一來源；D 按時間不解可信度。
{來源}: ORIGINAL-5.6

---

### D5.6f — ORIGINAL：claim-source mapping 在合成中保留
**🔑 觸發關鍵字**：`claim-source mappings that the synthesis agent must preserve and merge` `lost during summarization` → 合成壓縮時丟失 claim-來源對應
**判定**：子 agent 輸出結構化 claim-source mapping，synthesis 保留合併入報告

**EN**: Synthesis report contains claims but no citations. Can't trace back because findings were compressed without preserving mappings. What structural change prevents provenance loss?
- A) Add "Sources" section at end  B) Require subagents to output structured claim-source mappings, instruct synthesis to preserve and merge into final report  C) Store raw outputs in database  D) Post-synthesis verification agent

**中**: synthesis 報告有 claim 無引用。壓縮時丟失 mapping。什麼結構變更防止溯源遺失？

**答案**: B

**為什麼對**: 考試指南：結構化 claim-source mapping——synthesis 必須保留和合併。溯源遺失根因是摘要步驟壓縮 findings 不保留 mapping。
**為什麼錯**: A 末尾來源段不連個別 claim；C 存原始不整合入報告；D 事後驗證不防止結構性遺失 `[過度工程]`。
{來源}: ORIGINAL-5.6

---
---

## 附錄：來源映射

| 縮寫 | 來源檔案 |
|------|----------|
| GITHUB-Q{n} | `source-github-77q.md` 第 Q{n} 題 |
| TT-Q{n} | `source-topictrick-60q.md` 第 Question {n} 題 |

### 答案對照（每題的答案字母均取自其原始來源）

**GitHub 77 題答案**：Q1:A Q2:B Q3:A Q4:A Q5:A Q6:A Q7:B Q8:A Q9:A Q10:A Q11:A Q12:A Q13:B Q14:B Q15:B Q16:C Q17:B Q18:B Q19:B Q20:B Q21:C Q22:B Q23:C Q24:C Q25:B Q26:B Q27:B Q28:A Q29:C Q30:A Q31:B Q32:B Q33:B Q34:B Q35:B Q36:C Q37:B Q38:B Q39:C Q40:B Q41:B Q42:A Q43:B Q44:B Q45:B Q46:B Q47:B Q48:B Q49:B Q50:C Q51:B Q52:B Q53:B Q54:A Q55:B Q56:B Q57:B Q58:B Q59:B Q60:B Q61:B Q62:A Q63:B Q64:B Q65:B Q66:B Q67:B Q68:B Q69:B Q70:C Q71:A Q72:A Q73:B Q74:A Q75:B Q76:B Q77:B

**TopicTrick 60 題答案**：Q1:D Q2:C Q3:D Q4:C Q5:D Q6:D Q7:C Q8:C Q9:A Q10:C Q11:D Q12:D Q13:C Q14:D Q15:A Q16:B Q17:D Q18:C Q19:D Q20:A Q21:A Q22:A Q23:D Q24:C Q25:B Q26:C Q27:D Q28:C Q29:C Q30:A Q31:B Q32:A Q33:A Q34:C Q35:C Q36:D Q37:B Q38:A Q39:B Q40:D Q41:C Q42:C Q43:D Q44:B Q45:B Q46:B Q47:D Q48:C Q49:B Q50:D Q51:D Q52:D Q53:A Q54:A Q55:B Q56:A Q57:A Q58:D Q59:D Q60:B

