# 台中公車追蹤

搜尋任意台中公車路線、收藏常用站牌、看即時到站時間的 Android App，含桌面小工具。

**[下載 APK](https://github.com/xing-922/taichung-bus/releases/latest/download/taichung-bus.apk)**　·　[網頁版](https://xing-922.github.io/taichung-bus/)　·　[Releases](https://github.com/xing-922/taichung-bus/releases)　·　[更新紀錄](CHANGELOG.md)

> 目前 APK 版本 **0.1.6**；安裝後第一次開啟會自動熱更新網頁部分到 **0.1.10**，不用重裝。

## 功能

- **任意路線搜尋**
  - 官方目錄 397 條路線，含 86E、70A、黃1、12延等字母／中文路線
  - 輸入號碼或名稱，候選清單點選，不用背完整路線名
- **即時到站**
  - 每站到站時間只標分鐘，含下一班車牌與末班車標示
  - App 開著時每 10 秒自動更新，右上角「更新」可馬上刷新
  - 連不上時保留上次資料，並顯示連線狀態與最後更新時間
- **我的站牌**
  - 收藏常用站牌，一打開就看得到
  - 收藏存在手機本機，App 與桌面小工具共用
- **桌面小工具**
  - 黑色緊湊版面，顯示收藏站牌（長按星號拖曳排序）的即時到站
  - 約每分鐘自動更新，點 ↻ 馬上更新，點其他地方開啟 App
  - 可在 App 內關閉自動更新，比較省電
- **熱更新**
  - 網頁部分（介面與功能）開啟 App 時自動檢查更新，驗證通過才套用
  - 更新失敗會退回內建版，不會因為更新壞掉就打不開

## 下載與安裝

1. 到 [Releases](https://github.com/xing-922/taichung-bus/releases/latest) 下載 `taichung-bus.apk`（或點上方「下載 APK」直接下載最新版）
2. 點下載好的檔案安裝
3. 第一次安裝會跳「不明來源」或「封鎖安裝」提示，允許這次安裝即可
   - 這是因為 APK 不是從 Google Play 下載的，不是檔案有問題
4. 安裝後開啟 App，第一次會自動套用最新熱更新

系統需求：Android 8.0 以上。

不想安裝也可以直接用 [網頁版](https://xing-922.github.io/taichung-bus/)，功能相同，差別是沒有桌面小工具。

## 使用方式

- **我的站牌**：收藏的站牌與到站時間，點星星取消收藏
- **搜尋路線**：輸入路線號碼或名稱 → 選路線 → 選去程／回程 → 點站牌旁的星星收藏
- **桌面小工具**：在桌面長按 → 小工具 → 找「台中公車」放上桌面

## 資料來源

即時資料來自臺中市政府交通局「台中公車即時動態資訊」官方網站的公開 GraphQL 端點
（`https://citybus.taichung.gov.tw/ebus/graphql`，免金鑰、免登入）。

本專案為非官方工具，與臺中市政府交通局無關；到站時間以官方資料為準，
班次少或未發車的路線可能顯示發車時間或「未發車」，這是官方資料本身的狀態。

## 隱私

- 不用註冊、不用登入，沒有帳號系統
- 收藏站牌與上次搜尋的路線只存在手機本機
- App 只連兩個地方：交通局即時資料端點、GitHub Pages 熱更新檔案
- 只用網路權限，沒有定位、通訊錄等其他權限

## 這個倉庫放什麼

這個倉庫同時是 App 的熱更新來源（GitHub Pages）：

- `index.html`／`app.js`／`app.css`／`master-ui/` — App 與網頁版共用的介面
- `manifest.json` — 熱更新版號與每檔的 sha256，App 下載後驗證通過才套用
- `CHANGELOG.md` — 更新紀錄

原生部分（桌面小工具、權限、Java 外殼）更新仍需新版 APK，會放在
[Releases](https://github.com/xing-922/taichung-bus/releases)。

## 授權

介面使用 [Master UI](https://css.master.co/)（@master/ui 2.4.0，MIT 授權），
授權全文在 [`master-ui/LICENSE.txt`](master-ui/LICENSE.txt)。
