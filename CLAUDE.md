# SnakeG 專案交接備忘

與使用者溝通一律用繁體中文。

## 部署
- push 到 `main` 就觸發 `.github/workflows/deploy.yml`：build → GitHub Pages（含 `/tug-of-war/` 子路徑）＋ Firebase Hosting（備援）。另外每小時 cron 會從 Notion 同步學生名單。
- 網址：貪吃蛇 https://timhing.github.io/SnakeGame/ ，拔河問答 https://timhing.github.io/SnakeGame/tug-of-war/
- 看結果：`gh run list --limit 3`、`gh run view <id> --log-failed`。
- `git push` 偶爾會卡住：Windows 的 git-credential-manager 彈出 GitHub 登入視窗等使用者操作，請使用者完成登入，不要重複開 push。

## 已處理的問題（2026-10 ~ 11）
- deploy-firebase 曾因服務帳號缺 `serviceusage.services.get`（403）失敗。修法是在 Google Cloud 給該服務帳號加 Service Usage Consumer 角色；後來已修好，deploy-firebase 成功。若再出現同樣 403，就是這個權限。
- 目標螢幕：65 吋 16:9 觸摸屏（145×83cm）與 iPad。兩個 `style.css` 用 `html { font-size: clamp(16px, min(1.5625vw, 2.7778vh), 400px) }` 搭配 rem 等比放大，新增 CSS 尺寸請用 rem，不要寫死 px。
- 貪吃蛇 `#game-view` 鎖成一個螢幕高（100dvh），Phaser FIT 才能讓整張地圖完整落在螢幕內；手機窄螢幕（≤720px）維持上下排版。

## 待使用者確認
- 使用者尚未回報 65 吋屏與 iPad 實測結果（部署 commit 813cf4f）。若仍有截斷或比例問題，請他提供截圖與螢幕解析度再調整。

## 刻意不提交的檔案
`Snake_SN.txt`、`題庫.xlsx`、`tug-of-war/拔河0*.jpeg` 是使用者本機的檔案，未經要求不要 git add。
