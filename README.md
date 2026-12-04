<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="assets/readme/language.svg" width="18" height="18" alt="语言"> <strong>简体中文</strong></summary>

<p>
<a href="README.md" lang="zh-CN" hreflang="zh-CN">简体中文 ✓</a><br>
<a href="assets/readme/i18n/zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="assets/readme/i18n/en/README.md" lang="en" hreflang="en">English</a><br>
<a href="assets/readme/i18n/es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="assets/readme/i18n/fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="assets/readme/i18n/de/README.md" lang="de" hreflang="de">Deutsch</a><br>
<a href="assets/readme/i18n/it/README.md" lang="it" hreflang="it">Italiano</a><br>
<a href="assets/readme/i18n/pt/README.md" lang="pt" hreflang="pt">Português</a><br>
<a href="assets/readme/i18n/ru/README.md" lang="ru" hreflang="ru">Русский</a><br>
<a href="assets/readme/i18n/ar/README.md" lang="ar" hreflang="ar">العربية</a><br>
<a href="assets/readme/i18n/hi/README.md" lang="hi" hreflang="hi">हिन्दी</a><br>
<a href="assets/readme/i18n/ja/README.md" lang="ja" hreflang="ja">日本語</a><br>
<a href="assets/readme/i18n/ko/README.md" lang="ko" hreflang="ko">한국어</a><br>
<a href="assets/readme/i18n/id/README.md" lang="id" hreflang="id">Bahasa Indonesia</a><br>
<a href="assets/readme/i18n/vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="assets/readme/i18n/th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="assets/readme/i18n/tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="frontend/assets/favicon.png" width="88" alt="公民官网标志"></p>

# CitizenWeb · 公民官网

**了解公民链，阅读公共规则，找到适合自己的产品入口。**

公民官网是公民系列的公开介绍、白皮书与公民宪法阅读、软件下载入口。它帮助访客了解身份、资产和治理的项目愿景，并找到节点、公民 App、离线钱包及其他配套产品。

[访问与使用](#start) · [页面导航](#pages) · [内容来源](#content) · [本机开发](#development) · [部署与交付](#deploy)

![公民链提供正文来源，官网组织公开阅读和产品入口，访客在对应产品继续操作](assets/readme/overview.svg)

<a id="start"></a>

## 如何使用官网

公开入口为 [www.crcfrcn.com](https://www.crcfrcn.com/)。

1. 在首页了解公民链定位，进入技术、治理与货币制度介绍。
2. 阅读白皮书或公民宪法，使用章节目录定位内容。
3. 在生态页面选择产品和支持平台，进入当前开放的下载或商店入口。
4. 安装后在对应产品中创建账户、连接网络或办理业务；公开阅读不要求提交私钥和助记词。

![认识项目、阅读规则、选择产品、获取软件、进入对应产品的流程](assets/readme/workflow.svg)

<a id="pages"></a>

## 页面导航

| 路径 | 阅读内容 |
|---|---|
| `/` | 项目首页与主要入口 |
| `/about` | 项目背景 |
| `/technology` | 技术架构介绍 |
| `/governance` | 公共治理设计 |
| `/tokenomics` | 货币与发行制度介绍 |
| `/whitepaper` | 带目录和配图的白皮书阅读器 |
| `/constitution` | 公民宪法阅读器 |
| `/ecosystem` | 系列产品及软件入口 |
| `/privacy`、`/terms`、`/support` | 隐私、条款与支持 |

移动产品使用页面中已开放的商店渠道；公民链节点从 GitHub 正式 Release 取得对应平台附件。未提供可用入口时，以产品发布记录和正式公告为准。

<a id="content"></a>

## 内容从哪里来

- **白皮书：** 唯一正文在公民链仓库根目录的 `CitizenChainWhitepaper.md`，配图位于该仓库 `assets/icons/`。Vite 通过 `@citizenchain` 别名打包，不另维护官网正文副本。
- **公民宪法：** 页面通过 `/constitution/data` 读取配套 Worker 的数据。Worker 负责自身的链读取和缓存流程，前端展示结果；静态介绍与实际链上正文分别处理。
- **产品下载：** 按页面配置提供商店链接，或从公民链正式 Release 查询平台附件。

官网负责说明与阅读，链上身份、资产和治理的实际生效结果由公民链决定，资金与签名操作在对应产品完成。

<a id="development"></a>

## 本机开发与前端构建

使用 Node.js `25.2.1`，按 `package-lock.json` 安装依赖。前端为 React、TypeScript、Vite 与 Tailwind；宪法 Worker 位于 `constitution/`。

先准备相邻的 `citizenchain/` 检出，或将 `CITIZENCHAIN_WHITEPAPER_ROOT` 设置为含白皮书及原图的公民链绝对路径。

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite 输出实际本机访问地址。单独前端开发不会自动装配 `/constitution/data` Worker，相关接口还需对应的本地服务环境。

构建前端静态资源：

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

产物目录为 `target/build/dist/`。这仅是前端静态构建，完整正式交付还包含宪法 Worker、路由和发布清单。

**当前检出的构建入口限制：** `package.json`、产品声明和工作流仍引用 `scripts/build.mjs`，但该文件在当前仓库缺失，因此 `npm run dev`、`npm test` 及完整自动装配不能按其声明直接执行。上面列出的是实际存在的 Vite 入口；完整构建脚本需在后续实现任务中补齐。本次文档完善不修改其实现。

<a id="deploy"></a>

## 正式交付与部署

正式部署目标为 Cloudflare Pages，并包含由本产品维护的宪法 Worker。已有发布包可从[正式发布页面](https://github.com/crcfrcn/citizenweb/releases)取得，配套归档、JSON 清单和 SHA-256 文件应属于同一版本与提交。

1. 核对网站资源、宪法 Worker、`_routes.json` 及发布版本标记均包含在正式交付中。
2. 按 [`scripts/config.mjs`](scripts/config.mjs) 准备 `CLOUDFLARE_ACCOUNT`、`PAGES_DEPLOY` 和 `COLDSIGN_PUBLICKEY` 对应的实际配置及授权。
3. 通过 [`scripts/publish.mjs`](scripts/publish.mjs) 和既有控制台流程准备准确发布候选、冷签授权、上传并回读部署；不在文档或源码中保存令牌。
4. 核对自定义域名、HTTPS、页面路由、正文、配图、宪法数据、公开版本标记与实际下载链接。

完整源码重建目前仍受上述缺失脚本限制；发布包的可部署性另由发布入口按真实资产核验。

当前节点下载选择器对 macOS 仍匹配 `.dmg`，而公民链现有正式附件采用 `.zip`。遇到官网无法匹配的下载项，可进入[公民链正式 Release](https://github.com/crcfrcn/citizenchain/releases)按平台选择真实附件；源码匹配规则须由后续功能修复同步。

## 源码导航

| 路径 | 职责 |
|---|---|
| [`frontend/App.tsx`](frontend/App.tsx) | 页面路由与共用结构 |
| [`frontend/pages/`](frontend/pages/) | 项目介绍、生态、白皮书、宪法及公共页面 |
| [`frontend/components/`](frontend/components/) | 页头、页脚、下载与共用展示组件 |
| [`config/vite.config.ts`](config/vite.config.ts) | 源码别名、缓存和静态构建目录 |
| [`constitution/`](constitution/) | Rust/WASM 宪法数据 Worker |
| [`scripts/config.mjs`](scripts/config.mjs) | 配置需求与交付入口声明 |
| [`scripts/publish.mjs`](scripts/publish.mjs) | 正式包核验、发布授权与 Pages 部署 |
| [`.github/workflows/`](.github/workflows/) | 正式构建及交付流程声明 |

## 文档与许可证

[官网功能说明](CitizenWeb.md) · [公民链与白皮书](https://github.com/crcfrcn/citizenchain) · [公民 App](https://github.com/crcfrcn/citizenapp) · [公民钱包](https://github.com/crcfrcn/citizenwallet)

独立自有代码采用 [MIT](LICENSE)，第三方依赖保留各自许可。
