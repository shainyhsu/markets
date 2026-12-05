# 01_CURRENT_STATE.md（SSSM 語義狀態空間快照）

- 最後更新：2026-12-05 21:47（台灣時間）

## 1. 逐字任務目標（Verbatim Objective & Done Criteria）

- 當前唯一原子任務：加自動檢查（CI）。Shainy 2026-12-05 20:53 逐字：「逐一排序修正。」（20:31 盤點的弱點 2）。2026-12-05 21:47 合併上線（PR #4；Shainy 21:36 逐字「合併」）。
- 完成驗收條件：CI 在 PR 上通過；網頁不變；一個分支、一個 PR（#4），Shainy 說合併才合併。
- 前一任務：MWG 修正。Shainy 2026-11-25 08:04 逐字：「開始修正，在不改變或降低安全、ui、計算、效能的前提下（可變好，不可變差）。」
- 前一任務驗收條件：畫面與結果不變（main 與分支逐字、逐像素比對）；外部腳本雜湊與 npm 原檔一致；一個分支、一個 PR，Shainy 說合併才合併。

## 2. 已驗證事實（Verified Facts）

- 版本：V21（2026-11-25 09:35）；2026-12-05 加的 CI 只給開發者，不加版本行。〔程式碼核對〕
- 價格資料：Binance 現貨與合約 REST（api.binance.com/api/v3/、fapi.binance.com/fapi/v1/）與 WebSocket（stream.binance.com、fstream.binance.com）；connectWebSocket()、fetchKlines()。〔程式碼核對〕
- Chart.js：V19 載入未鎖版本的 https://cdn.jsdelivr.net/npm/chart.js（2026-11-25 解析為 4.6.2 的 dist/chart.umd.min.js）；V20 改鎖同一檔案並加 SRI，位元組相同，sha384 與 npm 套件原檔一致。〔雜湊比對〕
- 狀態存 localStorage：btc_lang、live_symbol、live_tz、theme；無 Service Worker、manifest、IndexedDB。〔程式碼核對〕
- 圖表十字線拖曳用 mouse 與 touch 兩套事件（setupCrosshair() 內），未用 Pointer Events。〔程式碼核對〕
- 自動檢查（CI）：.github/workflows/check.yml＋.github/scripts/syntax.mjs、smoke.mjs，7 個 repo 檔案相同，內容見總首頁 repo .ai/01。開頁測試擋掉 Binance REST 與 WebSocket；fetchKlines() 失敗時 console.error 的「Failed to fetch」不算錯。〔GitHub Actions 實測〕

## 3. 未驗證想法與待確認假設（Unverified，不得當作已實作）

- 待 Shainy 指定。

## 4. 已套用變更與下一步唯一動作（Applied Changes & Immediate Next Action）

- 已修改檔案（2026-11-25，09:01 合併上線）：index.html（Chart.js 鎖 4.6.2＋SRI；螢幕閱讀器用的隱藏 h1 由 clip: rect() 改 clip-path: inset(50%)）、README.md、CHANGELOG.md（V20）、AGENTS.md（Popover 說明、改指向 .ai/）、新建 .ai/00–02。
- 已修改檔案（2026-11-25，09:35 合併上線）：index.html（開頁腳本與切換鈕同步 `<meta name="color-scheme">`）、README.md、CHANGELOG.md（V21）。
- 已修改檔案（2026-12-05，21:47 合併上線，PR #4）：新增 .github/（CI）；網頁、README、CHANGELOG 不變（只給開發者，無版本行）。
- 下一步唯一動作：待 Shainy 指定。
