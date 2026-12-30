# ADRDGN Forcing — Owner 決策紀錄

以下為 Owner 在 `WO-M0-001` 正式核准的治理決策。

| 決策 | 核准內容 |
| --- | --- |
| D-M0-01 團隊分工 | STUDENT-MAIN 負責派工、獨立驗收及授權；STUDENT-DATA 負責資料來源、標籤、切分與樣本數；STUDENT-MODEL 負責基線重現、來源域校準、消融與比較；STUDENT-PAPER 負責文獻、稿件及結果核對。Owner 為範圍變更及公開分享授權人。 |
| D-M0-02 本機執行 | Codex 或 Claude 擔任 Own Worker，按當前工單限定的唯讀、寫入範圍執行並回報。 |
| D-M0-03 Git 流程 | 單一 `main` 分支、循序派工、同時間僅一個 Worker 寫入。工單成果 Commit 並 Push 至 GitHub `main`，禁止強制推送及重寫遠端歷史。 |
| D-M0-04 驗收 | STUDENT-MAIN 必須獨立從 GitHub 讀取受驗成果，核對工單要求、遠端提交與公開範圍，確認符合後判定 `PASS`。前一工單通過並獲 MAIN 授權後才可執行下一工單。 |
| D-M0-05 儲存庫 | 專案名為 ADRDGN Forcing，首次建立的公開 GitHub 儲存庫名稱為 `ADRDGN-Forcing`，位於 Owner 授權帳號下。 |
| D-M0-06 初次治理讀取 | `WO-M0-001` 首次執行時，若遠端 `main` 尚未建立，以 Owner 已核准的工單為依據，先讀取既有治理檔並保留有效規則。首次推送起，發單 Brain 每次須從 GitHub 讀取最新 `main` 的 `AGENTS.md` 並記錄基準 Commit；Worker 開工前核對基準，變更時交 Brain 重新確認。 |
| D-M0-07 公開授權 | 本次允許公開且推送的文件限 `AGENTS.md`、`ROADMAP.md`、`WORK_ITEM.md`、`DECISIONS.md`。模型程式、資料集、權重、研究結果、論文原稿、審稿原文、本機絕對路徑與憑證留在原處。治理文件的審稿需求採可公開摘要，排除審稿原文與稿件識別資訊。未來擴大公開範圍須由 Owner 另行授權。 |
| D-M0-08 進度 | M0 治理文件與四個 Brain 的角色交接已由 MAIN 驗收 `PASS`。 |
| D-M0-09 Brain 對話與共享治理 | STUDENT-MAIN、STUDENT-DATA、STUDENT-MODEL、STUDENT-PAPER 分別使用獨立對話，並以 GitHub `main` 上的最新治理文件為共用依據。角色確認及交接屬 M0 的獨立交付與驗收項目。公開治理文件記錄角色與狀態，省略私有對話連結。 |
| D-M1-01 盤點進度 | HUST 與 CWRU 資料盤點均已通過 MAIN 技術驗收。M1 已完成遠端驗收並結案。 |
| D-M2-01 改善順序 | 先修正資料產製、切分與評估協定，完成來源域選模及基線驗證後再進行模型架構優化。 |
| D-M2-02 協定鎖版 | Owner 核准 Data Protocol v1.0，保留 HUST 全段有效訊號並採互斥時間區段切分。稿件須揭露此限制，不得據此主張已驗證跨實體軸承泛化。M4 以新增資料集及複雜工況補強外部驗證。 |
| D-M2-03 資料產製進度 | CWRU 與 HUST 資料產製均已通過驗收，M2 資料修正階段完成。 |
| D-M2-04 模型交接 | 唯讀稽核及補件已通過驗收，執行期資料隔離仍待驗證。 |
| D-M2-05 分階段改善 | Owner 核准 WO-M2-MODEL-002 至 WO-M2-MODEL-006 分五階段執行。各階段須逐張驗收及授權。 |
| D-M2-06 修正規格鎖版 | Owner 核准 ADRDGN Model Correction Specification v1.0 及 M-01 至 M-20 裁定。規格設計驗收通過，實作效果待驗。資料隔離須獨立驗證。 |
| D-M2-07 資料整合阻塞處理 | WO-M2-MODEL-003 曾因來源限定讀取無法證實而暫停。WO-M2-DATA-004 已完成私人離線封裝與等值驗證。完整資料讀取授權僅限該離線作業。 |
| D-M2-08 儲存規格與整合 | Derived HDF5 Storage v1.0 已鎖版。Owner 核准依 WO-M2-MODEL-003-EXT-01 恢復來源域整合。正式 Loader 的隔離驗收與後續模型執行期驗證分開進行。 |
| D-M2-09 ISO-06 方案 B | Owner 核准研究資料隔離為必要驗收條件。底層儲存隔離獨立追蹤，既有異常與未分類事件保留，實體 byte 隔離未通過驗收。若底層事件影響研究資料隔離判定，仍須阻塞。EXT-02 限合成補驗，正式重驗由 MAIN 另行裁定。 |
| D-M2-10 正式來源重驗 | Owner 採認 EXT-02 受驗合成配置。EXT-03 先核對參考 FFT 偏差及正式路徑停用額外處理的證據，再依方案 B 以兩種 CPU 載入模式重驗來源隔離。正式驗收仍待完成。 |
| D-M2-11 執行設備 | Owner 指定模型執行使用 GPU。EXT-03 僅測試資料載入，未授權訓練、推論或真實目標測試。 |

後續決策變更須可追溯至 Owner 授權，經正式工單執行並由 STUDENT-MAIN 獨立驗收。
