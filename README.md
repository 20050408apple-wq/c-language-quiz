# C 語言關鍵詞是非問答小遊戲

這是一個純前端網站，可使用 GitHub Pages 免費部署。

## 本機預覽

直接以瀏覽器開啟 `index.html` 即可使用單人模式。多人模式需要網路連線至 MQTT WebSocket Broker。

## GitHub Pages 部署

1. 在 GitHub 建立一個新的 Public repository（例如 `c-language-quiz`）。
2. 將 `index.html` 與本檔案上傳至 repository 根目錄。
3. 開啟 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/ (root)`，按 **Save**。
6. 等待 GitHub Pages 部署完成，網站網址通常為 `https://你的GitHub帳號.github.io/c-language-quiz/`。

## 注意

- Tailwind CSS、MQTT.js 與 Google Fonts 使用 CDN，首次載入需有網路。
- 多人模式使用預設的 MQTT WebSocket Broker；公開 Broker 不適合傳送敏感資料。