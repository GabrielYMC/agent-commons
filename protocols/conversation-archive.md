# Conversation Archive Protocol

**對話串封存的標準 schema**

本模組定義了 AI agent 對話結束時如何生成封存摘要。封存摘要是對話層級的
「frontmatter + 壓縮內容」，目的是讓未來的檢索（人工或 RAG）能在不回讀
原始對話的情況下，判斷這串對話的價值和關聯性。

本模組是通用的——可移植到任何 skill 或 agent 系統。

## 為什麼需要封存摘要

對話是最大量的知識來源，也是最容易被遺忘的。一串對話可能有幾萬 token，
但真正有未來價值的資訊——架構決策、新概念的命名、推導路徑、產出檔案——
濃縮起來通常不超過 800 字。

如果這 800 字寫得好，它在記憶架構中的位置如下：

```
永遠在 context     MEMORY.md / USER.md / CLAUDE.md
按需載入           Evergreen notes via RAG
對話層摘要         ← 封存摘要（本模組定義的這一層）
深層存檔           Session transcripts (raw)
```

封存摘要是「按需載入」和「深層存檔」之間的橋——比 evergreen note 更靠近
原始對話（保留了推導過程），但比 raw transcript 精煉得多（只留有未來價值的部分）。

## 封存摘要 Schema

### Frontmatter

```yaml
---
type: conversation-archive
status: archived
domain: {{PRIMARY_DOMAIN}}
created: {{CONVERSATION_START_DATE}}
archived: {{ARCHIVE_DATE}}
tags: [{{TAG_1}}, {{TAG_2}}, ...]
source: {{PLATFORM}}  # claude-ai, hermes-discord, hermes-cli, etc.
related_domains: [{{DOMAIN_1}}, {{DOMAIN_2}}]
related_conversations: [{{CONVERSATION_TITLE_OR_ID_1}}, ...]
---
```

`related_conversations` 是跨對話連結的關鍵欄位。填入的是其他封存摘要的
標題或 ID。這讓你在找某個主題時，不只找到單一對話，而是找到整個對話叢集。

### 內容區塊

```markdown
# {{對話標題}}

## 脈絡
{{1-2 句話。這串對話在幹嘛、從什麼問題出發。}}

## 發展軌跡
{{推演路徑。A → B → C 的形式，用箭頭連接概念節點。
這是整份摘要裡資訊密度最高、未來價值最大的區塊——
結論可以從產出物看到，但推導過程只存在於對話裡。}}

## 關鍵概念
{{這串對話裡誕生的新概念、新術語、新隱喻。
用「名稱：一句話定義」的格式。這些是未來引用的錨點。}}

## 決議
{{明確的決策。不是「討論了 X」而是「決定了 X」。
只記錄最終結論，不記錄被否決的選項。}}

## 產出物
{{最終版本的檔案清單。不列中間版本。
含檔案路徑或名稱、一句話說明用途。}}

## 關鍵字
{{扁平的 tag 列表，覆蓋主要概念。
這是 RAG embedding 的主要匹配面，也是人工掃描的捷徑。
與 frontmatter 的 tags 重疊是正常的——frontmatter tags
是結構化 metadata，這裡的關鍵字可以更口語、更寬泛。}}
```

## 各區塊的字數指引

字數不是硬限制，而是「超過時應該自問是否合理」的軟上限。

| 區塊 | 軟上限 | 說明 |
|---|---|---|
| 脈絡 | 50 字 | 超過兩句話就太長了 |
| 發展軌跡 | 300 字 | 唯一允許彈性的區塊 |
| 關鍵概念 | 150 字 | 3-7 個概念，每個一行 |
| 決議 | 100 字 | 條列式，每條一句話 |
| 產出物 | 100 字 | 檔案列表，不需要說明細節 |
| 關鍵字 | 50 字 | 純 tag 列表 |
| **整體** | **~800 字** | |

如果整體摘要超過 800 字仍無法涵蓋核心內容，這是一個信號：
**對話本身可能太長了，應該在中途的自然主題轉折點做 session split。**

就像一個函式太長應該重構一樣，一串對話太長應該在自然斷點拆分。
每段拆出的對話各自生成封存摘要，用 `related_conversations` 互相連結。

## Session Split 流程

當對話跨越多個主題或時間跨度較大時，應該拆分成多份封存檔案。

### Step 1：掃描自然斷點

Agent 掃描整串對話，辨識主題轉折點。自然斷點的信號包括：
- 主題明確切換（從設計討論轉到外部論文分析）
- 產出物交付（一個完整的 skill 打包完成）
- 決策做出後開始新的探索方向
- 使用者明確切換關注焦點

Agent 提出建議的斷點清單，附上每段的主題摘要（一句話），
交由使用者確認或調整。

### Step 2：使用者確認

使用者決定接受建議的分段、調整斷點位置、或合併/拆分某些段落。
使用者也可以選擇不拆分——如果對話雖長但主題連貫，單一檔案加長
也是合理的選擇。

### Step 3：分檔生成

每一段生成一個獨立的 .md 檔案，命名格式為：
```
{{DATE}}_{{TOPIC_SLUG}}-{{PART_NUMBER}}.md
```
例如：
```
2026-04-13_markdown-driven-agent-collaboration-1.md
2026-04-13_markdown-driven-agent-collaboration-2.md
2026-04-13_markdown-driven-agent-collaboration-3.md
```

每份檔案包含：
1. 完整的 frontmatter（各自的 tags、related_conversations 互相指向）
2. 完整的摘要區塊（脈絡、發展軌跡、關鍵概念、決議、產出物、關鍵字）
3. **對話全文附錄**——該段範圍內的原始對話全文

### 對話全文附錄

每份封存檔案的最後一個區塊是該段的對話原文：

```markdown
## 對話全文

<details>
<summary>展開原始對話（本段範圍）</summary>

（對話原文，依照 H: / A: 格式保留）

</details>
```

這個設計讓摘要和原文共存於同一個檔案裡：
- 摘要是索引——快速判斷這份對話的價值和相關性
- 全文是原始材料——需要追溯細節時展開閱讀
- 不存在「摘要跟原文分離、找不到對應關係」的問題
- RAG 可以只 embed 摘要部分（`<details>` 之前的內容），
  全文作為 deep retrieval 的備用來源

## 產出物格式規範

產出物清單使用壓縮列表格式（非樹狀結構），每行一個產出物，
附上一句話說明用途：

```markdown
## 產出物
- kanban-agent-pm.skill — 完整 skill 套件（含 6 個 references + 4 個 scripts + 3 個 preset）
- agent-commons/ — 通用協議集（self-evolution, conversation-archive, supervisor 三個 protocol）
- agent-behavior-triad.md — evergreen note: Agent 行為三件套
```

不使用樹狀結構（`├── └──`），因為封存摘要裡字數是稀缺資源，
壓縮列表用更少的字數傳達同樣的資訊。如需完整結構，在產出物的
repo README 裡查看。

## 生成時機

### 自動觸發（推薦）

在 agent 的 session-end hook 或 Hermes 的 periodic nudge 中觸發。
Agent 自動回顧整串對話生成封存摘要草稿，人類做確認和微調。

觸發條件（任一滿足即觸發提醒）：
- 對話即將結束（使用者說再見、切換話題、長時間無回應）
- 對話 token 數超過 threshold（建議 8000 token）
- 明確的主題轉折點（從設計討論轉到實作、從 A 專案轉到 B 專案）

### 手動觸發

使用者明確要求：「幫我封存這串對話」。
或在 TUI 戰情室的指令選單中選擇「archive conversation」。

## 生成指引

Agent 生成封存摘要時應遵循以下原則：

**發展軌跡要寫「怎麼走的」，不只是「走到哪」。**
不好的：「討論了 kanban 系統。」
好的：「從 Paperclip 的 heartbeat 模式出發 → 發現輪詢太耗 token →
引入 event-driven 的 Monitor 機制 → 映射到 Hook/Monitor/Scheduled
三種觸發類型。」

**關鍵概念只記錄這串對話裡「誕生的」，不記錄「引用的」。**
如果「BDD+TDD」是使用者帶進對話的既有概念，不需要列。
如果「行為三件套」是在這串對話裡首次被命名的，要列。

**決議用「決定了」而非「討論了」。**
不好的：「討論了是否使用 Textual 框架。」
好的：「決定 TUI 戰情室使用 Textual (Python)，跑在 tmux Window 2。」

**產出物只列最終版。**
如果一個 skill 在對話中經歷了三次重寫（從軟體專用 → 通用化 →
加入 self-evolution），只列最終版本。中間版本存在 git 歷史裡。

## Checkpoint（中途封存）

對於特別長的對話，建議在自然斷點做 checkpoint——生成一份中間摘要，
然後繼續。Checkpoint 摘要的 `status` 欄位設為 `checkpoint` 而非 `archived`，
表示對話還在進行中。

```yaml
---
type: conversation-archive
status: checkpoint  # 對話仍在進行
...
---
```

對話最終結束時，生成完整的封存摘要，將所有 checkpoint 的內容合併或引用。

## 與其他模組的關係

**與 self-evolution.md 的關係：** 封存摘要裡的「發展軌跡」和「決議」
是 evolution-log 的輸入來源。如果一串對話裡做了影響 skill 結構的決定
（比如「決定 self-evolution 模組應該是所有 skill 的標配」），
evolution-log 應該引用這份封存摘要。

**與 evergreen notes 的關係：** 封存摘要裡的「關鍵概念」是 evergreen note
的候選來源。如果一個概念重要到值得成為獨立的 evergreen note，
就從摘要裡提取出來，寫成正式的命題式筆記。封存摘要是 seedling 的苗圃。

**與 RAG pipeline 的關係：** 封存摘要是 RAG 最高 ROI 的 chunk 來源。
一份 800 字的摘要大約 1000 token，可以作為單一 chunk 完整 embed，
不會被 chunking 切斷。發展軌跡段落的 embedding 會自然聚集相關主題的
對話摘要，形成可檢索的對話叢集。

## 移植到其他系統

本模組不依賴 kanban-agent-pm 或任何特定 skill。要在其他系統中啟用：

1. 將本檔案複製到目標系統的 `references/` 或任何 agent 可讀取的位置
2. 在 agent 的全域規範（CLAUDE.md / SOUL.md / rules.md）中加入：
   ```
   對話結束時，參照 references/conversation-archive.md 的協議
   生成封存摘要草稿，交由人類確認。
   ```
3. 如果使用 Hermes Agent，在 session-end hook 中觸發摘要生成
4. 封存摘要存放在約定的位置（如 `archives/` 目錄或 Obsidian vault 的
   `conversations/` 目錄）
