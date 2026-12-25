---
name: training-system
description: 用 Training System 把內訓案例整理為 SCORM 課程、情境測驗和分開追蹤的出席、完課、考核紀錄。
---

# Training System · 設計一門能驗證工作判斷的內訓課

[自由工坊技能書](https://freetwai.github.io/skills/training-system/) · [試做交班課](https://teddashh.github.io/Training-System/demo/?lang=zh-TW&course=handover) · [原始碼](https://github.com/teddashh/Training-System)

## 你要準備的資料

一個要做判斷的工作場景、一份已去識別的原始紀錄、一條由負責人核定的判斷規則。缺資料時列出待確認項目，不自行補造核准紀錄。示範站只用模擬資料。

## 教材與考試

1. 先讓學員看見衝突。交班工單 A17 寫 120 件，3 號推車上只有 108 件。請學員找出剩下的件數、位置與品管狀態。把逐一核對工單、位置、數量及放行紀錄寫成檢核表。
2. 在 Studio 編排一節示範、一節判斷練習和一節工作檢核。提供答錯時回看的原始紀錄，讓學員能說出依據。另存 SCORM 教材，將練習與計分試卷分開。
3. 另擬一張工單，改變件數或加入重工品。題目要求選擇處置並解釋原因。每題記下評分依據和對應的複習單元。請負責人審核後再發布。不要拿公開的示範試卷做正式考核。

## 交付與驗收

- 交付三節教材、工作檢核表、一份獨立試卷草稿與對應的複習表。使用者只要教材時，交付草稿即可。
- 用模擬學員驗證三種狀態，包括出席但未完課、完課未及格、通過必考。逐一核對點名紀錄、學習歷程及成績，不能由單一數字推定資格。
- 自架或處理正式人員紀錄前，先確認組織權限、資料範圍與管理者同意。

[繁中操作與部署說明](https://github.com/teddashh/Training-System/blob/main/docs/README.zh-TW.md) · [固定版本](https://github.com/teddashh/Training-System/tree/68e365c9a2603fdb9ef786dea14f5f1ae645d8e4)

新程式碼採 BSD 3-Clause。上游程式碼沿用原授權，請保留 [LICENSE](https://github.com/teddashh/Training-System/blob/main/LICENSE) 和 [第三方聲明](https://github.com/teddashh/Training-System/blob/main/THIRD_PARTY_NOTICES.md)。
