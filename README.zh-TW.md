# 台北行道樹探索

**台北市官方清冊上的每一棵行道樹，以及清冊怎麼改變。**

一棵一棵看約 9.1 萬棵樹。比對 2022 年 10 月到 2026 年 7 月的四份清冊，找出哪些樹新增了，哪些不再列冊。
用瀏覽器就能看，免費，不必註冊。

### [▶ 打開地圖](https://mini-tree.itsmigu.com/)

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/mini-taipei-tree/issues)

[![首頁顯示 2026 年 7 月清冊上有 91,369 棵樹](docs/images/home.jpg)](https://mini-tree.itsmigu.com/)

## 你可以做什麼

- **找一棵樹**：放大地圖，點一個點，看樹種、樹幹粗細和狀態。
- **篩選**：依時段、狀態、樹種、樹幹粗細或行政區。
- **比較**：看哪些樹種和行政區增加或減少最多。
- **看分布**：切換成熱力圖，或用六角形把樹分組。
- **瀏覽樹種**：在約 300 種的清單中搜尋。

## 使用資料前請先知道

- **「不再列冊」不等於「被砍掉」。** 樹木枯死、移植或重新編號，也會從清冊上消失。
- **清冊只包含公園處管理的樹。** 私有地、學校和山區的樹不在裡面。
- **每個時段長短不同。** 前兩份清冊相隔兩年，最後兩份只隔四個月，請不要直接比較總數。

## 資料從哪裡來

| 資料 | 來源 |
|---|---|
| 2024 和 2026 年的清冊 | 台北市公園處，取自 [data.taipei](https://data.taipei/) |
| 2022 年的清冊 | 同一份清冊，取自 Wayback Machine 的存檔 |
| 無人機禁航區 | 民用航空局 |

## 怎麼做到的

- **四份清冊合成一棵樹一筆紀錄。** 每個點都帶著它在各時段的狀態，所以切換時段只是換篩選條件，不必重新下載。見 [`filterExpression.ts`](src/filters/filterExpression.ts)。
- **小心處理換過編號的樹。** 有時一棵樹看起來消失了，旁邊又多出一棵，其實只是換了編號。這類情況會標成「疑似」，並畫得比較淡。見[資料說明](docs/DATA_CONTRACT.md)。
- **單位不一致。** 2022 年的清冊用公尺記錄樹幹粗細，之後改用公分，比較前會先換算。
- **只載入看得到的部分。** 所有的樹都在同一個檔案裡，瀏覽器一次只要一小段。我們的網站主機無法只傳檔案的一部分，所以用一支[小程式](worker/index.ts)切出需要的段落。

## 在自己的電腦執行

你需要 [Node.js](https://nodejs.org) 22 以上版本、[pnpm](https://pnpm.io)，以及 [Mapbox 金鑰](https://account.mapbox.com/access-tokens/)。樹木資料就在這個 repo 裡。

1. 下載程式碼並安裝套件。

   ```bash
   git clone --depth 1 https://github.com/ianlkl11234s/mini-taipei-tree.git
   cd mini-taipei-tree
   pnpm install
   cp .env.example .env
   ```

2. 打開 `.env`，把 Mapbox 金鑰填進 `VITE_MAPBOX_TOKEN`。
3. 啟動網站，再打開畫面上顯示的網址。

   ```bash
   pnpm dev
   ```

使用 React、TypeScript、Vite 和 Mapbox GL JS 製作。資料格式和已知問題，請看[技術文件](docs/TECHNICAL.md)。

## 授權

這個 repo 目前還沒有授權檔。你可以閱讀程式碼；如果想拿去使用，請[先詢問](https://github.com/ianlkl11234s/mini-taipei-tree/issues)。樹木資料依「政府資料開放授權條款」使用。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
