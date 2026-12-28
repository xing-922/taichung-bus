# taichung-bus

台中公車追蹤 App 的熱更新檔案（GitHub Pages）。

App 開啟時讀 manifest.json，版號比目前新就下載 index.html／app.js／app.css／master-ui，
驗 sha256 後套用；失敗退回內建版。原生部分更新仍需新 APK。
