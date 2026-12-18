# 郭样鋐

會計師、CFP® 持證人，在銀行財富管理部擔任家族傳承顧問，專注於高資產家族的遺產及贈與稅、信託與保險傳承，以及家族辦公室規劃。

以 Claude Code 為主、搭配 Codex 與 Antigravity，在自己的電腦上建置一套 AI agent 系統，查證用的稅務與不動產資料庫也都建在本機，離線就能查：

- 本機資料庫：財政部各稅法令函釋 5,300 則全文索引、內政部實價登錄（101 年起）約 640 萬筆、22 縣市歷年公告土地現值與公告地價約 1.5 億筆、經濟部商工登記董監事資料約 150 萬筆，以及自行查證整理、每條附法規或函釋出處的信託、跨境傳承、保險、不動產估價四套知識庫
- 用自訂 skills 把稅務試算、法規查證、文件產出與審稿寫成固定流程，模型照流程做、照標準交件
- 用 hook 在每次寫檔、執行指令時自動把關，例如簡體字檢查、防止誤刪檔案
- 重要文件交給不同廠牌的模型各自從頭核對數字與法條，再由我判斷採用哪些意見
- 整套規則與工具有 480 多題回歸測試，每次修改後重跑，確保舊功能沒有被改壞

這裡放的是從這套系統整理出來、可以公開的作品。

## 作品

| 作品 | 說明 |
|---|---|
| [zh-tw-simplified-check](https://github.com/yoyo8462/zh-tw-simplified-check) | 繁體中文文件的簡體字檢查工具：支援 Markdown、Word、PowerPoint、Excel，可當 Claude Code hook 在寫檔後自動檢查。 |
| [tw-citation-check](https://github.com/yoyo8462/tw-citation-check) | 給 AI agent 用的法規引用核對技能：交件前逐項核對文件裡的條號與稅務金額，法條只查全國法規資料庫。 |
| [ai-usage-report](https://github.com/yoyo8462/ai-usage-report) | AI 使用行為分析工具：讀本機 Claude Code、Codex、Antigravity 的對話紀錄，產出使用等級、使用風格分型與改善建議。改寫自開源專案 ai-level-check，修正排程、subagent 與 AI 驅動測試的分類錯誤，並新增排程漏跑檢查。 |

## 聯絡

[LinkedIn](https://www.linkedin.com/in/fendenkuo/)

所有作品為個人作品，與任職機構無關；各作品的適用範圍與限制，請見該作品的說明。
