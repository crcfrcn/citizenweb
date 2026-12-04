<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Lingua"> <strong>Italiano</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="../de/README.md" lang="de" hreflang="de">Deutsch</a><br>
<a href="../it/README.md" lang="it" hreflang="it">Italiano ✓</a><br>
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

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="Logo CitizenWeb"></p>

# CitizenWeb

**Scopri CitizenChain, leggi le regole pubbliche e trova l'ingresso del prodotto adatto a te.**

CitizenWeb è l'introduzione pubblica, la lettura del Libro bianco e della Costituzione dei cittadini e il portale di download del software per la serie Citizen. Aiuta i visitatori a comprendere la visione del progetto in termini di identità, risorse e governance e a trovare nodi, CitizenApp, portafogli offline e altri prodotti di supporto.

[Accesso e utilizzo](#start) · [Navigazione della pagina](#pages) · [Fonte del contenuto](#content) · [Sviluppo nativo](#development) · [Distribuzione e consegna](#deploy)

![CitizenChain fornisce la fonte principale del testo, il sito ufficiale organizza i punti di lettura pubblica e di ingresso del prodotto, consentendo ai visitatori di continuare a lavorare sul prodotto corrispondente](overview.svg)

<a id="start"></a>

## Come utilizzare il sito ufficiale

L'ingresso pubblico è [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Scopri il posizionamento di CitizenChain sulla home page e accedi all'introduzione della tecnologia, della governance e dei sistemi valutari.
2. Leggi il Libro bianco o la Costituzione dei cittadini e utilizza l'indice dei capitoli per individuare il contenuto.
3. Seleziona il prodotto e la piattaforma di supporto nella pagina dell'ecologia e inserisci il download attualmente aperto o l'ingresso del negozio.
4. Dopo l'installazione, crea un account nel prodotto corrispondente, connettiti alla rete o gestisci affari; la lettura pubblica non richiede l'invio di chiavi private e frasi mnemoniche.

![Capire il progetto, leggere le regole, selezionare il prodotto, ottenere il software ed entrare nel processo dei prodotti corrispondenti](workflow.svg)

<a id="pages"></a>

## Navigazione della pagina

| percorso | Leggi il contenuto |
|---|---|
| `/` | Homepage del progetto e ingresso principale |
| `/about` | Contesto del progetto |
| `/technology` | Introduzione all'architettura tecnica |
| `/governance` | disegno di governance pubblica |
| `/tokenomics` | Introduzione alla valuta e al sistema di emissione |
| `/whitepaper` | Lettore di white paper con sommario e illustrazioni |
| `/constitution` | Lettore della Costituzione del cittadino |
| `/ecosystem` | Serie di prodotti e ingresso software |
| `/privacy`、`/terms`、`/support` | Privacy, termini e supporto |

Il canale del negozio aperto nella pagina di utilizzo del prodotto mobile; il nodo CitizenChain ottiene il corrispondente allegato alla piattaforma dalla versione ufficiale di GitHub. Quando non viene fornito alcun ingresso disponibile, prevarranno i registri del rilascio del prodotto e gli annunci ufficiali.

<a id="content"></a>

## Da dove viene il contenuto?

- **Libro bianco:**. L'unico testo è `CitizenChainWhitepaper.md` nella directory principale del magazzino CitizenChain e le immagini si trovano nel magazzino `assets/icons/`. Vite è confezionato con l'alias `@citizenchain` e non mantiene una copia separata del testo del sito ufficiale.
- **Costituzione Civile:** La pagina legge i dati del Lavoratore sostenitore tramite `/constitution/data`. Worker è responsabile del proprio processo di lettura e memorizzazione nella cache della catena e il front-end visualizza i risultati; l'introduzione statica e il testo vero e proprio sulla catena vengono elaborati separatamente.
- Download del prodotto **:** fornisce collegamenti al negozio in base alla configurazione della pagina o allegati alla piattaforma di query dalla versione ufficiale CitizenChain.

Il sito ufficiale è responsabile della spiegazione e della lettura. I risultati effettivi ed effettivi dell'identità, del patrimonio e della governance sulla catena sono determinati da CitizenChain e le operazioni di fondo e firma vengono completate nel prodotto corrispondente.

<a id="development"></a>

## Sviluppo nativo e realizzazione front-end

Utilizza Node.js `25.2.1`, premi `package-lock.json` per installare le dipendenze. Il front-end è React, TypeScript, Vite e Tailwind; il Constitution Worker si trova in `constitution/`.

Preparare innanzitutto il checkout `citizenchain/` adiacente oppure impostare `CITIZENCHAIN_WHITEPAPER_ROOT` sul percorso assoluto di CitizenChain contenente il foglio bianco e l'immagine originale.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite restituisce l'effettivo indirizzo di accesso locale. Il solo sviluppo front-end non assemblerà automaticamente il lavoratore `/constitution/data` e le interfacce pertinenti richiedono ambienti di servizio locali corrispondenti.

Crea risorse statiche front-end:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

Il catalogo prodotti è `target/build/dist/`. Questa è solo una build statica front-end, la consegna ufficiale completa include anche i lavoratori della costituzione, l'instradamento e la pubblicazione dei manifest.

Il limite di voci di build per il checkout corrente di **:** `package.json`, le dichiarazioni di prodotto e i flussi di lavoro fanno ancora riferimento a `scripts/build.mjs`, ma questo file non è presente nel magazzino corrente, quindi `npm run dev`, `npm test` e l'assemblaggio automatico completo non possono essere eseguiti direttamente in base al loro dichiarazioni. Sopra sono elencate le voci effettive di Vite; lo script di compilazione completo deve essere completato nelle successive attività di implementazione. Questo documento è completo e la sua implementazione non verrà modificata.

<a id="deploy"></a>

## Consegna e distribuzione formale

La distribuzione ufficiale è destinata a Cloudflare Pages e contiene Constitution Worker gestito da questo prodotto. Il pacchetto di rilascio esistente può essere ottenuto dalla pagina di rilascio ufficiale [Pagina ufficiale di rilascio](https://github.com/crcfrcn/citizenweb/releases). L'archivio di supporto, l'elenco JSON e il file SHA-256 devono appartenere alla stessa versione e invio.

1. Controlla che le risorse del sito web, Constitution Worker, `_routes.json` e i tag della versione di rilascio siano inclusi nella consegna ufficiale.
2. Premere [`scripts/config.mjs`](../../../../scripts/config.mjs) per preparare la configurazione effettiva e l'autorizzazione corrispondente a `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` e `COLDSIGN_PUBLICKEY`.
3. Preparare candidati di rilascio accurati, autorizzazione con firma a freddo, distribuzione di caricamento e rilettura tramite [`scripts/publish.mjs`](../../../../scripts/publish.mjs) e processi della console esistenti; non salvare token nella documentazione o nel codice sorgente.
4. Controlla il nome di dominio personalizzato, HTTPS, il routing della pagina, il corpo del testo, le immagini, i dati costituzionali, il marchio della versione pubblica e il collegamento per il download effettivo.

La ricostruzione completa del codice sorgente è attualmente ancora limitata dagli script mancanti sopra menzionati; la distribuibilità del pacchetto di rilascio sarà verificata dal portale di rilascio sulla base di risorse reali.

L'attuale selettore di download del nodo per macOS corrisponde ancora a `.dmg`, mentre l'allegato ufficiale esistente per CitizenChain utilizza `.zip`. Se incontri un elemento di download che non può essere abbinato al sito Web ufficiale, puoi inserire [CitizenChain rilascio ufficiale](https://github.com/crcfrcn/citizenchain/releases) per selezionare l'allegato reale in base alla piattaforma; le regole di corrispondenza del codice sorgente devono essere riparate e sincronizzate dalle funzioni successive.

## Navigazione del codice sorgente

| percorso | Responsabilità |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Routing delle pagine e struttura condivisa |
| [`frontend/pages/`](../../../../frontend/pages/) | Presentazione del progetto, ecologia, libro bianco, costituzione e pagina pubblica |
| [`frontend/components/`](../../../../frontend/components/) | Intestazione, piè di pagina, download e componenti di visualizzazione condivisi |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Alias del codice sorgente, cache e directory di build statiche |
| [`constitution/`](../../../../constitution/) | Operatore dei dati costituzionali di Rust/WASM |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Requisiti di configurazione e dichiarazione di entrata di consegna |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Verifica formale del pacchetto, autorizzazione al rilascio e distribuzione delle pagine |
| [`.github/workflows/`](../../../../.github/workflows/) | Dichiarazione formale del processo di costruzione e consegna |

## Documentazione e licenza

[Descrizione delle caratteristiche del sito ufficiale](../../../../CitizenWeb.md) · [CitizenChain e white paper](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

Il proprio codice indipendente adotta [MIT](../../../../LICENSE) e le dipendenze di terze parti mantengono le rispettive licenze.

---

Questa traduzione è un traduttore automatico; i comandi, i percorsi e i nomi delle interfacce rimangono gli stessi e il significato tecnico è soggetto al testo originale in cinese semplificato. [简体中文](../../../../README.md)
