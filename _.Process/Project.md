# 士林電機 FA 業務戰情與報價系統 - 專案全局小本本 (Project.md)
> **最後更新時間**：2026-12-02 15:00:00 ｜ **目前版本**：`v1.1.8` ｜ **目前分支**：`main`

---

## 1. 專案核心目標與背景
- **專案名稱**：士林電機 FA 業務戰情與報價系統 (PWA 企業整合版)
- **開發目標**：
  整合過去零散的日報、報價單與目標管理流程，建構可在 **Windows 電腦、平板、手機跨裝置運行** 的統一現代化 Web 應用程式，並嚴格確保資料隔離與零寫死真實資料來源。
- **三大核心業務支柱**：
  1. **案件管理 (三層理論)**：第 1 層每日拜訪日報 (OGSM 行動) -> 第 2 層潛在商機 (CRM 機會) -> 第 3 層專案案件 (Deal 標案推進)。
  2. **報價單管理 (Append-Only 防呆)**：三段式單號 `Prefix-Seq-Rev`，修改另存新版次，嚴格禁止覆寫舊報價。
  3. **專案售價管理**：低折讓破底門檻自動連鎖帶出案件競爭情資、經銷底價與毛利審核。

---

## 2. 系統架構不可違背鐵律 (開工前必讀)
1. **資料讀寫唯一窗口**：所有資料存取（SQLite、未來公司伺服器 SQL Server Express），**100% 必須透過 `data_access.py`**，畫面 (UI) 與 API 絕不直接拼接 SQL；雲端硬碟模式則統一由 `cloud_backend/cloud_gateway.gs` 守門員強制核驗 Google 官方 Access Token 與三區白名單後放行。
2. **零寫死真實來源原則**：人員名冊、主管權限、產品標準牌價與業績目標表 100% 來自 Google 雲端試算表／雲端硬碟資料庫；程式碼嚴禁寫死密碼、金鑰、私人信箱、假名單或假業績定值。
3. **報價單 Append-Only 鐵律**：報價單一經建立，歷史版次不可抹滅。改動必須產生新版號（如 `QT-2026-0001-02`），以利溯源查核。
4. **介面純淨線條圖示 (Zero Emoji)**：參照 Windows 11 / Office Fluent 洗鍊單色 SVG 線條，**嚴禁使用彩色 Emoji 表情符號**。
5. **字型與外觀模式**：預設採用「微軟正黑體 (Microsoft JhengHei)」，支援淺色／深色／跟隨系統模式與高對比字級縮放。

---

## 3. 目前最新開發進度與成果 (v1.1.8)
- **里程碑 1：核心資料庫存取層 (`data_access.py`)**：[已完成]
  - 建立 13 張正規化資料表、三段式單號生成與 Append-Only 機制；所有 SQL 查詢（含商機 `get_crm_opportunities`）100% 收歸 `data_access.py`。
  - 移除寫死金鑰常數與測試假資料，未指定時資料庫保持純淨結構。
- **里程碑 2：Google 雲端硬碟資料庫守門員 (`cloud_backend/cloud_gateway.gs`)**：[已完成]
  - 強制透過 Google 官方 `tokeninfo` 驗證 Access Token 與 `OAUTH_CLIENT_ID` 核發對象。
  - 讀寫全面支援「北區／中區／南區」白名單分頁雙向同步、區域主管分區權限鎖定、`LockService` 排隊防撞與 `filterScoreboardGridsForScope` 個人／分區出貨明細過濾。
- **里程碑 3：三段式報價單、方案 A 牌價與資料交接**：[已完成]
  - 完成客戶主檔多聯絡人、公司發行牌價表與個人牌價表分離（方案 A）、報價單垃圾桶軟刪除與還原、在職／停用業務資料交接。
- **里程碑 4：專案售價申請單、領先指標與業績預測**：[已完成]
  - 完成專案特價申請單、三大產品線領先指標（含 28 天防呆與主管審核）、業績預測雙軌填報與 Excel 匯出。
- **里程碑 5：v1.1.8 資安加固與零寫死純淨化**：[已完成]
  - 清除前端所有寫死名單與業績數字、`?cloud_url=` 網址參數釣魚轉向防護、新增頂部「登出」一鍵清除快取按鈕、修復中南區目標表同步覆蓋問題。

---

## 4. 未來搬遷至公司伺服器 (SQL Server Express) 待辦清單
1. **更換 `data_access.py` 連線驅動**：將 SQLite 連線改為 SQL Server Express 參數化查詢，並於 `requirements.txt` 補齊對應套件。
2. **啟用內網 API 驗證**：於正式伺服器 `.env` 設定 `SHIHLIN_REQUIRE_API_TOKEN=true` 與高強度隨機 `SHIHLIN_SERVER_API_TOKEN`（及登入驗證中間層）。
3. **確認 Google Apps Script 同步部署**：每次更新 `cloud_backend/cloud_gateway.gs` 後，需於 Google Apps Script 管理部署作業建立新版本。

---

## 5. Windows 環境注意事項
1. 寫 Python 讀寫檔案一律指定 `encoding="utf-8"`。
2. 全系統與終端機輸出嚴禁彩色 Emoji，請使用 `[OK]`、`[TEST]`、`[警告]` 等純文字標籤。
3. 正式環境以 GitHub Pages（`https://faldn3-cpu.github.io/shihlin-fa-pwa/`）為主，更新後提醒使用者按 `Ctrl + F5` 強制重整清除快取。
