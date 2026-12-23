# 🇳🇿 2026 New Zealand South Island Trip

6 人紐西蘭南島之旅行程 web app（2026 年 12 月 25 日 – 2027 年 1 月 4 日）。
A mobile-friendly, bilingual （繁體中文 / English) trip web app for 6 travellers.

**Live site:** https://swl0331.github.io/nz-trip-2026/

## 📱 安裝（加入主畫面）/ Install

### iPhone / iPad (Safari)
1. 用 Safari 開上面條 link
2. 撳底部 **分享** 按鈕（方框向上箭咀）
3. 揀 **加入主畫面**
4. 撳 **加入**，主畫面會出現粉紅車仔 icon

### Android (Chrome)
1. 用 Chrome 開上面條 link
2. 撳右上角 **⋮** 選單
3. 揀 **加入主畫面 / 安裝應用程式**
4. 撳 **安裝**

> 唔安裝都用得，瀏覽器直接開就得。安裝咗會全螢幕、似真 app。
> Installation is optional — it also works in the browser.

## 📴 離線使用 / Offline

- 第一次**有網**開一次，成頁會自動存入手機
- 之後冇網都開到行程、天氣、執行李清單
- 夾錢入帳照入得，會排隊等有網自動同步
- 有新版時頁面會彈「🔄 有新版，撳更新」

## 🧭 點用 / How to use

- **底部 dock**：🗺️ 路線 / 📅 行程 / 🌦️ 天氣 / 💰 夾錢 / 🎒 行李
- **🗺️ 路線**：碌動跟住架車行晒全程，撳站睇詳情
- **📅 行程**：撳開揀日子（預設當日）；今日卡自動展開，其他日子摺埋做一行，撳標題展開
- **🔍 搜尋**：右下角 🔍 icon（語言掣上面） 撳開搜尋，打「溫泉」「還車」即搵到相關日子
- **三層資訊**：一句重點 → 最多 4 個重點（綠已訂／黃待確認／藍建議）→ 詳細保留全部資料
- **🌦️ 天氣**：成個旅程天氣日曆，每日有著衫提示
- **💰 夾錢**：
  - HKD ⇄ NZD 換算
  - 📷 影單入帳：影低收據自動認總額（入帳前請對清楚）
  - 帳本：邊個俾、邊啲人分、結餘同找數方法自動計
  - 共享帳本：用管理員俾嘅 `?ledger=` link 開一次，6 部手機共用一個帳本
  - 旅程完結可匯出 CSV
- **🎒 行李**：執行李清單，剔咗會記住
- **➕ 右下角 ＋ 掣**：撳開有 🔍 搜尋、EN/中 語言、⬆️ 返回頂部（碌落去先出現）
- **Shortcut 卡**：各部分內容收埋喺卡入面，撳標題展開；節頂 chips 一撳跳去

## ⚠️ 注意 / Notes

- 頁面有住宿地址同航班時間，**只分享俾同行朋友，唔好公開轉發**
- `?ledger=` link 持有者可以睇同加帳單，同樣唔好公開
- 天氣係預報，出發前同旅途中會更新，以當日實際為準

## 🛠️ 技術 / Tech

- 單一 HTML 檔（圖片內嵌）＋ `sw.js` 離線快取 ＋ `manifest.json`
- 共享帳本後台：Google Sheets + Apps Script
- 影單 OCR：Tesseract.js，喺手機本機處理，相唔會上載
- 託管：GitHub Pages，經 GitHub Actions 部署（CI 檢查唔過就唔部署）
- Responsive v1（2026-12-24）：fluid 頁邊距、zoom-safe 標題、日卡 container queries、防擠爛 min-width、觸控輸入框至少 16px、撳完唔黏 hover；以 iPhone 直向為主
- CI/CD 記錄：https://github.com/swl0331/nz-trip-2026/actions

---

# 🇳🇿 2026 New Zealand South Island Trip (English)

A mobile-friendly, bilingual （繁體中文 / English) trip web app for 6 travellers, 25 Dec 2026 – 4 Jan 2027.

**Live site:** https://swl0331.github.io/nz-trip-2026/

## 📱 Install (Add to Home Screen)

### iPhone / iPad (Safari)
1. Open the link above in Safari
2. Tap the **Share** button (square with up arrow)
3. Choose **Add to Home Screen**
4. Tap **Add** — a pink car icon appears on your home screen

### Android (Chrome)
1. Open the link above in Chrome
2. Tap the **⋮** menu (top right)
3. Choose **Add to Home screen / Install app**
4. Tap **Install**

> Installation is optional — it also works in the browser. Installed, it runs full-screen like a real app.

## 📴 Offline use

- Open it once **with internet** and the whole page is saved on your phone
- After that, itinerary, weather and packing list work with no signal
- Bills can still be entered offline; they sync automatically when back online
- When a new version is available, an "🔄 Update available" button appears

## 🧭 How to use

- **Bottom dock:** 🗺️ Route / 📅 Days / 🌦️ Weather / 💰 Money / 🎒 Packing
- **🗺️ Route:** scroll to travel along the road with the car; tap a stop for details
- **📅 Days:** tap to pick a day (defaults to today); today's card opens automatically, other days fold to one line — tap the title to expand
- **🔍 Search:** ➕ button at the bottom-right corner — tap to expand search / language / back-to-top — try "onsen" or "car return" to jump to matching days
- **Three layers:** one-line glance → up to 4 key points (green booked / yellow to-confirm / blue suggestion) → full details inside
- **🌦️ Weather:** whole-trip weather calendar with what-to-wear tips per day
- **💰 Money:**
  - HKD ⇄ NZD converter
  - 📷 Scan receipt: photograph a receipt to auto-fill the total (always check before saving)
  - Ledger: who paid, who shares, balances and settle-up calculated automatically
  - Shared ledger: open the `?ledger=` link from the organiser once, and all 6 phones share one ledger
  - Export CSV at the end of the trip
- **🎒 Packing:** checklist that remembers your ticks
- **➕ Bottom-right ＋ button:** expands to 🔍 search, EN/中 language, ⬆️ back to top (after scrolling down)
- **Shortcut cards:** content is folded into cards; tap a title to expand, chips at the top of each section jump straight there
- **Feature flags:** `?flags=name` enables a trial feature, `?flags=off:ocr` disables receipt scanning; the setting is remembered on that phone

## ⚠️ Notes

- The page contains stay addresses and flight times — **share only with the trip group, do not forward publicly**
- Anyone with the `?ledger=` link can view and add bills — keep it private too
- Weather is a forecast and updates daily; always go by conditions on the day

## 🛠️ Tech

- Single HTML file (images embedded) + `sw.js` offline cache + `manifest.json`
- Shared ledger backend: Google Sheets + Apps Script
- Receipt OCR: Tesseract.js, processed on-device; photos are never uploaded
- Hosting: GitHub Pages, deployed via GitHub Actions (deployment is blocked if CI validation fails)
- Responsive v1 (24 Dec 2026): fluid gutters, zoom-safe title, day-card container queries, anti-crush min-widths, 16px minimum touch inputs, no sticky hover; tuned for portrait iPhones
- CI/CD runs: https://github.com/swl0331/nz-trip-2026/actions
