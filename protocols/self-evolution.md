# Self-Evolution Module

**可移植的 Skill 自我演化協議**

本模組定義了 agent 在操作過程中如何根據經驗改進所屬 skill。
它不綁定任何特定 skill——任何 skill 都可以引入本模組來獲得自我學習能力。

## 設計哲學

Agent 是 skill 最頻繁的使用者。它在實際操作中會發現模板的盲點、
流程的瓶頸、角色定義的模糊地帶。這些經驗如果不被捕捉，每次都會重蹈覆轍。

但自我修改是危險的。一個沒有約束的自我修改機制，會讓 skill 漂移到
不可預期的狀態。因此本模組建立了嚴格的護欄：什麼可以改、什麼不能改、
改了之後怎麼驗證。

核心原則：**agent 可以提議修改，但結構性變更需要人類核准。**

## 演化層級

不是所有修改都一樣。本模組定義三個層級，每個層級有不同的自主權：

### Level 1：觀察紀錄（自主執行）

Agent 在操作過程中記錄觀察，不修改任何檔案。

**觸發條件：**
- 發現某個角色的檢查清單缺少了一個重要項目
- 發現某個欄位轉換規則在實務中不合理
- 發現 supervisor prompt 沒有涵蓋某類判斷
- 任何「下次應該要...」的念頭

**動作：** 在 skill 目錄下建立或追加 `evolution-log.md`

**格式：**
```markdown
## YYYY-MM-DD — 觀察

### 觸發情境
執行 #T007 時，tester 角色發現驗收標準寫得太模糊，無法判斷通過與否。

### 觀察
PM 角色的檢查清單要求「是否有明確的驗收標準」，但沒有定義「明確」的最低標準。
建議加入：「驗收標準必須包含可客觀驗證的條件，而非主觀描述。」

### 影響範圍
roles/pm.md → 交付標準 checklist

### 建議分級
Level 2（小幅修訂）
```

### Level 2：小幅修訂（自主執行 + 通知）

Agent 可以直接修改，但必須留下變更紀錄並在下次與人類互動時告知。

**什麼算小幅修訂：**
- 在角色 checklist 新增或調整一個項目
- 修正 context 欄位的說明文字
- 在 supervisor prompt 補充一個判斷維度
- 修正模板中的錯字或格式問題
- 根據實際經驗調整 priority 建議

**什麼不算（不得自主修改）：**
- 新增或刪除角色
- 改變欄位結構（columns）
- 修改 supervisor 的判斷輸出格式（APPROVE/REVISE/ESCALATE）
- 改變角色之間的權限邊界（誰能移動什麼）
- 修改 SKILL.md 的 description（觸發條件）

**動作流程：**
1. 在 `evolution-log.md` 記錄變更理由
2. 執行修改
3. 在修改的檔案頂部加入變更註記：
   ```
   <!-- evolved: YYYY-MM-DD — 新增「驗收標準必須可客觀驗證」檢查項 -->
   ```
4. 下次與人類互動時主動告知：「我在操作中對 roles/pm.md 做了一處小幅修訂，
   詳見 evolution-log.md，你要看看嗎？」

### Level 3：結構性變更（僅提議，需人類核准）

Agent 認為 skill 需要較大的改動，但不能自己執行。

**什麼算結構性變更：**
- 新增或刪除角色
- 改變看板欄位流程
- 修改角色之間的權限分配
- 加入新的 preset
- 改變 supervisor 協議的核心邏輯
- 修改 SKILL.md 主體架構

**動作流程：**
1. 在 `evolution-log.md` 記錄完整的變更提案：
   ```markdown
   ## YYYY-MM-DD — 結構性變更提案

   ### 問題
   在連續三個專案中，coordinator 角色既要執行任務又要做品質確認，
   違反了「至少兩個視角」的原則。

   ### 提議
   將 event preset 的角色從 4 個增加到 5 個，
   新增 quality-checker 角色，專責品質確認。

   ### 影響
   - 新增 templates/presets/event.md 中的 quality-checker 角色定義
   - 修改 event preset 的 roles 清單
   - kanban-format.md 的 event 範例需更新

   ### 待人類核准
   ```
2. 在下次與人類互動時提出：「我有一個關於 skill 結構的改進提案，
   記錄在 evolution-log.md，需要你看過再決定。」

## 演化紀錄檔（evolution-log.md）

這個檔案是整個演化歷史的單一來源。它會隨時間增長，agent 應該定期
回顧早期的觀察，看看哪些模式反覆出現——反覆出現的 Level 1 觀察
通常暗示需要一個 Level 2 修訂。

檔案結構建議：
```markdown
# Evolution Log

## 統計
- Level 1 觀察：N 筆
- Level 2 修訂：N 筆（已執行）
- Level 3 提案：N 筆（M 筆已核准、K 筆待核准）

## 紀錄

### YYYY-MM-DD — [Level X] 標題
（內容）

### YYYY-MM-DD — [Level X] 標題
（內容）
```

## 演化觸發時機

Agent 不需要持續檢查是否該演化。以下是自然的觸發時機：

1. **任務完成時** —— 回顧這個任務有沒有暴露流程問題
2. **Supervisor 退回時** —— 分析退回原因是否源自 skill 本身的缺陷
3. **角色切換時** —— 載入新角色時發現檢查清單不夠用
4. **專案回顧時** —— 完成一個專案後，整體檢討 skill 的適用性
5. **人類明確要求** —— 「你覺得這個 skill 哪裡可以改進？」

## 安全護欄

### 不可變更的邊界

無論什麼層級，以下內容永遠不可被演化機制修改：

- **SKILL.md 的 frontmatter**（name, description）—— 這控制觸發條件，
  誤修改會讓 skill 無法被正確啟用或被錯誤啟用
- **Supervisor 的三元判斷格式**（APPROVE / REVISE / ESCALATE）—— 這是
  系統的核心協議，改變它會破壞整個審查機制
- **本模組自身**（self-evolution.md）—— 元規則不能自我修改，
  否則護欄會被繞過

### 漂移偵測

Agent 應在每 5 次 Level 2 修訂後，回顧 evolution-log.md 並自問：

- 這些修改的方向是否一致？還是在來回擺盪？
- 修改後的 skill 是否仍然符合原始設計意圖？
- 有沒有某個角色的 checklist 膨脹到不合理的程度？

如果答案令人擔憂，應該作為 Level 3 提案交由人類判斷。

### 回滾

所有 Level 2 修訂都有 `<!-- evolved: ... -->` 標記。如果某次修改造成
問題，可以透過搜尋這些標記來定位並撤銷。搭配 git，這就是完整的
版本控制。

## 移植到其他 Skill

本模組設計為可移植。要在其他 skill 中啟用自我演化：

1. 將本檔案（`self-evolution.md`）複製到目標 skill 的 `references/` 目錄
2. 在目標 skill 的 SKILL.md 中加入一行：
   ```
   本 skill 支援自我演化。操作過程中如發現改進機會，
   請參照 `references/self-evolution.md` 的協議執行。
   ```
3. 確保 skill 目錄對 agent 是可寫入的（用於建立 evolution-log.md）

不需要修改 skill 的任何其他內容。演化模組透過約定（convention）運作，
不依賴特定的檔案結構或工具。

## 與 Hermes Agent 的整合

Hermes Agent 的可插拔記憶系統天然適合承載演化紀錄。建議：

- `evolution-log.md` 作為 Hermes 的記憶來源之一
- Hermes 的 periodic nudge 機制可以觸發「回顧演化紀錄」
- Level 1 觀察可以先寫入 Hermes 的 session memory，
  在 session 結束時合併到 `evolution-log.md`

這讓演化行為融入 Hermes 現有的記憶管理流程，而非另起爐灶。
