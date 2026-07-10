# 解題句型解碼指南（Question Decoding Guide）

> 這張考試的英文是**高度公式化**的。學會拆解結構 + 認出陷阱套路，就能大幅提速並避免誤讀。
> 搭配使用：`sample-questions-bilingual.md`（實例）、`glossary-en-zh.md`（詞彙）。

---

## 第一部分：情境題的固定結構

每道情境題幾乎都是這個三段式：

```
[1] 情境設定 (Context)   → "You are building / Your agent / Your pipeline..."
[2] 症狀 (Symptom)        → "Production data shows... / Logs show... / You observe that..."
[3] 問法 (Stem)           → "What would most effectively... / What's the most effective first step..."
```

**讀題順序（省時關鍵）**：
1. **先讀 [3] 問法**（最後一句）——知道它在問什麼
2. **再讀 [2] 症狀**——答案幾乎都在這句（看 logs / production data / observe）
3. **[1] 情境設定**快速掃過即可，細節需要時再回頭看

> 為什麼有效：症狀句常**直接給出根因**（見 Q7：logs 顯示 coordinator 只拆了視覺藝術 → 根因就是分解太窄）。題幹不是要你從零推理，而是要你**從已給的證據判斷**。

---

## 第二部分：問法關鍵字 → 答案方向

| 問法用字 | 真正在問 | 選答案方向 |
|---|---|---|
| **"most effectively"** | 根本解法 | 治根因，不選權宜 / 症狀治療 |
| **"most effective first step"** | 第一步 | **低成本高槓桿**：先改 description / prompt，別上基礎設施 |
| **"best enables"** | 支援後續決策 | 給結構化、可復原、可觀察的東西 |
| **"root cause"** | 根本原因 | 讀症狀句，**別怪下游正常運作的 agent** |
| **"most maintainable"** | 易維護 | 版控、自動、可重用（如 glob rules）|
| **"evaluate this proposal"** | 評估提案 | 通常**部分對部分錯**，要逐項分開判斷（Q11）|
| **"how should you restructure"** | 重組架構 | 拆解、分 pass、隔離 |
| **"correct approach"** | 正確做法 | 找文件支援的機制，**排除虛構功能**（Q10）|

---

## 第三部分：九大陷阱模式（錯誤選項的固定套路）

幾乎每題的錯誤選項都落在以下九類之一。**看到這些特徵就要警覺**：

### 陷阱 1：用 prompt 解決該用程式的問題 ⚠⚠⚠（最高頻）
- 特徵字：`Enhance the system prompt`、`add few-shot examples`、`state that ... is mandatory`、`instruct the agent to`
- 何時是錯：牽涉**金錢、退款、身分驗證、關鍵業務規則**時
- 正解方向：`programmatic` / `prerequisite block` / `hook` / `deterministic enforcement`
- 實例：Q1（incorrect refunds → 程式化強制）

### 陷阱 2：過度工程（over-engineering）⚠
- 特徵字：`Implement a routing classifier`、`deploy a separate classifier model`、`ML infrastructure`、`proactive caching`
- 何時是錯：當**低成本方案（改 description / prompt）還沒試過**時
- 正解方向：先做最簡單有效的
- 實例：Q2（routing layer）、Q3（classifier model）

### 陷阱 3：錯怪下游 agent ⚠
- 特徵字：`The synthesis agent lacks...`、`web search queries not comprehensive`、`document agent filtering out...`
- 何時是錯：當症狀句顯示**問題出在 coordinator 的分解 / 指派**
- 正解方向：問題在**上游指派什麼**，不是下游執行
- 實例：Q7（根因是 coordinator 分解太窄）

### 陷阱 4：壓制或通用化錯誤 ⚠
- 特徵字：`return empty result marked as successful`、`generic "search unavailable"`、`suppress`、`terminate entire workflow`
- 何時是錯：**永遠是錯的**（反模式）
- 正解方向：`structured error context`（含失敗類型、嘗試查詢、部分結果、替代方案）
- 實例：Q8（B/C/D 全是反模式）

### 陷阱 5：用不可靠訊號做決策 ⚠
- 特徵字：`self-report a confidence score`、`sentiment analysis`、`detect frustration`
- 何時是錯：用來決定**升級 / 複雜度**時
- 正解方向：escalation 看**業務邊界**（policy gap、客戶明確要求、無法推進）
- 實例：Q3（B 和 D）

### 陷阱 6：違反最小權限 / 職責分離 ⚠
- 特徵字：`access to all tools`、`give the agent full access`、`consolidate into single tool`
- 何時是錯：給超過任務所需的工具
- 正解方向：`scoped tool`、`least privilege`、只給常見情況所需
- 實例：Q9（C over-provisions）

### 陷阱 7：用更大模型 / 更大 context 解決注意力問題 ⚠
- 特徵字：`higher-tier model`、`larger context window`
- 何時是錯：問題是 **attention dilution**（注意力稀釋）時
- 正解方向：`split into focused passes`（拆 pass）
- 實例：Q12（C）

### 陷阱 8：虛構機制（non-existent feature）⚠
- 特徵字：環境變數、旗標、config 欄位，**官方文件沒有的**
- 何時是錯：選項描述的機制根本不存在
- 正解方向：用文件有的（`-p` 旗標、`.claude/commands/` 等）
- 實例：Q4（D 的 config.json）、Q10（B 的 CLAUDE_HEADLESS、D 的 --batch）

### 陷阱 9：把負擔推給人 / 共識制壓制真實問題 ⚠
- 特徵字：`Require developers to split...`、`only flag issues appearing in at least two runs`
- 何時是錯：把系統問題外包給人、或用共識制過濾掉間歇性真實 bug
- 正解方向：改善系統本身
- 實例：Q12（B 和 D）

---

## 第四部分：判斷決策樹（看到題目這樣走）

```
讀到問法 → 是「該怎麼做」類嗎？
│
├─ 牽涉金錢/驗證/關鍵業務？
│    └─ YES → 選 programmatic/deterministic（排除所有 prompt 咐咐）  ← 陷阱1
│
├─ 問「第一步 / first step」？
│    └─ YES → 選最低成本（改 description / 加 criteria）            ← 陷阱2
│
├─ 問「根因 / root cause」？
│    └─ YES → 回症狀句找證據，別怪下游                              ← 陷阱3
│
├─ 問錯誤處理 / 失敗傳播？
│    └─ YES → 選 structured error context（排除 generic/suppress）   ← 陷阱4
│
├─ 問升級 / escalate？
│    └─ YES → 看業務邊界（排除 sentiment/自評信心）                  ← 陷阱5
│
├─ 問工具配置 / 給 agent 什麼？
│    └─ YES → least privilege（排除 full access）                   ← 陷阱6
│
├─ 問 review 品質 / 多檔？
│    └─ YES → split passes（排除 bigger model）                     ← 陷阱7
│
└─ 問 CLI / 機制？
     └─ YES → 用文件有的（排除虛構功能）                            ← 陷阱8
```

---

## 第五部分：英文閱讀提速技巧

1. **抓動詞主詞，略讀修飾語**：`Production data shows that in 12% of cases, your agent skips get_customer` → 重點是 `agent skips get_customer`，`in 12% of cases` 只是量化。
2. **認出對比結構**：`...while attempting to autonomously handle complex situations` → `while` 前後是對比（escalate 簡單的 **卻** 處理複雜的）。
3. **破折號 = 補充，可先跳過**：`contradictory feedback—flagging a pattern as problematic in one file while approving identical code elsewhere` → 破折號後是舉例，第一次讀可跳，答題需要細節再回頭。
4. **選項的轉折詞是線索**：`...rather than arbitrarily selecting one`（而非任意擇一）→ 這通常是**正解的特徵**（說出正確做法）。
5. **否定式陷阱**：`not just complex cases`、`rather than`、`instead of` → 這些字常標出**錯誤假設**，讀到要放慢。

---

## 第六部分：自我檢查清單（答題前 10 秒）

選答案前問自己：
- [ ] 我**先讀了問法**再讀症狀嗎？
- [ ] 症狀句裡有沒有**直接給根因**的證據？
- [ ] 我選的是不是上面**九大陷阱**之一？
- [ ] 如果牽涉金錢，我用的是**程式化**不是 prompt 嗎？
- [ ] 如果問「第一步」，我選的是不是**最低成本**方案？
- [ ] 選項描述的機制**真的存在**嗎（不是虛構）？

六個都過，再圈答案。
