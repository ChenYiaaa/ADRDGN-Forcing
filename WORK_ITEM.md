# ADRDGN Forcing — 工單與驗收紀錄

## WO-M0-001

- Owner 授權：M0 治理規劃已正式批准，允許建立 Owner 帳號下的公開儲存庫 `ADRDGN-Forcing`，提交與推送四份治理文件。
- 執行者：MAIN Own Worker（Codex）。
- 責任與交接：STUDENT-MAIN Brain 獨立審查、判定 `PASS` 及授權下一工單。
- M0 狀態：`PASS`。STUDENT-MAIN 已獨立驗收四份治理文件及角色交接，受驗提交為 `2e8f8470b007f9b334d337154d3ec73c7f51afc6`。
- 唯讀範圍：確認 Owner 指定專案根目錄、Git 狀態、既有治理檔；依工單核對 GitHub 帳號及遠端狀態。
- 寫入範圍：以下四份治理文件、Git 初始化與提交所需的儲存庫中繼資料、此次核准的 GitHub 公開儲存庫。
- 四份交付物：`AGENTS.md`（團隊分工、邊界與 Git 規則）、`ROADMAP.md`（M0–M5）、`WORK_ITEM.md`（工單及驗收紀錄）、`DECISIONS.md`（Owner 決策）。
- 公開範圍：僅四份治理文件。模型程式、資料集、權重、研究結果、論文原稿、審稿原文、本機絕對路徑與憑證留在原處。

### M0 角色確認及交接紀錄

依 STUDENT-MAIN Brain 本次補件工單提供的確認事項，MAIN 已驗證遠端 `main`、首次提交及四份治理文件。補件基準 Commit 為 `ca062426125bd7b17797f1fe291daaa45754868b`。角色與狀態紀錄如下：

| Brain | 角色確認狀態 | 下一步 |
| --- | --- | --- |
| STUDENT-MAIN | `CONFIRMED` — MAIN 已確認角色 | 負責 M2 各工單驗收及交接。 |
| STUDENT-DATA | `READY` — 已各自回報 `BRAIN_READY_RETURN` | 資料產製、衍生封裝及等值驗證均已通過驗收。 |
| STUDENT-MODEL | `READY` — 已各自回報 `BRAIN_READY_RETURN` | 依 MODEL-005 先驗收合成流程，再執行受限來源域測試。 |
| STUDENT-PAPER | `READY` — 已各自回報 `BRAIN_READY_RETURN` | 等待 MAIN 正式授權；寫入稿件的研究數字須先經 MAIN 驗收。 |

四個 Brain 的角色設定指令見 `AGENTS.md`。公開紀錄採角色與狀態摘要，私有對話連結依 Owner 授權留於原處。

### 驗收條件

1. 確認專案根目錄、Owner 帳號與全新 Git 歷史，保留仍有效的既有治理規則。
2. 四份文件完整覆蓋工單要求；M1 記錄 `HOLD / NOT_DISPATCHED`。
3. `main` 首次提交訊息為 `chore(M0): initialize AI team governance and roadmap`。暫存前逐檔加入，提交前核對 `git diff --cached --name-only`、`git diff --cached`，只有獲准的四份文件。
4. GitHub 儲存庫公開，`origin` 指向該儲存庫；成功推送 `main`。從 GitHub 取得遠端 `refs/heads/main` 的完整提交 ID，須與本機 HEAD 一致，核對遠端提交文件清單與四份文件內容。
5. Worker 如實回報執行狀態、退出碼、完整提交 ID、提交原始內容的 SHA-256、固定版本連結及遠端核對結果。STUDENT-MAIN Brain 自行從 GitHub 讀取並審查受驗內容及公開範圍後，才能判定 `PASS`。
6. M0 角色確認與交接為獨立驗收項目：MAIN 審查四份角色設定指令、確認自身角色、核對 DATA／MODEL／PAPER 各自 `READY` 回報及後續開工條件。補件新增 Commit 並推送至 `main`，保留首次提交，禁止 amend 或強制推送。由 MAIN 從 GitHub 獨立審查受驗治理補件後裁定 M0。

### STOP_IF

- 根目錄或 Owner 帳號無法確認、所在目錄屬其他 Git 專案、首次初始化已有提交歷史或不同 origin、首次建立時同名 GitHub 儲存庫已存在、補件開工前遠端基準 Commit 已變更。
- 既有治理規則有衝突、必須覆蓋既有工作才能繼續、暫存範圍含未獲准文件或內容。
- GitHub 無法存取，或建立、推送、遠端 SHA／檔案內容驗證失敗。
- 遇上述狀況回報 `BLOCKED`，保留本機工作，記錄遠端是否已建立與是否已推送，交 STUDENT-MAIN 裁定。

## WO-M1-DATA-001

- 盤點驗收：`PASS`。STUDENT-MAIN 已核對 DATA 的私下交付。範圍涵蓋資料來源與類別、切窗及分割、任務映射與歷史結果核對。
- 後續改善：追蹤產製版本與正規化差異、評估視窗重疊影響，並以來源域選模重建基線。改善成效待後續實驗驗證。
- 責任 Brain：STUDENT-DATA，派工及驗收授權由 STUDENT-MAIN 負責。
- 先決條件：M0 遠端獨立驗收 `PASS` 並取得 MAIN 正式授權；發單前讀取 GitHub `main` 最新 `AGENTS.md` 並記錄基準 Commit。
- 範圍：HUST 類別映射與資料切分的唯讀盤點；只讀 Owner 指定的 HUST 資料索引、讀取程式、實驗設定及相關結果。正式工單須列出實際許可路徑及交付方式。
- 盤點欄位：9→5 類映射、重度故障去向、512 點視窗的實際步長、來源域剩餘 20% 的用途，以及可追溯的標籤與切分樣本數。
- 證據：記錄可追溯位置（如經授權的檔案相對路徑、程式位置、設定鍵或結果索引）與核對依據；無法確認的欄位記錄 `UNVERIFIED`。
- STOP_IF：基準 Commit 變更、資料路徑未獲授權、證據矛盾或不可取得；由 Brain 裁定後續。

## WO-M1-DATA-002

- 盤點驗收：`PASS`。STUDENT-DATA 完成 CWRU 資料與任務盤點及兩次補件。STUDENT-MAIN 已核對私下交付的分割、資料重用、歷史評估及逐任務統計紀錄。
- 待追蹤：補存私有搜尋索引、追溯歷史版本、統一統計精度與顯示規則。未能確認的項目保留 `UNVERIFIED`。

## M1 結案與 M2 交接

- M1 盤點驗收為 `PASS`，範圍限資料盤點及問題辨識。資料修正與評估協定的有效性待 M2 驗證。
- MAIN 已完成 M1 結案提交的遠端核對，M2 進行中。依序核對訊號與切分、驗證來源域選模與校準、建立可追溯基線。保留逐類評估所需紀錄於本機。

## WO-M2-DATA-001

- 協定設計驗收為 `PASS`。Owner 已核准 Data Protocol v1.0 鎖版。範圍為資料產製、防洩漏與驗證規格，實際產製與測試另案驗收。
- 待追蹤事項包括訊號來源、分割及重用查核、樣本追溯和來源域選模的存取紀錄。

## WO-M2-DATA-002

- CWRU 資料產製驗收為 `PASS`。MAIN 已審查私人補件，核對樣本數、任務、重建與數值驗證紀錄，以及歷史檔案的雜湊清單。
- 驗收範圍限資料產製。採集身分與跨檔部分訊號共享仍為 `UNVERIFIED`。訓練、校準與選模期間的目標資料存取須由 MODEL 另行驗證。

## WO-M2-DATA-003

- HUST 資料產製驗收為 `PASS`。MAIN 已核對私人報告中的來源、切分、任務、數值驗證、重建及檔案保護紀錄。M2 資料修正階段完成。
- 採集身分及跨檔部分訊號共享仍為 `UNVERIFIED`。模型執行期間的資料存取仍待驗證。

## WO-M2-MODEL-001

- 唯讀稽核交付及補件驗收為 `PASS`。MAIN 已核對公式、程式證據與訓練流程。原始模型正確性尚未核准，實際資料存取仍待執行期驗證。

## M2 模型後續工單

| 工單 | 改善項目 | 開工狀態 |
|---|---|---|
| WO-M2-MODEL-002 | 制定 Triplet Loss、一致性篩選、Adam、CORAL、H-score、批次大小、來源域選模及校準的修正規格與驗收條件 | `PASS`，規格 v1.0 已鎖版 |
| WO-M2-MODEL-003 | 在獨立工作區實作新版 Loader、資料角色隔離、Pooled／Macro 評估及單元測試 | `PASS`，已結案，限受驗配置 |
| WO-M2-MODEL-004 | 依 v1.0 修正模型核心與介面，執行 GPU 合成單元測試 | `PASS`，已結案，限受驗配置 |
| WO-M2-MODEL-005 | 實作來源域選模、校準與權重保存，驗證執行期資料存取 | Owner 已核准，遠端驗收後由 MAIN 派發 |
| WO-M2-MODEL-006 | 重建並驗收修正版 ADRDGN 基線 | `HOLD` |

## WO-M2-DATA-004

- 封裝及逐樣本等值驗收為 `PASS`。MAIN 依 DATA Brain 回報及 Owner 核准採認技術驗收結果。Owner 核准 Derived HDF5 Storage v1.0 鎖版。
- 儲存層預檢通過，完整資料讀取權限未延伸至模型端。既有資料、模型、程式及測試成果須保留。

## WO-M2-MODEL-003-EXT-01

- `BLOCKED`。保留功能與回歸證據。已回報底層讀取異常，跨任務隔離及未授權數值陣列零物化尚待證實。原路徑維持停用，重驗限 EXT-03 授權範圍。

## WO-M2-MODEL-003-EXT-02

- Owner 採認 R-01 至 R-05 技術驗收為 `PASS`，僅限受驗合成配置。保留額外參考 FFT 的執行偏差紀錄，分支已由 EXT-03 核對。

## WO-M2-MODEL-003-EXT-03

- `PASS`。Owner 採認 MAIN 對正式重驗及適用回歸案例的驗收。父工單已解除阻塞並結案。
- ISO-06 Level 1 僅涵蓋受驗來源限定讀取、樣本與標籤一致性、跨任務隔離、未授權數值陣列零物化及目標域零開檔。受驗配置逐任務重建 Dataset 與 DataLoader，固定 `persistent_workers=False`，禁止跨任務資源重用。
- 保留三項改善紀錄。Level 2 底層異常與未分類事件繼續追蹤，實體 byte 隔離未獲採認。既有參考 FFT 限合法合成資料核對，未改變輸出，正式重驗已停用額外前處理。原回歸清單與適用案例的差額待逐項對照。

## WO-M2-MODEL-004

- `PASS`。Owner 採認受驗 GPU 合成配置的模型核心正確性並核准結案。尚未驗證正式資料性能。
- 逐 Anchor 的 Mining Index 與初次 Adam Resume 偏差原因仍未確認。MODEL-005 補強索引追溯及連續執行與恢復執行的一致性驗證，保留原始紀錄。

## WO-M2-MODEL-005

- MAIN 遠端驗收及派工後，先以 GPU 完成合成資料全流程驗收，涵蓋來源域選模、AutoRadius 校準、Checkpoint、Resume、Logging 及 CHECK-14。合成驗收未通過時不得開啟正式資料。
- 通過後只允許 CWRU、HUST 各選 K=2、3、4 各一個代表任務，共六項來源域 Smoke Test，每項累計最多 100 次更新。限該任務授權的來源訓練與驗證資料。
- 模型運算限 GPU，禁止 CPU 降級。保留已驗收資料、Loader、模型架構及歷史成果。禁止存取真實 Target Test、使用目標標籤選模、正式超參數搜尋及完整基線實驗。
- 完整基線與正式目標評估須由 MODEL-006 另行授權。MODEL-006 及 PAPER 交接維持 `HOLD`。

## Worker 回報格式

後續工單沿用此格式，替換工單 ID、退出碼及證據；不適用的步驟記錄 `NOT_RUN`。

```text
TYPE: BOUNDED_WORK_ORDER_RETURN
WORK_ITEM_ID: WO-M0-001
STATUS: WORKER_COMPLETED | BLOCKED
ACCEPTANCE: PENDING_MAIN_ACCEPTANCE
EXIT_CODE_GIT_INIT: <實際值或 NOT_RUN>
EXIT_CODE_GIT_ADD: <實際值或 NOT_RUN>
EXIT_CODE_GIT_COMMIT: <實際值或 NOT_RUN>
EXIT_CODE_GITHUB_CREATE: <CLI 實際值或工具回傳狀態>
EXIT_CODE_GIT_PUSH: <實際值或 NOT_RUN>
EXIT_CODE_REMOTE_VERIFY: <CLI 實際值或工具回傳狀態>
LOCAL_COMMIT_SHA: <git rev-parse HEAD 的完整提交 ID>
REMOTE_MAIN_SHA: <GitHub main 的完整提交 ID>
COMMIT_SHA256: <git cat-file commit HEAD 原始位元組的 SHA-256 十六進位摘要>
GITHUB_REPO_URL: <公開儲存庫連結>
GITHUB_MAIN_URL: <main 分支連結>
GITHUB_COMMIT_URL: <Commit 永久連結>
REMOTE_FILE_URLS: <四份文件固定版本連結>
REMOTE_VERIFICATION: <提交 ID、檔案清單及內容核對結果>
BLOCKER: <失敗步驟、原因及本機／遠端狀態；無則 NONE>
NEXT_WORK_ITEM: <下一工單 ID 與狀態>
RETURN_TO: STUDENT-MAIN Brain
```

SHA-256 以保留原始位元組的方式計算。遠端版本比對使用 Git 提交 ID，SHA-256 為附加摘要證據。

## Brain 獨立驗收格式

```text
TYPE: BOUNDED_WORK_ORDER_ACCEPTANCE
WORK_ITEM_ID: <受驗工單 ID>
ACCEPTED_BY: STUDENT-MAIN Brain
BASELINE_COMMIT_SHA: <工單基準；首次 M0 為 NOT_APPLICABLE>
REMOTE_MAIN_SHA: <自行從 GitHub 讀取的完整提交 ID>
REVIEWED_COMMIT_SHA: <受驗提交的完整 ID>
REMOTE_EVIDENCE: <GitHub 固定版本連結與實際讀取的成果>
REQUIREMENT_CHECKS: <逐項驗收條件及核對證據>
PUBLIC_SCOPE_CHECK: <遠端檔案與內容是否符合 Owner 授權>
ACCEPTANCE: PASS | FAIL | BLOCKED
FINDINGS: <問題、未確認項目與所需處置；無則 NONE>
NEXT_WORK_ITEM: <下一工單 ID 與狀態>
MAIN_AUTHORIZATION: <AUTHORIZED | HOLD / NOT_DISPATCHED>
```

Brain 必須直接從 GitHub 查核成果，通過驗收並取得 MAIN 授權前不得啟動下一 Worker。
