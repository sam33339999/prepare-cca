# Claude Certified Architect 考試專屬中英詞彙表

> 用法：每天掃一個 domain，**先遮中文、看英文能不能講出考點**。看不懂的標記，隔天重看。
> 來源：官方 Exam Guide §17 Appendix（In-Scope）＋各 Domain 考點。
> 標記 `★` = 高頻出現、`⚠` = 常是陷阱關鍵字

---

## Domain 1：Agentic Architecture & Orchestration（27%）

| English | 中文 | 考點／一句話 |
|---|---|---|
| ★ agentic loop | 自主代理迴圈 | 送請求→看 stop_reason→執行工具→回傳，循環到 end_turn |
| ★ `stop_reason` | 停止原因 | `"tool_use"`=繼續執行工具；`"end_turn"`=結束。**唯一可靠**的迴圈終止訊號 |
| ⚠ anti-pattern | 反模式 | 用自然語言訊號／任意迭代上限／檢查文字內容判斷終止＝反模式 |
| ★ coordinator-subagent pattern | 協調者-子代理模式 | 又稱 hub-and-spoke；coordinator 管所有溝通與錯誤 |
| hub-and-spoke architecture | 輪輻式架構 | 中央 coordinator，子 agent 間不直接通訊 |
| ★ Task tool | （用來 spawn 子代理的工具）| coordinator 的 `allowedTools` 必須含 `"Task"` 才能呼叫子 agent |
| ★ subagent context isolation ⚠ | 子代理 context 隔離 | 子 agent **不自動繼承**父對話；context 要手動塞進 prompt |
| spawn (a subagent) | 衍生／產生子代理 | 在單一 response 發多個 Task call = 平行執行 |
| parallel subagent execution | 平行子代理執行 | 一個 response 裡多個 Task call，比分多輪快 |
| iterative refinement loop | 迭代精煉迴圈 | coordinator 評估輸出覆蓋缺口→重新委派→直到覆蓋足夠 |
| task decomposition | 任務分解 | ⚠ 太窄會漏主題（sample Q7 根因）|
| fork session / fork_session | 分岔 session | 從共享分析基準探索分歧路線 |
| `allowedTools` | 允許工具清單 | 限制 agent 可用工具；coordinator 要含 "Task" |
| AgentDefinition | 代理定義 | 含 description、system prompt、tool 限制 |
| programmatic enforcement ⚠ | 程式化強制 | 金錢/關鍵業務用這個，**不要用 prompt** |
| hook / PostToolUse | 鉤子／工具呼叫後攔截 | 程式化攔截 tool call 強制業務規則 |
| deterministic guarantee ⚠ | 確定性保證 | 程式化強制 vs prompt 的機率性保證 |
| probabilistic (compliance) ⚠ | 機率性的 | prompt 咐咐只是機率性，金錢場景不夠 |

---

## Domain 2：Tool Design & MCP Integration（18%）

| English | 中文 | 考點 |
|---|---|---|
| ★ tool description ⚠ | 工具描述 | tool selection 的**根本**；相似工具選錯先改這個 |
| tool selection reliability | 工具選擇可靠性 | 先改 description，別急著上 routing/classifier |
| differentiate similar tools | 區分相似工具 | description 要含輸入格式、範例、邊界、vs 相似工具 |
| ★ MCP (Model Context Protocol) | 模型上下文協定 | 連接 Claude 與外部系統的協定 |
| MCP server / tool / resource | MCP 伺服器／工具／資源 | resource=內容目錄；tool=動作 |
| ★ `isError` flag | 錯誤旗標 | MCP 工具回傳結構化錯誤的標記 |
| ★ structured error response ⚠ | 結構化錯誤回應 | `{errorCategory, isRetryable, description}` |
| error category | 錯誤類別 | transient（瞬時，可重試）/ validation（驗證失敗）/ permission（權限）|
| `isRetryable` | 是否可重試 | transient=true，validation=false |
| local recovery | 本地復原 | 子 agent 先自己處理瞬時錯誤，無法處理才上報 |
| ⚠ generic error status ⚠ | 通用錯誤狀態 | 如「search unavailable」會隱藏寶貴 context＝反模式 |
| suppress errors ⚠ | 壓制/隱藏錯誤 | 把失敗偽裝成空結果＝反模式 |
| `.mcp.json` | MCP 設定檔 | project scope；支援環境變數展開 |
| environment variable expansion | 環境變數展開 | `.mcp.json` 裡用變數放憑證 |
| project vs user scope | 專案 vs 使用者範圍 | `~/.claude.json` 個人；`.mcp.json` 專案；可同時存在 |
| principle of least privilege ⚠ | 最小權限原則 | 給 agent 只夠用的工具（sample Q9）|

---

## Domain 3：Claude Code Configuration & Workflows（20%）

| English | 中文 | 考點 |
|---|---|---|
| ★ CLAUDE.md | （Claude Code 設定檔）| 階層：user（`~/.claude`）→ project → directory |
| configuration hierarchy | 設定階層 | 三層，越下層越專屬 |
| ★ `.claude/rules/` ⚠ | 規則目錄 | YAML frontmatter glob 做 path-scoped 規則 |
| YAML frontmatter | YAML 前置資料 | `paths: ["src/api/**/*"]` 決定規則何時載入 |
| glob pattern | 萬用字元模式 | `**/*.test.tsx` 匹配散布各處的測試檔 |
| path-scoped / conditional | 路徑範圍／條件式 | 只在編輯符合檔案時載入規則 |
| ★ `.claude/commands/` | 指令目錄 | project-scoped slash commands，版控給全團隊 |
| custom slash command | 自訂斜線指令 | 如 `/review`；放 repo 內全員 clone 可用（sample Q4）|
| ★ `.claude/skills/` | 技能目錄 | `SKILL.md` + frontmatter |
| `SKILL.md` frontmatter | SKILL.md 前置資料 | `context: fork`、`allowed-tools`、`argument-hint` |
| `context: fork` | 隔離執行 | skill 在隔離 context 跑，不污染主對話 |
| ★ plan mode ⚠ | 規劃模式 | 複雜/多檔/架構決策用；先探索再動手 |
| direct execution | 直接執行 | 單檔、明確任務用（sample Q5、Q10）|
| `-p` / `--print` flag ⚠ | 非互動模式旗標 | CI/CD 必用，輸出 stdout 後退出（sample Q10）|
| `--output-format json` | JSON 輸出格式 | CI 結構化輸出 |
| `--json-schema` | JSON schema 輸出 | 指定結構化輸出 schema |
| `--resume` | 恢復 session | 接續之前的對話 |
| `/memory` | 記憶指令 | 查看/編輯 CLAUDE.md |
| `/compact` | 壓縮指令 | 壓縮 context 省 token |
| Explore subagent | 探索子代理 | Claude Code 內建的探索用 subagent |

---

## Domain 4：Prompt Engineering & Structured Output（20%）

| English | 中文 | 考點 |
|---|---|---|
| ★ `tool_use` | 工具使用 | 用 API 做結構化輸出的主要機制 |
| ★ `tool_choice` ⚠ | 工具選擇參數 | `"auto"`（自動）/ `"any"`（任選一個）/ 強制選特定工具 |
| ★ JSON Schema | JSON 綱要 | 定義結構化輸出欄位 |
| required vs optional | 必填 vs 選填 | schema 欄位屬性 |
| ⚠ nullable fields ⚠ | 可空欄位 | 資訊不存在時回 **null**，避免模型捏造 |
| enum + "other" + detail string | 列舉＋其他＋說明字串 | 處理 schema 未涵蓋的情況 |
| strict mode | 嚴格模式 | 消除語法錯誤 |
| ★ hallucination ⚠ | 幻覺／捏造 | 用 nullable 欄位防止 |
| ★ validation-retry loop ⚠ | 驗證重試迴圈 | 驗證失敗→帶文件+失敗結果+具體錯誤重送 |
| Pydantic | （Python 驗證庫）| schema 驗證；區分語法 vs 語意錯誤 |
| semantic validation error | 語意驗證錯誤 | 格式對但內容錯 |
| resolvable via retry ⚠ | 可透過重試解決 | 格式不符可重試；源文件無資訊則不行 |
| ★ few-shot prompting | 少樣本提示 | 給範例引導模糊情境、降 false positive |
| false positive | 假陽性 | 不該 flag 卻 flag |
| prompt chaining | 提示鏈 | 拆成聚焦的 pass 依序執行 |
| ★ Message Batches API ⚠ | 批次訊息 API | 省 50% 成本，但**最多 24h、無 SLA、無多輪 tool calling** |
| ⚠ blocking workflow | 阻塞式工作流 | pre-merge check 等；**不可**用 batch |
| SLA constraints | 服務等級協議限制 | batch 無保證延遲 |
| ★ `custom_id` | 自訂識別碼 | 對應 batch 請求/回應；失敗只重送該項 |
| ★ attention dilution ⚠ | 注意力稀釋 | 一次太多檔 → review 品質下降（sample Q12）|
| multi-pass review | 多次審查 | 逐檔 local + 另一個 cross-file integration pass |
| system prompt | 系統提示 | 全域行為引導 |
| `max_tokens` | 最大 token 數 | 控制輸出長度 |

---

## Domain 5：Context Management & Reliability（15%）

| English | 中文 | 考點 |
|---|---|---|
| ★ context window | 上下文視窗 | 模型能處理的 token 範圍 |
| ★ lost-in-the-middle effect ⚠ | 中段遺失效應 | 長輸入的開頭/結尾可靠，**中段易漏** |
| ★ progressive summarization ⚠ | 漸進式摘要風險 | 把數字/日期/期望壓成模糊摘要＝失真 |
| case facts block | 案件事實區塊 | 把交易事實抽到獨立區塊每輪帶入 |
| token budget | token 預算 | context 可用量 |
| scratchpad files | 暫存檔 | 跨 context 邊界保存關鍵發現 |
| trim verbose tool output | 裁剪冗長工具輸出 | 40 欄只留相關 5 欄 |
| ★ escalation ⚠ | 升級／轉人工 | 看 policy gap／客戶明確要求／無法推進 |
| escalation criteria ⚠ | 升級標準 | **不是** sentiment、**不是** model 自評信心 |
| ⚠ self-reported confidence ⚠ | 模型自評信心 | 校準很差，不可靠（sample Q3）|
| ⚠ sentiment-based escalation ⚠ | 依情緒升級 | sentiment≠複雜度，錯誤訊號 |
| policy gap / policy exception | 政策缺口／例外 | policy 沒涵蓋 → escalate |
| honor (customer request) | 遵從／尊重 | 客戶明確要求人類要**立刻** escalate |
| ★ error propagation ⚠ | 錯誤傳播 | 回傳結構化 context 給 coordinator |
| structured error context ⚠ | 結構化錯誤 context | `{失敗類型, 嘗試查詢, 部分結果, 替代方案}` |
| access failure vs valid empty result ⚠ | 存取失敗 vs 合法空結果 | timeout=要 retry；查無資料=成功空結果 |
| partial results | 部分結果 | 帶部分結果繼續，標註覆蓋缺口 |
| ★ independent review instance ⚠ | 獨立審查實例 | 另一個無 context 的實例 review > 自我 review |
| self-review | 自我審查 | 同 session 模型傾向不質疑自己＝較差 |
| crash recovery | 當機復原 | agent 匯出 state，coordinator 載 manifest resume |
| manifest | 清單檔 | 復原時載入的 state 索引 |
| ★ provenance ⚠ | 溯源／出處 | claim-source mapping 要在 synthesis 保留 |
| claim-source mapping | 主張-來源對應 | 誰說的、出自哪 |
| ★ field-level confidence ⚠ | 欄位級信心分數 | 每欄給信心，路由人工審核 |
| calibration (with labeled set) | 校準（用標註集）| 用 validation set 校信心閾值 |
| stratified sampling | 分層抽樣 | 量高信心抽取的錯誤率、找新錯誤模式 |
| accuracy by document type ⚠ | 依文件類型的準確度 | 97% 整體可能掩蓋某類文件很差（sample 隱含考點）|
| coverage gap | 規避缺口 | synthesis 標註哪些主題缺資料來源 |
| temporal data | 時間資料 | 帶發布/收集日期，避免時間差被誤判為矛盾 |
| conflicting sources | 衝突來源 | 附來源標註，**不要任意擇一** |

---

## 常見「動作動詞」陷阱（題幹用字）

| 題幹英文 | 其實在問 | 選答案方向 |
|---|---|---|
| "most effectively" | 最有效 | 找根因解法，不找權宜 |
| "most effective **first step**" | 第一步 | 找低成本高槓桿（通常先改 description/prompt）|
| "best enables" | 最能讓... | 要能支援後續決策（如結構化 context）|
| "root cause" | 根本原因 | 讀題幹的 logs/production data，別怪下游 |
| "most maintainable" | 最易維護 | 找版控、自動、可重用方案 |
| "evaluate this proposal" | 評估提案 | 通常提案有部分對部分錯，要分開看（sample Q11）|

---

## 練法

1. **遮中文測英文**：能說出考點才算會；說不出就標記 ⚠ 重看
2. **造句**：每個 ★ 詞用它造一句「為什麼 A 比 B 好」
3. **連結**：agentic loop ↔ stop_reason ↔ anti-pattern 是一組；nullable ↔ hallucination ↔ validation-retry 是一組——成組記
