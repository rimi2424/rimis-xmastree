# Rimi's Christmas Tree：設定步驟

朋友不用登入，打開網址就能掛裝飾和留言。整個設定大約 10–15 分鐘，全部免費。

**留言是悄悄話**：大家看得到誰掛了什麼裝飾，但留言只有寫的人自己和你（管理者）看得到。
這是由資料庫的安全規則保護的，不只是網頁上藏起來。所以第 4 步（設定管理者）要做，你才能在網頁上讀到大家的留言。

資料夾裡有四個檔案：

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 聖誕樹網頁本身 |
| `firebase-config.js` | 要貼上你的 Firebase 設定（第 1 步） |
| `firestore.rules` | 資料庫的安全規則（第 3 步） |
| `README.md` | 這份說明 |

還沒設定 Firebase 前打開網頁，會是「示範模式」，可以先看樣子，但掛的裝飾不會存下來。

---

## 1. 建立 Firebase 專案，拿到設定

1. 到 https://console.firebase.google.com ，用 Google 帳號登入，按「建立專案」。
2. 專案名稱隨意（例如 `rimi-xmas-tree`）。Google Analytics 可以關掉。
3. 建好後，在專案首頁按 **`</>`（網頁）** 圖示新增網頁應用程式，暱稱隨意，**不用**勾選 Firebase Hosting。
4. 畫面會出現一段 `const firebaseConfig = { apiKey: "...", ... }`。
   把裡面的值複製到 `firebase-config.js` 對應的位置（apiKey、authDomain、projectId、storageBucket、messagingSenderId、appId）。

## 2. 開啟匿名登入

朋友不用註冊，但網頁會在背景替每個瀏覽器發一個匿名身分，用來確保「每人一個裝飾，只能改自己的」。

1. 左側選單：**建構 → Authentication** → 開始使用。
2. 「登入方式（Sign-in method）」分頁 → 選 **匿名（Anonymous）** → 啟用 → 儲存。

## 3. 建立資料庫並貼上規則

1. 左側選單：**建構 → Firestore Database** → 建立資料庫。
2. 位置選 `asia-east1（台灣）`，模式選「正式版模式（production mode）」。
3. 建好後到「規則（Rules）」分頁，把 `firestore.rules` 的全部內容貼上，覆蓋原本的內容，按「發布」。

## 4. 設定你自己是管理者（要讀留言就必須做）

設定後，你打開網頁就看得到所有人的悄悄話，點開任何人的裝飾也會出現「移除這個裝飾」。

1. 網站上線後（第 5 步），用你自己的手機或電腦打開網址，在網址最後加上 `#admin`，例如
   `https://你的帳號.github.io/xmas-tree/#admin`
2. 表單下方會顯示「你的管理者 ID」，把它複製下來。
3. 貼到兩個地方：
   - `firebase-config.js`：`export const adminIds = ["你的ID"];`
   - Firestore 規則：最上面 `isAdmin` 裡的 `"ADMIN_ID"` 換成 `"你的ID"`，再按一次「發布」。
4. 改好的 `firebase-config.js` 重新上傳到 GitHub，等一兩分鐘後重新整理網頁，清單標題會變成「樹上的悄悄話（只有你看得到）」。

管理者 ID 綁定的是那個瀏覽器，換裝置或清除瀏覽器資料後會變。
想在手機和電腦都當管理者？兩個裝置各打開一次 `#admin` 拿到 ID，兩個都填進去，用逗號分開：`["ID1", "ID2"]`（設定檔和規則都要）。

就算沒設定，你也隨時可以在 Firebase 後台的 Firestore 裡看到所有留言（`messages` 集合），或刪掉某一筆。

## 5. 用 GitHub Pages 放上網

1. 到 https://github.com 註冊 / 登入。
2. 右上角 **+ → New repository**，名稱例如 `xmas-tree`，選 **Public**，按 Create repository。
3. 在新的 repository 頁面按 **uploading an existing file**，把 `index.html` 和 `firebase-config.js` 拖進去（另外兩個檔案可以一起上傳，不影響），按 Commit changes。
4. 到 **Settings → Pages**：Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
5. 等 1–2 分鐘，頁面上方會出現網址：`https://你的帳號.github.io/xmas-tree/`。把這個網址傳給朋友就好！

## 6.（建議）限制只有你的網址能使用

在 Firebase：**Authentication → 設定（Settings）→ 已授權網域（Authorized domains）**，
確認清單裡有 `你的帳號.github.io`（沒有的話新增）。

---

## 常見問題

- **朋友換手機後想改留言？** 匿名身分存在瀏覽器裡，換裝置就是新身分，只能另外掛一個新的。
  舊的那個你可以幫忙刪掉。
- **想看所有留言或備份？** Firebase 後台 → Firestore Database：`ornaments` 是裝飾（公開），`messages` 是悄悄話（私密），兩邊用同一個 ID 對應。
- **費用？** 免費方案每天可以讀取 5 萬次、寫入 2 萬次，朋友間使用遠遠用不完。
