# ADRDGN Forcing — 團隊治理規則

## 角色與權限

| 角色 | 責任 |
| --- | --- |
| Owner | 批准研究與工單範圍變更、授權公開分享。 |
| STUDENT-MAIN Brain | 制定及派發工單、安排循序執行、獨立驗收、授權下一工單。 |
| STUDENT-DATA Brain | 核對資料來源、標籤、資料切分及各類樣本數。 |
| STUDENT-MODEL Brain | 負責基線重現、來源域校準、消融及方法比較。 |
| STUDENT-PAPER Brain | 負責文獻、稿件與研究結果數字核對。 |
| Own Worker（Codex 或 Claude） | 在本機依當前工單指定範圍執行、提交及回報證據，等待 Brain 驗收。 |

## 工單與存取邊界

- `WO-M0-001` 的唯讀範圍限專案根目錄確認、Git 狀態及既有治理檔。可寫入範圍為 `AGENTS.md`、`ROADMAP.md`、`WORK_ITEM.md`、`DECISIONS.md`、Git 初始化與提交所需的儲存庫中繼資料，以及此次獲准的 GitHub 公開儲存庫 `ADRDGN-Forcing`。
- 後續 Worker 只能讀取當前工單指定的路徑，只能寫入工單列出的檔案，範圍變更須經 Owner 授權。
- M1 首張資料工單的唯讀範圍限定 Owner 指定的 HUST 資料索引、讀取程式、實驗設定及相關結果。其實際路徑須於正式派工時指定，證據附可追溯位置，無法確認的欄位標為 `UNVERIFIED`。
- 本次公開內容限四份治理文件。模型程式、資料集、權重、研究結果、論文原稿、審稿原文、本機絕對路徑與憑證留在原處。擴大公開範圍須由 Owner 另行授權。

## 強制 Git 治理規則

1. 每次後續派工前，發單 Brain 必須從 GitHub 讀取 `main` 最新的 `AGENTS.md`，在工單記錄基準 Commit，並要求 Own Worker 遵守。Worker 開工前核對遠端 `main` 與工單基準，若已變更，先交 Brain 重新確認。
2. `WO-M0-001` 是首次建立遠端治理文件的工單。遠端 `main` 尚未存在時，依 Owner 已核准的本工單執行。首次推送後啟用遠端規則。
3. 專案只使用 `main`，依工單順序開發。同一時間只允許一個 Worker 寫入。Worker 完成後必須將成果 Commit 並 Push 至 GitHub `main`，禁止強制推送或重寫遠端歷史。
4. STUDENT-MAIN Brain 必須從 GitHub 實際讀取並審查受驗成果，確認符合工作單要求才能回報 `PASS`。Worker 回報、終端截圖及本機 Git 狀態可供核對，驗收依據須包含 GitHub 遠端實際內容。
5. 前一工單尚未通過 Brain 驗收及取得 MAIN 授權前，下一個 Worker 不得開始。
6. 若 GitHub 無法存取、儲存庫建立或推送失敗，或無法驗證遠端 SHA 與檔案內容，須回報 `BLOCKED`。保留已完成的本機工作，並記錄是否已建立遠端儲存庫及是否已推送。

## 提交與驗收

- 逐檔暫存工單允許公開的文件，禁止 `git add .` 或 `git add -A`。提交前檢查暫存文件清單與完整差異，核對授權公開範圍。
- Worker 推送後核對本機 HEAD 與 GitHub `refs/heads/main` 的完整提交 ID、遠端提交檔案清單及內容，回報固定版本連結與證據。獨立驗收由 STUDENT-MAIN Brain 執行。
- 工單回報與驗收格式見 `WORK_ITEM.md`。
