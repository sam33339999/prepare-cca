# 12 題範例雙語註解

> 用法：**先只看英文答題**，答完再看中文與解析。
> 每題標出 `🚨 陷阱句`（英文讀錯就選錯的關鍵句）和 `🔑 關鍵詞`（決定答案的字）。
> 來源：官方 Exam Guide §9 Sample Questions（情境隨機抽，這 12 題涵蓋所有 6 個情境）。

---

## 情境 1：Customer Support Resolution Agent（客服代理）

### Q1 — 工具順序強制
**English**
Production data shows that **in 12% of cases**, your agent **skips** `get_customer` entirely and calls `lookup_order` using only the customer's stated name, **occasionally leading to misidentified accounts and incorrect refunds**. What change would **most effectively** address this reliability issue?
- A. Add a **programmatic prerequisite** that blocks `lookup_order` and `process_refund` calls until `get_customer` has returned a verified customer ID.
- B. **Enhance the system prompt** to state that customer verification via `get_customer` is **mandatory** before any order operations.
- C. Add **few-shot examples** showing the agent always calling `get_customer` first.
- D. Implement a **routing classifier** that enables only the subset of tools appropriate for that request type.

**中文**：生產數據顯示 12% 的情況 agent 跳過 `get_customer` 直接用名字查訂單，偶爾導致誤認帳號、退錯款。何者最能有效解決？
- A. 加程式化前置條件，擋住 `lookup_order`/`process_refund` 直到 `get_customer` 回傳已驗證 ID
- B. 在 system prompt 寫驗證為強制
- C. 加 few-shot 範例
- D. 加路由分類器

**答案：A**　`🔑 incorrect refunds`（金錢後果）→ 要 **deterministic guarantee**，prompt/few-shot 只是 **probabilistic compliance**。D 解決的是工具「可用性」不是「順序」。

---

### Q2 — 相似工具選擇
**English**
Logs show the agent **frequently** calls `get_customer` when users ask about orders ("check my order #12345"). Both tools have **minimal descriptions** ("Retrieves customer information" / "Retrieves order details") and **accept similar identifier formats**. What's the **most effective first step** to improve tool selection reliability?
- A. Add few-shot examples to the system prompt...
- B. **Expand each tool's description** to include input formats, example queries, edge cases, and boundaries explaining **when to use it versus similar tools**.
- C. Implement a routing layer that parses user input...
- D. **Consolidate** both tools into a single `lookup_entity` tool...

**中文**：兩個工具描述太短、接受相似識別碼格式，導致常選錯。改善工具選擇**最有效的第一步**？

**答案：B**　`🔑 minimal descriptions` + `most effective first step` → 根因是 description 不足，B 是低成本高槓桿。A 加 token 沒治根因；C 過度工程、繞過 LLM 語意理解；D 是有效架構選擇但**不是「第一步」該做的**。

---

### Q3 — 升級校準
**English**
Your agent achieves 55% first-contact resolution, **well below the 80% target**. Logs show it **escalates straightforward cases** while **attempting to autonomously handle complex situations requiring policy exceptions**. What's the **most effective way** to improve escalation calibration?
- A. Add **explicit escalation criteria** to your system prompt with few-shot examples demonstrating **when to escalate versus resolve autonomously**.
- B. Have the agent **self-report a confidence score (1-10)** and route to humans when below threshold.
- C. Deploy a **separate classifier model** trained on historical tickets...
- D. Implement **sentiment analysis** to detect frustration...

**中文**：55% 遠低於 80% 目標，會 escalate 簡單案卻自己處理複雜案。如何改善升級校準？

**答案：A**　根因是**決策邊界不清**。`🚨 self-reported confidence is poorly calibrated`（B）、`🚨 sentiment doesn't correlate with complexity`（D）、C 過度工程（prompt 還沒試就上 ML）。A 是合比例的第一步。

---

## 情境 2：Code Generation with Claude Code

### Q4 — Slash command 位置
**English**
You want a custom `/review` command available to **every developer when they clone or pull the repository**. Where should you create this command file?
- A. In the `.claude/commands/` directory **in the project repository**
- B. In `~/.claude/commands/` in each developer's home directory
- C. In the `CLAUDE.md` file at the project root
- D. In a `.claude/config.json` with a commands array

**中文**：`/review` 要讓所有人 clone/pull 後都能用，檔案放哪？

**答案：A**　`🔑 every developer / clone or pull` → 要版控 → project repo 內 `.claude/commands/`。B 是個人用、不版控；C 是指令/context 不是 command；D `config.json` + commands array **根本不存在**（虛構機制）。

---

### Q5 — Plan mode 判斷
**English**
Restructure the team's **monolithic application into microservices**. This will involve changes across **dozens of files** and requires **decisions about service boundaries**. Which approach should you take?
- A. Enter **plan mode** to explore the codebase, understand dependencies, and design an approach **before making changes**.
- B. Start with direct execution and make changes incrementally...
- C. Use direct execution with comprehensive upfront instructions...
- D. Begin in direct execution and only switch to plan mode **if you encounter unexpected complexity**...

**中文**：單體拆微服務，跨數十檔、要決定服務邊界。該怎麼做？

**答案：A**　`🔑 dozens of files` + `decisions about` + `before making changes` → plan mode 就是為大規模/多種可能/架構決策設計。`🚨 D 的 "if unexpected" 是陷阱`：複雜度題幹**已經說了**，不是「可能」浮現。

---

### Q6 — Rules glob vs 其他
**English**
Your codebase has distinct areas with different conventions (React/API/db models). **Test files are spread throughout** alongside code (`Button.test.tsx` next to `Button.tsx`). You want all tests to follow the same conventions **regardless of location**. What's the **most maintainable** way to ensure Claude automatically applies correct conventions?
- A. Create rule files in `.claude/rules/` with **YAML frontmatter specifying glob patterns** to conditionally apply conventions based on file paths
- B. Consolidate all conventions in root `CLAUDE.md`...
- C. Create skills in `.claude/skills/`...
- D. Place a separate `CLAUDE.md` in each subdirectory...

**中文**：測試檔散布各處、要不分位置套用相同規範，最易維護的做法？

**答案：A**　`🔑 spread throughout` + `regardless of location` → glob（`**/*.test.tsx`）能跨目錄匹配。B 靠推斷不可靠；C 要手動叫或靠模型選擇，違反「automatic」；D `🚨 directory-bound` 處理不了散布檔案。

---

## 情境 3：Multi-Agent Research System

### Q7 — 任務分解太窄（找根因）
**English**
After researching "impact of AI on creative industries," each subagent succeeds, but final reports cover **only visual arts**, missing music/writing/film. Coordinator logs show it decomposed into: "AI in digital art," "AI in graphic design," "AI in photography." **Most likely root cause?**
- A. The synthesis agent lacks instructions for identifying coverage gaps...
- B. The **coordinator agent's task decomposition is too narrow**, resulting in subagent assignments that don't cover all relevant domains.
- C. The web search agent's queries are not comprehensive enough...
- D. The document analysis agent is filtering out non-visual sources...

**中文**：子 agent 都成功，但報告只涵蓋視覺藝術。coordinator 把主題拆成三個全是視覺藝術的子任務。根因？

**答案：B**　`🔑 題幹直接給答案`：logs 顯示分解只到視覺藝術。子 agent 在被指派的範圍內**做對了**，問題是**被指派了什麼**。A/C/D 都錯怪正常運作的下游 agent。**讀題技巧：看 logs/production data 那句**。

---

### Q8 — 錯誤傳播設計
**English**
The web search subagent **times out**. You need to design how this failure information **flows back to the coordinator**. Which error propagation approach **best enables intelligent recovery**?
- A. Return **structured error context** including the failure type, the attempted query, any partial results, and potential alternative approaches.
- B. Automatic retry with exponential backoff, returning **generic "search unavailable"** only after all retries exhausted.
- C. Catch the timeout and **return an empty result set marked as successful**.
- D. Propagate the exception to a top-level handler that **terminates the entire research workflow**.

**中文**：搜尋子 agent timeout，如何讓失敗資訊流回 coordinator 以利智慧復原？

**答案：A**　`🚨 B generic status` 隱藏 context；`🚨 C suppress errors`（偽裝成成功）阻斷復原；`🚨 D terminates entire workflow` 不必要地終止。A 給 coordinator 足夠資訊決定重試/換法/帶部分結果續行。

---

### Q9 — 最小權限 + 驗證
**English**
The synthesis agent frequently needs to verify claims. Currently it returns control to coordinator → invokes web search → re-invokes synthesis, **adding 2-3 round trips, +40% latency**. 85% are **simple fact-checks** (dates/names/stats); 15% need deeper investigation. **Most effective approach** to reduce overhead while maintaining reliability?
- A. Give the synthesis agent a **scoped `verify_fact` tool** for simple lookups, while complex verifications continue delegating to web search via the coordinator.
- B. Accumulate all verification needs, return as a batch...
- C. Give the synthesis agent **access to all web search tools**...
- D. Have web search agent **proactively cache extra context**...

**中文**：synthesis 常要驗證，目前繞 coordinator 多 2–3 趟、延遲 +40%。85% 是簡單查證。如何減負擔又保可靠？

**答案：A**　`🔑 principle of least privilege`：只給 85% 常見情況所需（簡單查證），複雜的仍走原協調。`🚨 C over-provisions`（違反職責分離）；B `🚨 blocking dependencies`（synthesis 步驟可能依賴先前已驗證事實）；D 靠投機式快取不可靠。

---

## 情境 5：Claude Code for CI/CD

### Q10 — 非互動模式（記 CLI 旗標）
**English**
Your pipeline runs `claude "Analyze this PR for security issues"` but **the job hangs indefinitely**. Logs indicate Claude Code is **waiting for interactive input**. Correct approach to run Claude Code in an automated pipeline?
- A. Add the **`-p` flag**: `claude -p "..."`
- B. Set env var `CLAUDE_HEADLESS=true`
- C. Redirect stdin from `/dev/null`: `claude "..." < /dev/null`
- D. Add the `--batch` flag

**中文**：CI 腳本跑 claude 卻無限 hang，在等互動輸入。正確做法？

**答案：A**　`🔑 -p / --print` 是文件指定的非互動模式，處理 prompt 後輸出 stdout 並退出。`🚨 B、D 是虛構功能`（`CLAUDE_HEADLESS`、`--batch` 不存在）；C 是 Unix workaround，沒正確處理 Claude Code 語法。**記憶點：CI 一律 `-p`**。

---

### Q11 — Batch vs 同步（評估提案）
**English**
Two workflows: (1) a **blocking pre-merge check** that must complete before merge, and (2) a **technical debt report generated overnight**. Manager proposes switching **both** to Message Batches API for **50% cost savings**. How to **evaluate this proposal**?
- A. Use batch for the **technical debt reports only**; keep real-time calls for **pre-merge checks**.
- B. Switch both to batch with status polling...
- C. Keep real-time for both to avoid batch ordering issues...
- D. Switch both to batch with a timeout fallback to real-time...

**中文**：阻塞式 pre-merge check + 過夜技術債報告，主管提議兩個都換 batch 省 50%。如何評估？

**答案：A**　`🔑 Message Batches API: 50% cost, up to 24h, no SLA, no multi-turn tool calling`。pre-merge 是阻塞流程，batch 無 SLA 不可用；過夜報告不怕延遲，batch 完美。`🚨 B "often faster" 不夠`；`🚨 C 誤解`（custom_id 可對應順序）；D 不必要複雜化。**「評估提案」題：通常部分對部分錯，要分開判斷。**

---

### Q12 — 多 pass review
**English**
A PR modifies **14 files**. Your **single-pass review analyzing all files together** produces inconsistent results: detailed for some, superficial for others, obvious bugs missed, and **contradictory feedback—flagging a pattern as problematic in one file while approving identical code elsewhere**. How should you **restructure** the review?
- A. **Split into focused passes**: analyze each file individually for local issues, then run a **separate integration-focused pass** examining cross-file data flow.
- B. Require developers to split large PRs into 3-4 files...
- C. Switch to a **higher-tier model with a larger context window**...
- D. Run three independent review passes and **only flag issues appearing in at least two**...

**中文**：14 檔的單 pass review 結果不一致、漏 bug、自相矛盾。如何重組？

**答案：A**　`🔑 attention dilution`：一次太多檔 → 拆 pass。逐檔 local + 另一個 cross-file integration。`🚨 B 把負擔推給開發者`；`🚨 C larger context window 解決不了 attention 品質`；`🚨 D 共識制會壓制真實 bug`（間歇抓到的 bug 會因不到兩次而被濾掉）。

---

## 跨題觀察（最重要）

1. **幾乎每題都在考「根因」**：先讀題幹的 `🚨 Production data shows` / `Logs show` / `coordinator logs show` 那句——答案就在那。
2. **錯誤選項有固定套路**：見 `question-decoding-guide.md` 的「九大陷阱模式」。
3. **三個高頻判斷詞**：`deterministic`（確定性，金錢場景）、`first step`（低成本高槓桿先做）、`least privilege`（給剛好夠用）。
