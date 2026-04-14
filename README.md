# Agent Commons

**AI Agent 通用協議集——讓所有 skill 共享的基礎設施**

```
agent-commons/
├── README.md
├── LICENSE                        ← MIT
├── protocols/
│   ├── self-evolution.md          ← Skill 自我改進協議
│   ├── conversation-archive.md   ← 對話封存摘要 schema
│   └── supervisor.md             ← 輕量品質關卡協議
└── concepts/
    └── agent-behavior-triad.md   ← 設計哲學：行為三件套
```

## 這是什麼？

一組不綁定任何特定 skill 的通用協議。任何 AI agent（Hermes、Claude Code、
OpenClaw、或你自己的 agent）都可以引入這些協議來獲得：

- **自我學習能力** — agent 在操作中根據經驗改進自己的 skill
- **對話知識保存** — 對話結束時自動生成可檢索的封存摘要
- **品質判斷標準化** — 用外部強模型做最少 token 的品質關卡

## 設計哲學

所有 agent 的行為由三層定義：

| 層次 | 定義 | 修改頻率 |
|------|------|----------|
| 全域規範（CLAUDE.md / SOUL.md） | 「我是誰」 | 極少 |
| 能力模組（Skills） | 「我會什麼」 | 漸進演化 |
| 執行流程（Workflows） | 「事情怎麼做」 | 每次任務不同 |

所有 agent 的觸發由三種機制驅動：

| 機制 | 方向 | 用途 |
|------|------|------|
| Hook | agent 動作 → 觸發檢查 | 內部紀律 |
| Monitor | 環境變化 → 通知 agent | 外部感知 |
| Scheduled | 時鐘 → 觸發 agent | 定期維護 |

agent-commons 的協議是讓這六件套在實務中運轉的**膠水層**。

詳見 `concepts/agent-behavior-triad.md`。

## 協議一覽

### `protocols/self-evolution.md`

讓 skill 具備自我學習能力的三級協議：

| 層級 | 自主性 | 範例 |
|------|--------|------|
| Level 1 觀察 | 完全自主 | 記錄「這個 checklist 少了一項」 |
| Level 2 小修 | 自主 + 通知人類 | 在 checklist 加一個項目 |
| Level 3 結構改 | 僅提案，人類核准 | 新增角色、改流程 |

含護欄機制（不可變更的邊界、漂移偵測、回滾標記）。

### `protocols/conversation-archive.md`

對話結束時生成封存摘要的標準 schema：

```
frontmatter (type, domain, tags, related_conversations)
├── 脈絡          ← 1-2 句，這串對話在幹嘛
├── 發展軌跡      ← A → B → C，推演路徑
├── 關鍵概念      ← 這串對話裡誕生的新概念
├── 決議          ← 明確的決策
├── 產出物        ← 最終版檔案清單
└── 關鍵字        ← RAG 檢索用
```

含字數指引（整體 ~800 字軟上限）、checkpoint 機制、自動觸發時機。

### `protocols/supervisor.md`

用外部 LLM 做輕量品質判斷的標準協議：

- 固定 prompt 模板，~900 token/次
- 三元判斷：APPROVE / REVISE / ESCALATE
- 四種整合方式：手動 / 腳本 / Hook / Monitor

## 如何使用

### 在現有 skill 中引入單一協議

```bash
# 複製你需要的協議到 skill 的 references 目錄
cp agent-commons/protocols/self-evolution.md my-skill/references/
```

然後在 skill 的 SKILL.md 中加入引用：
```markdown
本 skill 支援自我演化。操作過程中如發現改進機會，
請參照 `references/self-evolution.md` 的協議執行。
```

### 在 agent 的全域規範中引入

在 CLAUDE.md / SOUL.md / rules.md 中加入：
```markdown
## 通用協議
- 對話結束時，參照 conversation-archive 協議生成封存摘要
- Skill 操作中發現改進機會，參照 self-evolution 協議執行
- 需要品質判斷時，參照 supervisor 協議呼叫外部模型
```

## 未來方向

agent-commons 是一個持續成長的協議集。候選的未來協議：

- **model-routing** — 定義「哪個角色用哪個模型」的配置與最佳化流程
- **handoff** — 角色之間交接工作的標準欄位與驗證清單
- **advisor** — 基於 Advisor Strategy 的「何時升級到強模型」判斷框架
- **checkpoint** — 長任務的中途存檔與恢復協議

歡迎透過 Issue 或 PR 提出新的協議需求。

## 與其他專案的關係

- **[kanban-agent-pm](link)** — 使用 agent-commons 所有協議的參考實作
- **agentskills.io** — 定義 skill 的打包與安裝格式；agent-commons 定義
  skill 之間的協作格式。兩者互補。

## 授權

MIT
