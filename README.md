# 街頭傳奇 5v5 3D

瀏覽器像素風籃球遊戲(Three.js 3D 骨架 + 像素渲染),免安裝、純前端。10 位原創傳奇球員,自選 5 位先發。

## 上傳到 GitHub Pages
1. 在 GitHub 建立一個新的 repository。
2. 把這個資料夾裡的所有檔案(`index.html`、`lib/` 資料夾、`README.md`)上傳到 repository 根目錄。
3. 到 Settings → Pages,Source 選 `Deploy from a branch`,Branch 選 `main` / `(root)`,按 Save。
4. 約一分鐘後就能用 `https://你的帳號.github.io/repository名稱/` 遊玩。

> 注意:因為使用 ES Module,直接雙擊打開 `index.html`(file://)會無法載入,
> 請用 GitHub Pages,或在本機執行 `python -m http.server` 後開 `http://localhost:8000`。

## 存檔
帳號與戰績存在瀏覽器的 localStorage;大廳的「存檔碼」可以匯出/匯入到其他裝置。

## 操作
- WASD 移動、滑鼠左鍵按住蓄力投籃(禁區內左鍵直接上籃;防守時=起跳封阻)
- 滑鼠右鍵 技能、F 大招、Q/空白鍵 花式運球、E 抄截、R 擋拆、K/1~5 傳球、P 暫停
- 手機:橫放,左搖桿 + 右側按鈕

## 授權
`lib/three.*.js` 為 Three.js(MIT License,見 `lib/LICENSE-three.txt`)。

## 連線對戰

大廳 →「連線對戰」→ 一人按「開房間」拿到 5 位數代碼,另一人輸入代碼按「加入」。
兩邊瀏覽器是點對點直接連線,配對用的是 PeerJS 的免費公開服務,不需要自己架伺服器。
比賽在房主的瀏覽器上進行,房主的分頁要保持在前景(切到別的分頁遊戲會停住)。

2v2:在「連線對戰」先選好自己要用的球員,房主按「開 2v2 房」,其他人輸入代碼加入(最多 4 人)。
加入順序依序坐到紅隊 1、藍隊 2、紅隊 2,房主按「開始比賽」,空位由電腦補。
