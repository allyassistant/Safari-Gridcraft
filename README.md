# GridCraft — Safari / PWA 版

呢個資料夾係 **GridCraft 0.20.0 官方 WebAssembly build**，外加一層 Safari / iOS 專用外殼：
PWA manifest、離線快取（Service Worker）、safe-area（瀏海／home indicator）、
`100dvh` 版面、防止 pull-to-refresh 同 double-tap zoom、WebGPU 失敗自動轉 WebGL2。

**冇改過 GridCraft 一行 code**，只係換咗 `index.html` 同加咗幾個檔案。
授權跟返上游：MIT OR Apache-2.0（見 `LICENSE-MIT`、`LICENSE-APACHE`、`NOTICE`）。

---

## 1. 本機／同一個 Wi-Fi 測試

```bash
./start-local.sh          # 預設 port 8766
# 或：python3 serve.py 8080
```

- Mac：`http://127.0.0.1:8766/`
- iPhone / iPad（同一個 Wi-Fi）：terminal 會印出 `http://192.168.x.x:8766/`

想喺街外用（唔使部署），可以開一條臨時公開 HTTPS 網址：

```bash
./share.sh
```

它會同時啟動 server 同 Cloudflare 快速 tunnel，印出一個 `https://xxx.trycloudflare.com` 網址。
唔使帳號、有 HTTPS（所以 iPhone 用到 WebGPU）。**保持視窗開住**，Mac 睡眠就會斷。
`cloudflared` binary 已經放喺資料夾（macOS arm64）。

> 用 `http://` 地區網絡時 Safari 唔會啟用 WebGPU（非 secure context），會自動用 WebGL2，
> 功能一樣。要 WebGPU 就用 HTTPS（下面部署方法全部係 HTTPS）。

---

## 2. 部署上網（HTTPS，免費）

### 方法 A：Netlify Drop — 最快，唔使裝嘢

1. 去 <https://app.netlify.com/drop>
2. 將 **整個 `gridcraft-safari` 資料夾** 拖入去（唔係 zip，係資料夾）
3. 即刻得到 `https://xxxx.netlify.app` — 完成

之後想更新：再拖一次，或者用 CLI（`npx netlify-cli deploy --prod --dir .`）。

### 方法 B：Cloudflare Pages（wrangler）

```bash
npx wrangler pages deploy . --project-name gridcraft
```

第一次會叫你開瀏覽器登入 Cloudflare。`_headers` 會自動生效。

### 方法 C：GitHub Pages

```bash
gh auth login                      # 只需一次
gh repo create gridcraft-safari --public --source=. --push
gh api -X POST repos/:owner/gridcraft-safari/pages -f source[branch]=main -f source[path]=/
```

- 網址：`https://<你的帳號>.github.io/gridcraft-safari/`
- GitHub Pages 免費版要 **public repo**；想 private 就要 Pro。
- `.nojekyll` 已經放好，唔會被 Jekyll 處理。

> 任何 static host 都可以（S3 + CloudFront、Vercel、Firebase Hosting…）。
> 三個條件：HTTPS、`.wasm` 用 `application/wasm`、開啟 gzip/brotli。

---

## 3. 喺 iPhone / iPad 安裝（全螢幕 App 感）

1. Safari 開你嘅網址
2. 撳「分享」→ **加入主畫面**
3. 由主畫面開 → 冇網址欄、冇 Safari 工具列，同 native app 一樣

iOS 26 起任何網站都可以「加入主畫面」做 web app；iOS 15–18 只要有 manifest 都一樣得。
第二次開啟會由 Service Worker 直接載入（37 MB wasm 已經 cache 喺本機），**離線都用得**。

---

## 4. 已知限制（誠實講）

| 項目 | 情況 |
|---|---|
| Mac Safari | 幾乎全部功能。差：冇 MCP/CLI、Save 係下載新檔（Safari 冇 File System Access API）、冇原生列印對話框 |
| iPad Safari | 大部分功能。834px 寬度 ribbon 啱啱夠；建議配鍵盤／觸控板 |
| iPhone Safari | 開到、睇到、改到、計到，但 **唔係 touch-first UI**：ribbon 會橫向溢出、圖示細過 Apple 44pt 指引、fill handle／欄寬要用好準嘅手指 |
| 大檔案 | iOS Safari 有 per-tab 記憶體上限，幾萬行／幾十 MB 嘅 workbook 有機會被系統殺 tab |
| 首次載入 | 37 MB wasm（gzip 後約 14 MB），Wi-Fi 約 5–15 秒；之後離線 |
| 中文 | 已內嵌 CJK 字型，繁／簡／粵字正常；極罕見字（例如 `𠮷`）會 fallback |

上游自己嘅 roadmap（`docs/gaps.md` §23）都寫明 mobile layout 係未做嘅 30–60 小時工程。

---

## 5. 更新到新版本

1. 下載新嘅 `gridcraft-web-<ver>.zip`（<https://github.com/storytold/gridcraft/releases>）
2. 解壓，將 `gridcraft-web-*.js`、`*_bg.wasm`、`snippets/`、`*.ico` 覆蓋入嚟
3. 改 `index.html` 頂部 `<script type="module">` 兩個檔名（hashed 名會變）
4. 改 `sw.js` 嘅 `VERSION`（例如 `gridcraft-0.21.0-1`），強制更新 cache

---

## 6. 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | Safari 外殼 + 載入／錯誤畫面 + WebGL fallback + SW 註冊 |
| `manifest.json` | PWA 名稱、圖示、standalone |
| `sw.js` | 離線快取（第一次載入後可用） |
| `_headers` | Netlify / Cloudflare 的 MIME 與 cache 規則 |
| `serve.py` / `start-local.sh` | 本機測試 server（正確 `.wasm` MIME、gzip 預壓縮） |
| `share.sh` / `cloudflared` | 一鍵開臨時公開 HTTPS 網址（唔使帳號） |
| `*.gz` | 預壓縮版本（38 MB → 14 MB），`serve.py` 自動使用 |
| `gridcraft-web-*.js` / `*_bg.wasm` | 官方 app（未修改） |
| `HOSTING.md` / `ATTRIBUTION.md` | 上游 hosting 文件與素材授權 |
