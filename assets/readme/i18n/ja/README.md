<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="言語"> <strong>日本語</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="../de/README.md" lang="de" hreflang="de">Deutsch</a><br>
<a href="../it/README.md" lang="it" hreflang="it">Italiano</a><br>
<a href="../pt/README.md" lang="pt" hreflang="pt">Português</a><br>
<a href="../ru/README.md" lang="ru" hreflang="ru">Русский</a><br>
<a href="../ar/README.md" lang="ar" hreflang="ar">العربية</a><br>
<a href="../hi/README.md" lang="hi" hreflang="hi">हिन्दी</a><br>
<a href="../ja/README.md" lang="ja" hreflang="ja">日本語 ✓</a><br>
<a href="../ko/README.md" lang="ko" hreflang="ko">한국어</a><br>
<a href="../id/README.md" lang="id" hreflang="id">Bahasa Indonesia</a><br>
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="CitizenWeb ロゴ"></p>

# シチズンウェブ・CitizenWeb

**CitizenChain について学び、公開ルールを読んで、自分に合った製品の入り口を見つけてください。**

CitizenWeb は、Citizen シリーズの一般向けの紹介、白書と市民憲法の閲覧、およびソフトウェア ダウンロード ポータルです。これは、訪問者がアイデンティティ、資産、ガバナンスのプロジェクト ビジョンを理解し、ノード、CitizenApp、オフライン ウォレット、その他のサポート製品を見つけるのに役立ちます。

[アクセスと利用](#start) · [ページナビゲーション](#pages) · [コンテンツソース](#content) · [ネイティブ開発](#development) · [展開と納入](#deploy)

![公式ウェブサイトは本文のソースを提供しCitizenChain、公開閲覧および商品エントリーポイントを整理し、訪問者が対応する製品の作業を継続できるようにしています](overview.svg) を操作します。

<a id="start"></a>

## 公式ウェブサイトの使い方

一般の入り口は [www.crcfrcn.com](https://www.crcfrcn.com/) です。

1. ホームページでCitizenChainポジショニングについて学び、テクノロジー、ガバナンス、金融システムの導入ページに入ってみてください。
2. ホワイトペーパーや市民憲法を読み、チャプターディレクトリを使って内容を探してください。
3. エコシステムページで、現在開いているダウンロードまたはストアポータルにアクセスする製品およびサポートプラットフォームを選択します。
4. インストール後、アカウントを作成したり、ネットワークに接続したり、対応する製品内で業務を処理したりできます。 公開リーディングには秘密鍵や記憶法の提出は必要ありません。

![プロジェクトを理解し、ルールを読み、製品を選び、ソフトウェアを入手し、対応する製品のプロセスに入る](workflow.svg)

<a id="pages"></a>

## ページナビゲーション

| 経路 | 内容を読む |
|---|---|
| `/` | プロジェクトホームページとメインエントランス |
| `/about` | プロジェクトの背景 |
| `/technology` | 技術アーキテクチャの概要 |
| `/governance` | 公共統治の設計 |
| `/tokenomics` | 通貨および発行制度の概要 |
| `/whitepaper` | 目次と図示付きホワイトペーパーリーダー |
| `/constitution` | 市民憲法リーダー |
| `/ecosystem` | シリーズ製品およびソフトウェアエントリー |
| `/privacy`、`/terms`、`/support` | プライバシー、利用規約、サポート |

モバイル製品の利用ページはストアチャネルを開きます。 ノードCitizenChain公式のGitHubリリースから対応するプラットフォーム添付ファイルを取得します。 利用可能な応募がない場合には、製品リリース記録および公式発表が優先される。

<a id="content"></a>

## コンテンツはどこから来たのですか?

- **ホワイトペーパー:**。唯一のテキストは CitizenChain ウェアハウスのルート ディレクトリにある `CitizenChainWhitepaper.md` で、写真はウェアハウス `assets/icons/` にあります。 Vite は `@citizenchain` というエイリアスでパッケージ化されており、公式 Web サイトのテキストの別のコピーは保持されていません。
- **民事憲法:** このページは、`/constitution/data` を通じてサポートする労働者のデータを読み取ります。ワーカーは独自のチェーン読み取りおよびキャッシュ プロセスを担当し、フロントエンドが結果を表示します。チェーン上の静的な導入部分と実際のテキストは別々に処理されます。
- **製品ダウンロード:** は、ページ構成に従ってストア リンクを提供するか、CitizenChain 公式リリースからのクエリ プラットフォーム添付ファイルを提供します。

公式ウェブサイトは説明と閲覧を担当します。オンチェーンのアイデンティティ、資産、ガバナンスの実際の有効性はCitizenChainによって決定され、資金や署名操作は対応する製品内で完了します。

<a id="development"></a>

## ネイティブ開発とフロントエンド構築

Node.js `25.2.1` を使用し、`package-lock.json` を押して依存関係をインストールします。フロントエンドは React、TypeScript、Vite、Tailwind です。憲法ワーカーの所在地は `constitution/` です。

まず、隣接する `citizenchain/` チェックアウトを準備するか、`CITIZENCHAIN_WHITEPAPER_ROOT` をホワイト ペーパーと元の画像を含む CitizenChain の絶対パスに設定します。

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite は実際のローカル アクセス アドレスを出力します。フロントエンド開発だけでは `/constitution/data` ワーカーは自動的にアセンブルされず、関連するインターフェイスには対応するローカル サービス環境が必要です。

フロントエンドの静的リソースを構築する:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

製品カタログは`target/build/dist/`です。これはフロントエンドの静的ビルドのみであり、完全な公式配信には憲法ワーカー、ルーティング、およびマニフェストの公開も含まれます。

**の現在のチェックアウトのビルド エントリ制限:** `package.json`、製品宣言とワークフローは引き続き `scripts/build.mjs` を参照しますが、このファイルは現在のウェアハウスにないため、`npm run dev`、`npm test` および完全な自動アセンブリは、それらの規則に従って直接実行できません。宣言。上にリストしたのは実際の Vite エントリです。完全なビルド スクリプトは、後続の実装タスクで完了する必要があります。この文書は完全であり、その実装は変更されません。

<a id="deploy"></a>

## 正式な納品と展開

公式な展開ターゲットはCloudflare Pagesであり、この製品によって管理されているConstitution Workerも含まれています。 既存のリリースパッケージは[公式リリースページ](https://github.com/crcfrcn/citizenweb/releases)、付属のアーカイブ、JSONリスト、SHA-256ファイルは同一のバージョンおよび提出物に属している必要があります。

1. 公式配信に含まれるウェブサイトのリソース、コンstitution worker、`_routes.json`、リリースバージョンタグをすべて確認してください。
2. [`scripts/config.mjs`](../../../../scripts/config.mjs)に応じて、`CLOUDFLARE_ACCOUNT`、`PAGES_DEPLOY`、`COLDSIGN_PUBLICKEY`に対応する実際の構成と認可を準備してください。
3. [`scripts/publish.mjs`](../../../../scripts/publish.mjs)および既存のコンソールプロセスを通じて、正確な候補リリース、コールド署名認証、アップロードおよび読み返し展開に備える。 ドキュメントやソースコードにトークンを保存しないでください。
4. カスタムドメイン名、HTTPS、ページルーティング、本文、画像、憲法データ、公開バージョンタグ、実際のダウンロードリンクを確認します。

完全なソースコードの再構築は、前述の欠落したスクリプトによって依然として制限されています。 リリースパッケージの展開可能性は、リリースポータルによって実際の資産と照合されて検証されます。

現在のノードダウンロードセレクタは依然としてmacOS `.dmg`に対応していますが、既存の公式添付ファイルCitizenChain `.zip`を使用しています。 公式サイトからは特定できないダウンロードが見つかる場合は、公式[CitizenChain公式リリース](https://github.com/crcfrcn/citizenchain/releases)にアクセスし、プラットフォームごとに本物の添付ファイルを選択できます。 ソースコードのマッチングルールは、その後の機能修正によって同期される必要があります。

## ソースコードナビゲーション

| 経路 | 責任 |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | ページルーティングと共有構造 |
| [`frontend/pages/`](../../../../frontend/pages/) | プロジェクト紹介、生態学、ホワイトペーパー、憲法、公開ページ |
| [`frontend/components/`](../../../../frontend/components/) | ヘッダー、フッター、ダウンロード、共有ディスプレイコンポーネント |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | ソースコードのエイリアス、キャッシュ、および静的ビルドディレクトリ |
| [`constitution/`](../../../../constitution/) | Rust/WASM 憲法データワーカー |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | 要件と配信エントリーステートメントの設定 |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | 正式パッケージ検証、リリース承認、およびページの展開 |
| [`.github/workflows/`](../../../../.github/workflows/) | 正式なビルドおよび納品プロセスステートメント |

## ドキュメントおよびライセンス

[公式ウェブサイト機能説明](../../../../CitizenWeb.md) · [CitizenChainおよびホワイトペーパー](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

独立した独自コードは[MIT](../../../../LICENSE)を使用し、第三者はそれぞれのライセンスを保持します。

---

この翻訳は機械翻訳です。 コマンド、パス、インターフェース名は変更されず、技術的な意味は中国語簡体字の原文に基づいています。 [简体中文](../../../../README.md)
