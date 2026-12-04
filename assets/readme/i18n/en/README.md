<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Language"> <strong>English</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English ✓</a><br>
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

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="CitizenWeb logo"></p>

# CitizenWeb

**Learn about CitizenChain, read the public rules, and find the product entrance that suits you.**

CitizenWeb is the public introduction, white paper and citizen constitution reading, and software download portal for the citizen series. It helps visitors understand the project vision of identity, assets, and governance, and find nodes, CitizenApp, offline wallets, and other supporting products.

[Visit and use](#start) · [Page navigation](#pages) · [Content sources](#content) · [Local development](#development) · [Deployment and delivery](#deploy)

![CitizenChain supplies the source material; the website organizes public reading and product links; visitors continue in the relevant product](overview.svg)

<a id="start"></a>

## How to use the official website

The public entrance is [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Learn about the positioning of CitizenChain on the homepage and enter the introduction of technology, governance and currency systems.
2. Read the White Paper or the Citizens' Constitution and use the chapter table of contents to locate the content.
3. Select the product and support platform on the ecology page and enter the currently open download or store entrance.
4. After installation, create an account in the corresponding product, connect to the network, or handle business; public reading does not require the submission of private keys and mnemonic phrases.

![Learn about the project, read the rules, select a product, obtain the software and continue in that product](workflow.svg)

<a id="pages"></a>

## Page navigation

| path | Read content |
|---|---|
| `/` | Project homepage and main entrance |
| `/about` | Project background |
| `/technology` | Introduction to technical architecture |
| `/governance` | public governance design |
| `/tokenomics` | Introduction to Currency and Issuance System |
| `/whitepaper` | White paper reader with table of contents and illustrations |
| `/constitution` | Citizen Constitution Reader |
| `/ecosystem` | Product series and software entrance |
| `/privacy`、`/terms`、`/support` | Privacy, Terms & Support |

The open store channel in the mobile product usage page; the CitizenChain node obtains the corresponding platform attachment from the official release of GitHub. When no available entrance is provided, product release records and official announcements shall prevail.

<a id="content"></a>

## Where does the content come from?

- **white paper:**. The only text is `CitizenChainWhitepaper.md` in the root directory of the CitizenChain repository, and the pictures are located in the repository `assets/icons/`. Vite is packaged under the alias `@citizenchain` and does not maintain a separate copy of the official website text.
- **Civil Constitution:** The page reads the data of the supporting Worker through `/constitution/data`. Worker is responsible for its own chain reading and caching process, and the front-end displays the results; the static introduction and the actual text on the chain are processed separately.
- **product download:** provides store links according to page configuration, or query platform attachments from CitizenChain official release.

The official website is responsible for explanation and reading. The actual effective results of the identity, assets and governance on the chain are determined by CitizenChain, and the fund and signature operations are completed in the corresponding product.

<a id="development"></a>

## Native development and front-end building

Use Node.js `25.2.1`, press `package-lock.json` to install dependencies. The front-end is React, TypeScript, Vite and Tailwind; the Constitution Worker is located at `constitution/`.

First prepare the adjacent `citizenchain/` checkout, or set `CITIZENCHAIN_WHITEPAPER_ROOT` to the absolute path of CitizenChain containing the white paper and original image.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite outputs the actual local access address. Front-end development alone will not automatically assemble the `/constitution/data` Worker, and the relevant interfaces require corresponding local service environments.

Build front-end static resources:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

The product catalog is `target/build/dist/`. This is a front-end static build only, the full official delivery also includes the constitution workers, routing and publishing manifests.

The build entry limit for the current checkout of **:** `package.json`, product declarations and workflows still reference `scripts/build.mjs`, but this file is missing in the current repository, so `npm run dev`, `npm test` and complete automatic assembly cannot be executed directly according to their declarations. Listed above are the actual Vite entries; the complete build script needs to be completed in subsequent implementation tasks. This document is complete and its implementation will not be modified.

<a id="deploy"></a>

## Formal delivery and deployment

The official deployment targets Cloudflare Pages and contains the Constitution Worker maintained by this product. The existing release package can be obtained from the [Official releases](https://github.com/crcfrcn/citizenweb/releases). The supporting archive, JSON list and SHA-256 file should belong to the same version and submission.

1. Check that the website resources, constitution Worker, `_routes.json` and release version tags are included in the official delivery.
2. Press [`scripts/config.mjs`](../../../../scripts/config.mjs) to prepare the actual configuration and authorization corresponding to `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` and `COLDSIGN_PUBLICKEY`.
3. Prepare accurate release candidates, cold sign authorization, upload and readback deployment through [`scripts/publish.mjs`](../../../../scripts/publish.mjs) and existing console processes; do not save tokens in documentation or source code.
4. Check the custom domain name, HTTPS, page routing, body text, images, constitutional data, public version mark and actual download link.

Complete source code reconstruction is currently still limited by the missing scripts mentioned above; the deployability of the release package will be verified by the release portal based on real assets.

The current node download selector for macOS still matches `.dmg`, while the existing official attachment for CitizenChain uses `.zip`. If you encounter a download item that cannot be matched by the official website, you can enter [Official CitizenChain releases](https://github.com/crcfrcn/citizenchain/releases) to select the real attachment according to the platform; the source code matching rules must be repaired and synchronized by subsequent functions.

## Source code navigation

| path | Responsibilities |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Page routing and shared structure |
| [`frontend/pages/`](../../../../frontend/pages/) | Project introduction, ecology, white paper, constitution and public page |
| [`frontend/components/`](../../../../frontend/components/) | Header, footer, download and shared display components |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Source code aliases, caches and static build directories |
| [`constitution/`](../../../../constitution/) | Rust/WASM Constitutional Data Worker |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Configuration requirements and delivery entry statement |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Formal package verification, release authorization and Pages deployment |
| [`.github/workflows/`](../../../../.github/workflows/) | Formal build and delivery process statement |

## Documentation and License

[Website feature guide](../../../../CitizenWeb.md) · [CitizenChain and the whitepaper](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

The independent own code adopts [MIT](../../../../LICENSE), and third-party dependencies retain their respective licenses.

---

Machine-translated draft. Commands, paths and API identifiers are preserved. Refer to the Simplified Chinese source for technical meaning. [简体中文](../../../../README.md)
