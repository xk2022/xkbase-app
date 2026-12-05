# AI 協作指引

- 工作前閱讀本庫 README 與任務相關文件；保留既有產品、工程與授權規則，以及使用者尚未提交的變更。

## 待辦回報給執行總管

適用於本儲存庫的 AI 工作；由當次主 AI 擔任執行總管，整合各職能回報。

- 在接手、實質進展、受阻／解除阻礙、範圍或期限變更、交付與交接時回報。唯讀詢問只讀取與回答，不因回報規則自行改寫任務。
- 每個可驗收成果沿用一張主要 Issue；剩餘待辦與證據更新於原任務，不在管理中心複製成第二張產品任務。尚無 Issue 時先找既有工作包／交接；具體工作獲授權後才建立主要 Issue，候選工作維持待核准。
- 回報包含：專案／工作包、主要來源連結、任務狀態（待辦／執行中／受阻／完成）、已授權範圍與依據、負責職能、剩餘待辦與下一步、阻礙與解鎖條件、完成證據與未驗證項目、來源日期與本次查核日期／時區、需使用者決策，以及已排定的日曆事件或未排定／未同步原因。
- 無法確認進度時標示「狀態未確認」並保留原狀態，不把未知當成完成或新增第五種任務狀態；沒有實際查核不得宣稱無待辦。關閉任務只代表該交付範圍完成，後續候選另列。
- 執行總管依主要任務、相關 open／closed Issues、PR、檔案及驗證結果查核；其他 Agent 的摘要、文件勾選或合併紀錄不足以單獨證明全部驗收完成。
- 共用流程見 [待辦回報規範](https://github.com/xk2022/codex/blob/main/REPORTING.md)。該管理中心為私人範圍，沒有存取權時仍依本地欄位回報並說明限制；不得將私人公司資料、客戶原始資料或憑證複製至公開儲存庫。
- 研究、開發、驗收 Agent 按任務啟動並回報主 AI，角色不代表常駐執行。執行或接手時才更新／讀取，不承諾背景監看或跨對話自動推送；本規則不核准候選產品開工、正式部署或變更原有工程與授權界線。


<!-- INFRA-002-ALIGN:BEGIN -->
## XK SYSTEM 公司規範與一次性對齊
公司唯一正式規範：[SSOT](https://github.com/xk2022/xplore-kaleidoscope/tree/main)、[AGENTS](https://github.com/xk2022/xplore-kaleidoscope/blob/main/AGENTS.md)、[XK-DOC-0046](https://github.com/xk2022/xplore-kaleidoscope/blob/main/06_engineering/development-workflow.md)、[XK-DEC-0005](https://github.com/xk2022/xplore-kaleidoscope/blob/main/10_decisions/2026-12-06.md)。每次 AI 任務啟動按需讀取最新適用規範；衝突以公司最新核准決議為準，保留個案安全、驗收及發布阻擋。

一次性任務 INFRA-002-ALIGN：`PENDING_ON_NEXT_AI_SESSION`。下次 AI 工程任務啟動時，按本庫類型最小範圍確認分支、Workflow、部署來源及 GitHub 保存，依 V7 對齊；若涉及重大遷移、授權不明或發布風險，先請負責人決定。不得全專案掃描、無關重構、非必要測試、未授權部署或採購。安全保存工作分支並讀回 SHA，完成後將本段狀態改為 COMPLETED 並附 Commit/PR；不重複執行，日後僅按規範實質更新或發現衝突修正。
<!-- INFRA-002-ALIGN:END -->
