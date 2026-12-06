# 創業案例雷達（Android App）

每天自動整理自由財經、天下雜誌、Meet 創業小聚的創業案例，在手機上看創辦人背景、商業模式、獲利方式、募資金額、失敗原因，加上延伸點子、收藏和筆記。

## 運作方式

| 部分 | 放在哪裡 | 費用 |
|---|---|---|
| App 畫面 | `www/`（Capacitor 包成 Android App） | 免費 |
| 案例資料 | `www/data/cases.json`，每天由 Claude 排程更新 | 免費 |
| 編譯 APK | GitHub Actions（`.github/workflows/build-apk.yml`） | 公開 repo 免費 |
| 收藏、筆記 | 存在你的手機裡 | 免費 |

App 打開時會從 GitHub 抓最新的 `cases.json`；沒有網路時會顯示上次的資料。

## 安裝到手機

1. 用手機打開這個 repo 的 **Releases** → `latest`。
2. 下載 `startup-radar.apk`。
3. 打開檔案，依提示允許「安裝不明來源的應用程式」，然後安裝。
4. 之後有新版本，重複 1–3 步就能直接覆蓋更新，收藏和筆記會保留。

## 修改 App

- 畫面與功能：`www/index.html`
- 資料網址：`www/config.js`
- App 名稱與 ID：`capacitor.config.json`
- 圖示：`android/app/src/main/res/mipmap-*`；上架用 512×512 圖示是 `store-icon-512.png`

推送到 `main` 後，GitHub 會自動重新編譯，大約 5–8 分鐘後 Releases 會出現新 APK。只更新案例資料不會重新編譯。

## 之後要上架 Google Play

1. 註冊 Google Play 開發者帳號（一次性 25 美元）。
2. 建立正式上架用的金鑰（upload key），把它和密碼存到 repo 的 **Settings → Secrets and variables → Actions**：
   `UPLOAD_KEYSTORE_BASE64`、`UPLOAD_KEYSTORE_PASSWORD`、`UPLOAD_KEY_ALIAS`、`UPLOAD_KEY_PASSWORD`。
3. 之後每次編譯都會多產出一個 `.aab`，在 Actions 該次執行的 Artifacts 下載，上傳到 Play Console。
4. 新的個人帳號要先做封閉測試：至少 12 位測試者、連續 14 天，才能申請正式上架。

`android/app/radar-debug.keystore` 只是測試簽章（讓 APK 更新時簽章一致），不能用來上架。
