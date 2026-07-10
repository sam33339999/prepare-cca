# CCA-F 關鍵字閃卡（最後一週速掃版）

> **用法**：遮住 `→` 右側，只看英文關鍵字，立刻在腦中唸出判定方向，再翻開確認。每天掃 2-3 輪，考試時看到關鍵字直覺反射。
> 137 題濃縮為 ~75 張唯一概念卡，重複曝光同一模式的不同問法。

---

## 九大陷阱一句話

1. **prompt 代替程式** — 要確定性保證（金錢/合規）就上程式，prompt 只是機率服從
2. **過度工程** — 根因解還沒試就上 routing/classifier/separate model
3. **錯怪下游** — 看 logs，問題在指派端不是執行端
4. **壓制錯誤** — 偽裝成功（return empty as success）= 奪走復原能力
5. **不可靠訊號** — 自評 confidence / sentiment / 自然語言短語都不靠譜
6. **違反最小權限** — 只給角色所需的 4-5 個工具
7. **大模型解注意力** — context window 大 ≠ 注意力品質好
8. **虛構功能** — `CLAUDE_HEADLESS` / `--batch` / `config.json commands` 不存在
9. **推給人** — 能力範圍內卻 escalate / 要客戶重提，損 first-contact resolution

---
---

# Domain 1: Agentic Architecture & Orchestration（27%）

## Task 1.1 — Agentic Loop（5 題濃縮）
- `stop_reason` `loop termination` `I have completed` `response contains any assistant text` → 用 `stop_reason`（`tool_use` 續行 / `end_turn` 停），絕不用自然語言短語 [不可靠訊號]
- `iteration cap` `15 tool calls` `investigation incomplete` → 迭代上限只是安全護欄，不是主要終止機制；`end_turn` 才是權威
- `store in separate database` `provide only a summary` `degrade performance` → 工具結果必須留在對話歷史，摘要會遺漏模型推理所需的細節

## Task 1.2 — Coordinator-Subagent（8 題濃縮）
- `each subagent completes successfully` `final reports cover only` `coordinator logs show` `created subtasks` → 看 logs，問題在 coordinator 分解太窄，不是下游 agent [錯怪下游]
- `always routes every query through all four subagents` `45 seconds` → coordinator 依查詢複雜度動態選子 agent，不全跑
- `subagent covered only three of five` `get the remaining two` → 重新指派只做未完成部分，附已完成結果為 context
- `scripts each subagent's work step-by-step` `follow the script even when it doesn't fit` → 給研究目標和品質準則，不寫死步驟
- `investigating the same subtopics` `significant overlap` `token usage doubled` → coordinator 分解時分配不同子主題/來源類型給各 agent
- `send its output directly instead of routing through coordinator` `main advantage of keeping coordinator as central hub` → coordinator 提供集中可觀測性、一致錯誤處理、受控資訊流

## Task 1.3 — Subagent 調用與並行（6 題濃縮）
- `cannot invoke any subagents` `allowedTools` `["web_search", "read_document"]` → `Task` 工具必須明確在 coordinator 的 allowedTools 裡
- `without identifying which sources` `cannot produce properly cited reports` → 用結構化格式分離 claim 內容與 metadata（URL/日期/頁碼）
- `synthesizing from general knowledge` `"Synthesize the research findings"` → 子 agent 不繼承 coordinator 歷史，findings 必須明確傳入 prompt
- `three independent subtopics` `in parallel` `one per turn` `tripling wall-clock time` → 在單一 coordinator 回應中發出多個 Task 呼叫

## Task 1.4 — 多步驟強制與交接（9 題濃縮）
- `incorrect refunds` `unauthorized account closures` `compliance requires` `regulation requires` `skips get_customer` → 程式化強制（prerequisite gate / hook），排除 prompt 咐咐和 few-shot [prompt代替程式]
- `three issues in a single message` `sequentially` `3-4 minutes per request` → 拆成獨立調查項並行處理用共享 context，再統整回應
- `obvious gaps` `notice and fix before the report ships` → coordinator 驅動迭代精煉：評估缺口→重新指派精準查詢→重新合成
- `charged twice after a network timeout` `server processed the first request before timeout` `retry issued second charge` → 同時需錯誤分類（安全重試）+ 冪等鍵（防重複處理），缺一不可

## Task 1.5 — Agent SDK Hooks（7 題濃縮）
- `Unix timestamps` `ISO 8601` `numeric status codes` `heterogeneous formats` → 用 PostToolUse hook 攔截工具結果並正規化，在模型處理前
- `refunds above $500` `violated in 3%` `guarantee compliance` → hook 在執行前攔截保證合規，不是事後回滾 [prompt代替程式]
- `preserves the full raw output` `hitting context limits faster` → hook 只回格式化摘要，不同時保留原始輸出
- `redact credit-card` `block any payment over` `which hook type` → 擋動作用 outgoing-call 攔截（執行前），改結果用 PostToolUse（回應後），不可混用
- `nightly batch job` `scans logs` `assurance that no agent ever` → 稽核＝事後偵測，要「保證不發生」只能用攔截 hook 預防
- `hard-blocks` `human approval queue` `stopped entirely` → hook 要「擋＋導向替代流程（人工審核）」，不是只回 error
- `style preference` `TL;DR` `not a compliance rule` → 無損害後果的風格偏好用 prompt 即可，hook 留給需保證的業務規則 [過度工程]

## Task 1.6 — 任務分解策略（6 題濃縮）
- `same aspects` `security, style, performance` `clear defined criteria` `shortchange whichever comes last` → 固定多面向用 prompt chaining，每面向一個聚焦 pass
- `unknown scope` `root-cause a bug` `cannot be known in advance` → 開放調查用動態適應分解，先映射再依發現排優先
- `understand how payment processing flows` `unfamiliar 500-file codebase` → 增量追蹤：Grep 入口點再 Read 追 import 向外展開

## Task 1.7 — Session 狀態與 Fork（5 題濃縮）
- `--resume` `three core files modified overnight` `step away and return tomorrow` → --resume 恢復並明確告知哪些檔被改，讓 agent 針對重分析
- `prior tool results now describe code that no longer exists` `rewrote two modules` → stale 廣泛時開新 session，注入先前分析摘要 + 目前狀態
- `two divergent approaches` `same baseline` `fork_session` → 用 fork_session 從共享基準建立獨立分支探索
- `crashes hours in, losing everything` `resumable` → 每 agent 匯出結構化狀態，恢復時 coordinator 載入 manifest 注入 prompt

---
---

# Domain 2: Tool Design & MCP Integration（18%）

## Task 2.1 — 工具介面設計（9 題濃縮）
- `minimal descriptions` `accept similar identifier formats` `most effective first step` → 擴充工具描述（格式/範例/邊界/vs 相似工具），低成本高槓桿 [過度工程 for routing/merge]
- `passes free-text descriptions` `required ISO-8601` `description reads "Retrieves..."` → 工具描述加格式限制和範例輸入
- `overlapping names` `get_account_info` `fetch_account_details` `analyze_content` `analyze_document` → 重命名反映用途 + 重寫描述說明回傳什麼/查哪裡/何時用
- `keeps using built-in Grep` `"Searches code"` → 增強 MCP 工具描述讓它勝過內建工具
- `after expanding tool descriptions` `30% still route wrong` `what should you investigate next` → 審計 system prompt 中關鍵字敏感指令覆蓋了改善的描述

## Task 2.2 — 結構化錯誤回應（9 題濃縮）
- `times out` `failure information flows back` `intelligent recovery` → 回傳結構化錯誤 context（失敗類型/嘗試查詢/部分結果/替代方案） [壓制錯誤 for empty/terminate]
- `same error response for all failures` `"Operation failed"` → 結構化 metadata：errorCategory + isRetryable + 人類可讀說明
- `{"results": [], "status": "success"}` `API was actually down` `times out vs no orders` → 用 isError 區分存取失敗與真正空結果 [壓制錯誤]
- `isError: true` `Refund blocked` `retries three times` `fraud alert` → 業務封鎖加 `isRetryable: false` + 客戶說明 [壓制錯誤]

## Task 2.3 — 工具分配與 tool_choice（6 題濃縮）
- `2-3 round trips` `85% are simple fact-checks` `reduce overhead` → 只給常見情況所需的 scoped 工具（verify_fact），複雜仍走 coordinator [違反最小權限]
- `access to all 18 tools` `more tools provide more flexibility` → 限制每 agent 到角色相關 4-5 個工具 [違反最小權限]
- `guarantee the agent calls generate_summary` `not optionally` `every invocation` → `tool_choice: {"type":"tool","name":"..."}` 強制特定工具

## Task 2.4 — MCP Server 整合（6 題濃縮）
- `shared GitHub MCP server` `clones the repository` `avoid committing the actual token` → .mcp.json + 環境變數擴充（`${TOKEN}`），commit .mcp.json [虛構功能 for CLAUDE.md/config]
- `shared Jira` `experimental profiling server privately` → 共用放 .mcp.json + env var；個人放 ~/.claude.json
- `exploratory tool calls to discover what data sources` `documentation pages and schemas` → MCP resources 暴露內容目錄，連線時就看得到
- `custom MCP server` for GitHub `community` → 標準整合用現有社群 MCP server，自建留給獨特工作流程

## Task 2.5 — 內建工具選擇（5 題濃縮）
- `find every place` `called` `deprecated module` `across a large repository` → Grep 搜尋檔案內容
- `*.stories.tsx` `anywhere in the tree` `naming pattern` → Glob 匹配路徑模式（`**/*.stories.tsx`）
- `Match not unique` `found 3 occurrences` `nearly identical lines` → Read 找上下文使 old_string 唯一再重試 Edit，或 Read+Write 覆寫

---
---

# Domain 3: Claude Code Configuration & Workflows（20%）

## Task 3.1 — CLAUDE.md 階層（5 題濃縮）
- `~/.claude/CLAUDE.md` `new team member` `behaves differently` `ignores standards` → user-level 不版控不共享；團隊標準放 project-level CLAUDE.md
- `400 lines` `wrong conventions to wrong files` `difficult to maintain` → 拆到 `.claude/rules/` + YAML frontmatter glob path scoping
- `five packages` `bleed into sessions` `600 lines` → 每 package 自己 CLAUDE.md + 根 CLAUDE.md 用 @import 引共享規範
- `conventions in some sessions but not others` `wrong memory files loading` `fastest diagnostic` → 用 `/memory` 命令看當前 session 載入了哪些記憶檔

## Task 3.2 — Slash Commands 和 Skills（4 題濃縮）
- `clone or pull the repository` `every developer` `slash command` → project repo 的 `.claude/commands/` 版控共享 [虛構功能 for config.json]
- `hundreds of lines of intermediate output` `pollutes main conversation` `frontmatter` → `context: fork` 讓 skill 在隔離 sub-agent context 執行

## Task 3.3 — Path-Specific Rules（3 題濃縮）
- `spread throughout` `regardless of location` `**/*.test.tsx` `Button.test.tsx` → `.claude/rules/` + YAML frontmatter glob 跨目錄匹配
- `only in the infra/ directory` `.tf files` `without appearing elsewhere` → `.claude/rules/` + `paths: ["infra/**/*"]` 限特定目錄+檔案類型

## Task 3.4 — Plan Mode vs Direct（5 題濃縮）
- `monolithic into microservices` `dozens of files` `decisions about service boundaries` → plan mode 先探索再改 [過度工程 for direct-first]
- `single null-check` `clear fix` `well-scoped` → 直接執行，不需 plan mode
- `main conversation context is filling up` `verbose exploration` `preserve context` → Explore subagent 隔離冗長探索，回傳結構化摘要

## Task 3.5 — 迭代精煉（6 題濃縮）
- `partially correct but inconsistent` `prose instructions tried twice` `YYYY-MM-DD` `MM/DD/YYYY` → 給 2-3 個具體 input/output 範例
- `before any implementation` `surface security considerations` `team may not have anticipated` → interview pattern：叫 Claude 反問需求/限制/假設
- `three separate issues` `none of them interact` → 獨立問題序列逐一修，每個修完驗證再下一個
- `two logic bugs that interact` `independent style issues` → 互動的一起報給完整 context，獨立的序列修

## Task 3.6 — CI/CD 整合（7 題濃縮）
- `hangs indefinitely` `waiting for interactive input` `automated pipeline` → 加 `-p`（`--print`）非互動模式 [虛構功能]
- `duplicate existing coverage` `test trivial getters` `CLAUDE.md` → CLAUDE.md 文件化標準 + 既有測試在 context 避免重複
- `inline comments` `fragile regex parser` `format drifts between runs` → `--output-format json` + `--json-schema` 結構化輸出

---
---

# Domain 4: Prompt Engineering & Structured Output（20%）

## Task 4.1 — 明確標準（9 題濃縮）
- `false positives` `only report high-confidence findings` `no measurable effect` → 暫時停用噪音類別 + 定義明確分類標準（報什麼/跳過什麼） [不可靠訊號]
- `magic number` `every numeric literal` `HTTP status codes` → 定義明確標準：business logic 無說明才報，排除眾所周知的常數
- `inconsistent feedback` `sometimes flagging...sometimes not` `public API only` → 定義明確標準指定哪些函數需什麼細節
- `severity labels inconsistent` `critical one day, minor the next` → 明確嚴重性標準 + 每級具體程式碼範例
- `one category has very high false-positive rate` `dismiss all review output` `counterintuitive` → 暫時完全停用噪音類別恢復信任，再改善重啟
- `investigation time bottleneck` `must click into each finding` `stakeholders rejected filtering` → 每 finding 加內聯理由（違反規則+為何不可接受），不過濾

## Task 4.2 — Few-Shot（9 題濃縮）
- `vary widely in format` `some include paths, others vague` `consistent actionable format` → 2-4 個 few-shot 範例展示確切格式
- `misclassifies ambiguous clauses` `two or more categories` → 針對性 few-shot 展示模糊邊界案例的推理過程
- `tabular 94%` `prose-only 72%` → 針對弱格式加 few-shot 範例
- `false positives on acceptable patterns` `generalization` → few-shot 區分可接受/真正問題讓模型泛化判斷到新模式，不背白名單
- `token overhead` `high-frequency` `every request pays the cost` → 高頻工作流程中 few-shot token 成本被減少的重處理/人工審查抵消
- `inline citations vs bibliographies` `methodology sections vs embedded` `varied document structures` → few-shot 展示不同文件結構的正確提取

## Task 4.3 — Tool Use + JSON Schema（5 題濃縮）
- `JSON syntax errors` `missing commas` `truncated objects` `break downstream parser` → tool use + JSON schema 從 tool_use block 讀 [虛構功能 for --xml]
- `two extraction tools` `unknown type` `30% returns text` `never conversational reply` → `tool_choice: "any"` 保證呼叫某工具但不指定哪個
- `vendor_tax_id as required` `fills with plausible-looking fabricated values` → 欄位改 nullable/null 讓模型在資訊不存在時回 null

## Task 4.4 — 驗證重試回饋（8 題濃縮）
- `line items don't sum to total_amount` `semantic errors, not syntax` → 重試附上文件 + 失敗抽取 + 具體驗證錯誤讓模型自修正
- `detected_pattern` `false positive analysis` `schema change` → 加 detected_pattern 欄記錄觸發 finding 的程式碼構造
- `still extracts as null` `after 3 retry attempts` `what should you investigate` → 先查欄位是否在文件中——重試無法恢復不存在的資訊
- `pass schema validation` `line items don't sum` `what does this illustrate` → schema 保證形狀不保證真實——加 self-check 欄（calculated vs stated + conflict flag）
- `re-runs on the whole PR` `reposts the same comments` `burying new findings` → 前次 findings 放入 context，指示只報新的或仍末解決的

## Task 4.5 — Batch 處理（9 題濃縮）
- `blocking pre-merge check` `overnight report` `50% savings` `switching both to batch` → 只把不怕延遲的（過夜）換 batch，阻塞式留即時
- `50,000 documents` `batch fails partway through` `partial failures` → 用 custom_id 對應請求/回應，只重送失敗的文件
- `multi-turn tool calling` `batch does not support` `agent needs to call tools mid-request` → 需工具呼叫的 agent 工作流程不能用 batch，用即時 API
- `prompt refinement on a sample before batch-processing large volumes` `maximize first-pass success` → 大批次前先在小樣本上精煉 prompt 確認高首過成功率
- `exceeded context limits` `chunking` `appropriate modifications` → 用 custom_id 識別失敗文件，超限的分塊、暫時錯的直接重送
- `calculate batch submission frequency` `SLA constraints` `24-hour batch` → 根據 SLA 計算提交窗口（如 4 小時窗口保證 30 小時 SLA）

## Task 4.6 — 多 Pass 審查（6 題濃縮）
- `14 files` `single-pass review` `contradictory feedback` `attention dilution` `uneven depth` → 拆逐檔 local pass + 另一個 cross-file integration pass [大模型解注意力]
- `same session reviews` `misses two logic errors` `colleague catches immediately` → 用獨立第二次 Claude 實例（無生成 context）審查

---
---

# Domain 5: Context Management & Reliability（15%）

## Task 5.1 — Context 保留（9 題濃縮）
- `20+ turns` `"the overcharge from last month"` `without the specific amount` `citing wrong amounts` → 交易事實提取到持久 case-facts block，每次 prompt 都含
- `omits or contradicts findings from middle sections` `single large message` `six subagents` → lost in the middle 效應——關鍵放開頭 + 用 header 組織段落
- `passing complete conversation history` `API is stateless` `dropping earlier turns` → 每次 API 請求傳完整對話歷史以維持連貫性
- `42 fields per order lookup when only 5 relevant` `consume tokens disproportionately` → 裁剪工具輸出只留相關欄位（PostToolUse hook 或改工具定義）
- `metadata in structured outputs` `dates, source locations, methodological context` `downstream synthesis` → 子 agent 在結構化輸出中含 metadata 以支援準確下游合成
- `verbose reasoning chains` `limited context budgets` → 子 agent 回傳結構化蒸餾結果（key facts、citations、relevance scores）非冗長內容

## Task 5.2 — 升級與歧義（5 題濃縮）
- `55% first-contact resolution` `escalates straightforward` `handle complex autonomously` → 加明確升級標準 + few-shot [不可靠訊號]
- `speak to a human` `I can help with that right away` `repeats their request` → 客戶明確要求人類立即尊重，不論 agent 能否解決 [推給人]
- `three plausible matches` `Maria Garcia` `must act on one account` → 問客戶額外識別碼釐清，不靠啟發式（區域/最近活動）

## Task 5.3 — 錯誤傳播（7 題濃縮）
- `catches the timeout internally` `empty result set with status: "success"` `no indication anything went wrong` → 靜默偽裝成功是反模式，奪走 coordinator 復原能力 [壓制錯誤]
- `local recovery within subagent` `excessive coordinator involvement in routine error handling` → 子 agent 內部恢復（fallback/skip/flag），只傳無法解決的錯誤含嘗試了什麼+部分結果
- `only 3 of 5 source categories succeeded` `mixed-quality input` `synthesis must produce findings` → graceful degradation + 覆蓋標註標明哪些完整支援、哪些有缺口
- `generic "search unavailable"` `hides valuable context from the coordinator` → 回傳結構化錯誤 context（失敗類型/查詢/部分結果/替代方案）不回 generic [壓制錯誤]
- `terminating entire workflow on single failure` `discards recoverable work` → 單一失敗不終止全部——用覆蓋標註讓 coordinator 決定重試或帶部分覆蓋續行
- `access failure vs valid empty vs success` `each requires a different coordinator response` → 三者分開回傳：成功（results）、有效空（isError:false+空）、存取失敗（isError:true+context）

## Task 5.4 — 大程式庫探索（4 題濃縮）
- `standard patterns` rather than specific classes `90 min` / `three hours` `generic statements` → context degradation——讓 agent 維護 scratchpad 檔記錄關鍵發現
- `discovery phase floods` `file listings and dead-end exploration` `later phases run short` → 委派 discovery 給 Explore subagent 隔離冗長輸出

## Task 5.5 — 人工審查與校準（4 題濃縮）
- `97% overall accuracy` `remove human review entirely` `aggregate masks` → 分段分析（按文件類型/欄位）再自動化——聚合可遮蔽特定分段 [不可靠訊號]
- `confidence scores directly as threshold` `high-confidence proceed, low to human` → confidence 分數須對標記驗證集校準——原始分數不可靠 [不可靠訊號]

## Task 5.6 — 來源溯源（7 題濃縮）
- `does not cite which source` `reviewer cannot verify` `individual outputs not preserved` → 子 agent 輸出結構化 claim-source mapping，synthesis 保留合併入報告
- `two credible sources` `different figures` `same statistic` → 兩值都保留各標來源 + 出版日期，不平均不丟棄
- `temporal data` `publication/collection dates` `trend-vs-contradiction confusion` → 子 agent 含出版/收集日期以正確詮釋時間差為趨勢非矛盾
- `financial data as tables, news as prose, technical findings as structured lists` `converting everything to uniform format` → 不同內容類型用不同格式渲染
- `well-established findings from contested ones` `preserving source characterizations` `methodological context` → 報告用明確段落區分穩固 vs 有爭議的發現

---
---

## ★ 黃金 15（最高頻/最高槓桿）

> 這 15 個模式覆蓋了 137 題中約 60+ 題。考試時先在題目中找這些關鍵字。

1. ★ `incorrect refunds` `unauthorized closures` `compliance requires` `regulation requires` → **程式化強制**（gate/hook），排除 prompt/few-shot `[prompt代替程式]`
2. ★ `minimal descriptions` `most effective first step` `similar identifier formats` → **擴充工具描述**，不是 routing/merge/few-shot
3. ★ `stop_reason` `loop termination` `I have completed` → 用 **`stop_reason`** 控制（tool_use/end_turn），不用自然語言 `[不可靠訊號]`
4. ★ `coordinator logs show` `reports cover only` `created subtasks` → 看 **logs 找指派端**，不錯怪下游 `[錯怪下游]`
5. ★ `JSON syntax errors` `break downstream parser` → **tool use + JSON schema**，不靠 prompt 指令 `[虛構功能]`
6. ★ `hangs indefinitely` `interactive input` `pipeline` → 加 **`-p`** 非互動模式 `[虛構功能]`
7. ★ `false positives` `only report high-confidence` `no effect` → **明確分類標準**（報什麼/跳過什麼） `[不可靠訊號]`
8. ★ `14 files` `single-pass` `contradictory` `attention dilution` → **拆逐檔 pass + integration pass** `[大模型解注意力]`
9. ★ `same session reviews` `misses bugs` `colleague catches` → **獨立第二次實例**無生成 context 審查
10. ★ `times out` `failure flows back` `intelligent recovery` → 回傳**結構化錯誤 context** `[壓制錯誤]`
11. ★ `all 18 tools` `more flexibility` → **限制到 4-5 個角色相關工具** `[違反最小權限]`
12. ★ `pollutes main conversation` `thousands of lines` → **`context: fork`** 隔離 skill 輸出
13. ★ `20+ turns` `wrong amounts` `blurred into phrases` → 提取到**持久 case-facts block**
14. ★ `standard patterns` not specific classes `90 min` → 維護 **scratchpad 檔**對抗 context degradation
15. ★ `blocking pre-merge` `overnight report` `50% savings` `switching both` → **只不怕延遲的換 batch**

---

## 一秒決策樹

```
讀到英文關鍵字 → 走對應分支 → 得出判定
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

金錢/合規/安全後果？
  ├─ incorrect refunds / unauthorized / compliance / regulation
  │    → 程式化強制（gate/hook）  ✗ prompt ✗ few-shot  [prompt代替程式]
  │
  └─ 否 → 繼續

工具選擇/呼叫問題？
  ├─ minimal descriptions / similar formats / misrouted
  │    → 擴充或重命名工具描述  ✗ routing layer ✗ merge
  ├─ all 18 tools / more flexibility
  │    → 限制到角色相關工具  [違反最小權限]
  ├─ unknown type / 30% returns text / never text reply
  │    → tool_choice: "any"
  └─ guarantee every invocation / not optionally
       → tool_choice: {"type":"tool","name":"..."}

迴圈/終止問題？
  ├─ I have completed / text-based / response contains text
  │    → stop_reason: tool_use 續行 / end_turn 停  [不可靠訊號]
  └─ iteration cap
       → 安全護欄非主要終止

錯誤處理？
  ├─ times out / failure flows back / intelligent recovery
  │    → 結構化錯誤 context  [壓制錯誤]
  ├─ same error for all / Operation failed
  │    → errorCategory + isRetryable metadata
  ├─ empty result as success / no indication wrong
  │    → 反模式！用 isError 區分  [壓制錯誤]
  └─ business block + retries → isRetryable: false

報告/合成問題？
  ├─ reports cover only X / coordinator logs
  │    → 分解太窄，看指派端  [錯怪下游]
  ├─ 14 files / single-pass / contradictory
  │    → 拆 pass  [大模型解注意力]
  ├─ same session review / misses bugs
  │    → 獨立第二次實例
  └─ no source citation / cannot verify
       → 結構化 claim-source mapping

輸出格式問題？
  ├─ JSON syntax errors / break parser
  │    → tool use + JSON schema  [虛構功能]
  ├─ vary widely in format / inconsistent
  │    → few-shot 範例
  ├─ format drifts / regex parser breaks
  │    → --output-format json + --json-schema
  └─ false positives / only high-confidence / no effect
       → 明確分類標準  [不可靠訊號]

CI/CD 問題？
  ├─ hangs / interactive input
  │    → -p / --print  [虛構功能]
  ├─ duplicate tests / trivial getters
  │    → CLAUDE.md 文件化 + 既有測試在 context
  └─ both to batch / blocking + overnight
       → 只不怕延遲的換 batch

長對話/大程式庫？
  ├─ 20+ turns / wrong amounts / blurred
  │    → case-facts block
  ├─ standard patterns not specific / 90 min
  │    → scratchpad 檔
  ├─ middle sections omitted
  │    → 關鍵放開頭 + header
  └─ discovery floods / later short
       → Explore subagent

配置問題？
  ├─ ~/.claude/CLAUDE.md / new member / ignores
  │    → user-level 不共享，放 project-level
  ├─ test files spread / regardless of location
  │    → .claude/rules/ + glob patterns
  ├─ clone or pull / every developer
  │    → .claude/commands/
  ├─ pollutes / thousands of lines
  │    → context: fork
  └─ conventions inconsistent / fastest diagnostic
       → /memory 命令

升級/歧義？
  ├─ speak to a human / I can help / repeats
  │    → 立即尊重  [推給人]
  ├─ three plausible matches / Maria Garcia
  │    → 問額外識別碼，不靠啟發式
  └─ 55% / escalates simple / handles complex
       → 明確升級標準 + few-shot  [不可靠訊號]

重試/驗證？
  ├─ line items don't sum / semantic errors
  │    → 重試附文件 + 失敗結果 + 具體錯誤
  ├─ still null / 3 retries / investigate
  │    → 先查欄位是否在文件中
  └─ required field / fabricated values
       → 改 nullable
```
