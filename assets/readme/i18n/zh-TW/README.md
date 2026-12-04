<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="語言"> <strong>繁體中文</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文 ✓</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="../de/README.md" lang="de" hreflang="de">Deutsch</a><br>
<a href="../it/README.md" lang="it" hreflang="it">Italiano</a><br>
<a href="../pt/README.md" lang="pt" hreflang="pt">Português</a><br>
<a href="../ru/README.md" lang="ru" hreflang="ru">Русский</a><br>
<a href="../ar/README.md" lang="ar" hreflang="ar">العربية</a><br>
<a href="../hi/README.md" lang="hi" hreflang="hi">हिन्दी</a><br>
<a href="../ja/README.md" lang="ja" hreflang="ja">日本語</a><br>
<a href="../ko/README.md" lang="ko" hreflang="ko">한국어</a><br>
<a href="../id/README.md" lang="id" hreflang="id">Bahasa Indonesia</a><br>
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="公民官網標誌"></p>

# CitizenWeb · 公民官網

**了解公民鏈，閱讀公共規則，找到適合自己的產品入口。**

公民官網是公民系列的公開介紹、白皮書與公民憲法閱讀、軟體下載入口。它幫助訪客了解身分、資產和治理的專案願景，並找到節點、公民 App、離線錢包及其他配套產品。

[存取與使用](#start) · [頁面導航](#pages) · [內容來源](#content) · [本機開發](#development) · [部署與交付](#deploy)

![公民鏈提供正文來源，官網組織公開閱讀和產品入口，訪客在對應產品繼續操作](overview.svg)

<a id="start"></a>

## 如何使用官網

公開入口為 [www.crcfrcn.com](https://www.crcfrcn.com/)。

1. 在首頁了解公民鏈定位，進入技術、治理與貨幣制度介紹。
2. 閱讀白皮書或公民憲法，使用章節目錄定位內容。
3. 在生態頁面選擇產品和支援平台，進入目前開放的下載或商店入口。
4. 安裝後在對應產品中建立帳戶、連接網路或辦理業務；公開閱讀不要求提交私鑰和助記詞。

![認識項目、閱讀規則、選擇產品、獲取軟體、進入對應產品的流程](workflow.svg)

<a id="pages"></a>

## 頁面導航

| 路徑 | 閱讀內容 |
|---|---|
| `/` | 項目首頁與主要入口 |
| `/about` | 專案背景 |
| `/technology` | 技術架構介紹 |
| `/governance` | 公共治理設計 |
| `/tokenomics` | 貨幣與發行制度介紹 |
| `/whitepaper` | 帶目錄和配圖的白皮書閱讀器 |
| `/constitution` | 公民憲法閱讀器 |
| `/ecosystem` | 系列產品及軟體入口 |
| `/privacy`、`/terms`、`/support` | 隱私權、條款與支持 |

行動產品使用頁面中已開放的商店通路；公民鏈節點從 GitHub 正式 Release 取得對應平台附件。未提供可用入口時，以產品發布記錄和正式公告為準。

<a id="content"></a>

## 內容從哪裡來

- **白皮書：** 唯一正文在公民鏈倉庫根目錄的 `CitizenChainWhitepaper.md`，配圖位於該倉庫 `assets/icons/`。 Vite 透過 `@citizenchain` 別名打包，不另行維護官網正文副本。
- **公民憲法：** 頁面透過 `/constitution/data` 讀取配套 Worker 的資料。 Worker 負責自身的鏈讀取和快取流程，前端展示結果；靜態介紹與實際鏈上正文分別處理。
- **產品下載：** 按頁面配置提供商店鏈接，或從公民鏈正式 Release 查詢平台附件。

官網負責說明與閱讀，鏈上身分、資產與治理的實際生效結果由公民鏈決定，資金與簽章作業在對應產品完成。

<a id="development"></a>

## 本機開發與前端建構

使用 Node.js `25.2.1`，按 `package-lock.json` 安裝依賴。前端為 React、TypeScript、Vite 與 Tailwind；憲法 Worker 位於 `constitution/`。

先準備相鄰的 `citizenchain/` 檢出，或將 `CITIZENCHAIN_WHITEPAPER_ROOT` 設定為含白皮書及原圖的公民鏈絕對路徑。

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite 輸出實際本機存取位址。單獨前端開發不會自動組裝 `/constitution/data` Worker，相關介面還需對應的本機服務環境。

建構前端靜態資源：

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

產物目錄為 `target/build/dist/`。這只是前端靜態構建，完整正式交付還包含憲法 Worker、路由和發布清單。

**目前檢出的建造入口限制：** `package.json`、產品聲明和工作流程仍引用`scripts/build.mjs`，但該文件在當前倉庫缺失，因此`npm run dev`、`npm test`及完整自動組裝不能依其聲明直接執行。以上列出的是實際存在的 Vite 入口；完整建置腳本需在後續實作任務中補齊。本次文檔完善不修改其實作。

<a id="deploy"></a>

## 正式交付與部署

正式部署目標為 Cloudflare Pages，並包含由本產品維護的憲法 Worker。已有發布包可從[正式發布頁面](https://github.com/crcfrcn/citizenweb/releases)取得，配套歸檔、JSON 清單和 SHA-256 文件應屬於同一版本與提交。

1. 核對網站資源、憲法 Worker、`_routes.json` 及發布版本標記均包含在正式交付中。
2. 依 [`scripts/config.mjs`](../../../../scripts/config.mjs) 準備 `CLOUDFLARE_ACCOUNT`、`PAGES_DEPLOY` 和 `COLDSIGN_PUBLICKEY` 對應的實際配置及授權。
3. 透過 [`scripts/publish.mjs`](../../../../scripts/publish.mjs) 和既有控制台流程準備準確發布候選、冷簽授權、上傳並回讀部署；不在文件或原始碼中保存令牌。
4. 核對自訂網域、HTTPS、頁面路由、正文、配圖、憲法資料、公開版本標記與實際下載連結。

完整原始碼重建目前仍受上述缺失腳本限制；發布包的可部署性另由發佈入口按真實資產核驗。

目前節點下載選擇器對 macOS 仍符合 `.dmg`，而公民鏈現有正式配件採用 `.zip`。遇到官網無法匹配的下載項，可進入[公民鏈正式 Release](https://github.com/crcfrcn/citizenchain/releases)依平台選擇真實配件；源碼匹配規則須由後續功能修復同步。

## 原始碼導航

| 路徑 | 職責 |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | 頁面路由與共用結構 |
| [`frontend/pages/`](../../../../frontend/pages/) | 項目介紹、生態、白皮書、憲法及公共頁面 |
| [`frontend/components/`](../../../../frontend/components/) | 頁頭、頁尾、下載與共用展示元件 |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | 原始碼別名、快取和靜態建置目錄 |
| [`constitution/`](../../../../constitution/) | Rust/WASM 憲法資料 Worker |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | 配置需求與交付入口聲明 |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | 正式包核驗、發布授權與 Pages 部署 |
| [`.github/workflows/`](../../../../.github/workflows/) | 正式建置及交付流程聲明 |

## 文件與許可證

[官網功能說明](../../../../CitizenWeb.md) · [公民鏈與白皮書](https://github.com/crcfrcn/citizenchain) · [公民 App](https://github.com/crcfrcn/citizenapp) · [公民錢包](https://github.com/crcfrcn/citizenwallet)

獨立自有程式碼採用 [MIT](../../../../LICENSE)，第三方依賴保留各自授權。

---

本譯文為機器翻譯稿；指令、路徑和介面名稱保持原樣，技術意義以簡體中文原文為準。 [简体中文](../../../../README.md)
