<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Sprache"> <strong>Deutsch</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="../de/README.md" lang="de" hreflang="de">Deutsch ✓</a><br>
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

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="CitizenWeb-Logo"></p>

# CitizenWeb

**Erfahren Sie mehr über CitizenChain, lesen Sie die öffentlichen Regeln und finden Sie den Produktzugang, der zu Ihnen passt.**

CitizenWeb ist das öffentliche Einführungs-, Whitepaper- und Bürgerverfassungsleseportal sowie das Software-Download-Portal für die Bürgerreihe. Es hilft Besuchern, die Projektvision von Identität, Vermögenswerten und Governance zu verstehen und Knoten, CitizenApp, Offline-Wallets und andere unterstützende Produkte zu finden.

[Zugang und Nutzung](#start) · [Seitennavigation](#pages) · [Inhaltsquelle](#content) · [Indigene Entwicklung](#development) · [Einsatz und Auslieferung](#deploy)

![CitizenChain liefert die Haupttextquelle, organisiert die offizielle Website öffentliche Lese- und Produkteingangspunkte, sodass Besucher weiter an dem entsprechenden Produkt arbeiten können](overview.svg)

<a id="start"></a>

## So nutzen Sie die offizielle Website

Der öffentliche Eingang ist [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Erfahren Sie auf der Homepage mehr über die Positionierung von CitizenChain und nehmen Sie an der Einführung von Technologie, Governance und Währungssystemen teil.
2. Lesen Sie das Weißbuch oder die Bürgerverfassung und nutzen Sie das Inhaltsverzeichnis des Kapitels, um den Inhalt zu finden.
3. Wählen Sie auf der Ökologie-Seite das Produkt und die Support-Plattform aus und geben Sie den aktuell geöffneten Download- oder Store-Eingang ein.
4. Erstellen Sie nach der Installation ein Konto im entsprechenden Produkt, stellen Sie eine Verbindung zum Netzwerk her oder wickeln Sie Geschäfte ab. Für die öffentliche Lesung ist die Übermittlung privater Schlüssel und mnemonischer Phrasen nicht erforderlich.

![Verstehen Sie das Projekt, lesen Sie die Regeln, wählen Sie das Produkt aus, erhalten Sie die Software und treten Sie in den Prozess der entsprechenden Produkte ein](workflow.svg)

<a id="pages"></a>

## Seitennavigation

| Pfad | Inhalt lesen |
|---|---|
| `/` | Projekthomepage und Haupteingang |
| `/about` | Projekthintergrund |
| `/technology` | Einführung in die technische Architektur |
| `/governance` | Gestaltung der öffentlichen Governance |
| `/tokenomics` | Einführung in das Währungs- und Emissionssystem |
| `/whitepaper` | Whitepaper-Reader mit Inhaltsverzeichnis und Abbildungen |
| `/constitution` | Leser der Bürgerverfassung |
| `/ecosystem` | Produktserien- und Softwareeinstieg |
| `/privacy`、`/terms`、`/support` | Datenschutz, Nutzungsbedingungen und Support |

Der offene Store-Kanal auf der Seite zur mobilen Produktnutzung; Der CitizenChain-Knoten erhält den entsprechenden Plattformanhang aus der offiziellen Version von GitHub. Wenn kein verfügbarer Zugang bereitgestellt wird, haben die Produktveröffentlichungsaufzeichnungen und offiziellen Ankündigungen Vorrang.

<a id="content"></a>

## Woher kommen die Inhalte?

- **Whitepaper:**. Der einzige Text ist `CitizenChainWhitepaper.md` im Stammverzeichnis des CitizenChain-Warehouses, und die Bilder befinden sich im Warehouse `assets/icons/`. Vite ist unter dem Pseudonym `@citizenchain` verpackt und verwaltet keine separate Kopie des offiziellen Website-Textes.
- **Zivilverfassung:** Die Seite liest die Daten des unterstützenden Arbeitnehmers über `/constitution/data`. Der Worker ist für seinen eigenen Kettenlese- und Caching-Prozess verantwortlich, und das Front-End zeigt die Ergebnisse an. Die statische Einleitung und der eigentliche Text in der Kette werden getrennt verarbeitet.
- **-Produkt-Download:** stellt Store-Links entsprechend der Seitenkonfiguration bereit oder fragt Plattformanhänge aus der offiziellen CitizenChain-Version ab.

Für die Erklärung und Lektüre ist die offizielle Website verantwortlich. Die tatsächlichen effektiven Ergebnisse der Identität, Vermögenswerte und Governance in der Kette werden durch CitizenChain bestimmt, und die Fonds- und Signaturvorgänge werden im entsprechenden Produkt abgeschlossen.

<a id="development"></a>

## Native Entwicklung und Front-End-Building

Verwenden Sie Node.js `25.2.1` und drücken Sie `package-lock.json`, um Abhängigkeiten zu installieren. Das Frontend ist React, TypeScript, Vite und Tailwind; Der Constitution Worker befindet sich unter `constitution/`.

Bereiten Sie zunächst den nebenstehenden `citizenchain/`-Checkout vor oder setzen Sie `CITIZENCHAIN_WHITEPAPER_ROOT` auf den absoluten Pfad von CitizenChain, der das Whitepaper und das Originalbild enthält.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite gibt die tatsächliche lokale Zugriffsadresse aus. Durch die Front-End-Entwicklung allein wird der `/constitution/data` Worker nicht automatisch zusammengestellt, und die relevanten Schnittstellen erfordern entsprechende lokale Serviceumgebungen.

Erstellen Sie statische Front-End-Ressourcen:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

Der Produktkatalog lautet `target/build/dist/`. Dies ist nur ein statischer Front-End-Build. Die vollständige offizielle Bereitstellung umfasst auch die Verfassungsarbeiter, das Routing und die Veröffentlichung von Manifesten.

Das Build-Eintragslimit für den aktuellen Checkout von **:** `package.json`, Produktdeklarationen und Workflows verweisen immer noch auf `scripts/build.mjs`, aber diese Datei fehlt im aktuellen Warehouse, sodass `npm run dev`, `npm test` und die vollständige automatische Montage nicht direkt gemäß ihren Deklarationen ausgeführt werden können. Oben sind die tatsächlichen Vite-Einträge aufgeführt; Das vollständige Build-Skript muss in nachfolgenden Implementierungsaufgaben abgeschlossen werden. Dieses Dokument ist vollständig und seine Implementierung wird nicht geändert.

<a id="deploy"></a>

## Formelle Lieferung und Bereitstellung

Die offizielle Bereitstellung zielt auf Cloudflare Pages ab und enthält den von diesem Produkt verwalteten Constitution Worker. Das vorhandene Release-Paket kann von der offiziellen Release-Seite [Offizielle Veröffentlichungsseite](https://github.com/crcfrcn/citizenweb/releases) bezogen werden. Das unterstützende Archiv, die JSON-Liste und die SHA-256-Datei sollten zur gleichen Version und Einreichung gehören.

1. Überprüfen Sie, ob die Website-Ressourcen, Constitution Worker, `_routes.json` und Release-Versions-Tags in der offiziellen Lieferung enthalten sind.
2. Drücken Sie [`scripts/config.mjs`](../../../../scripts/config.mjs), um die tatsächliche Konfiguration und Autorisierung entsprechend `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` und `COLDSIGN_PUBLICKEY` vorzubereiten.
3. Bereiten Sie mithilfe von [`scripts/publish.mjs`](../../../../scripts/publish.mjs) und vorhandenen Konsolenprozessen genaue Release-Kandidaten, Cold-Sign-Autorisierung, Upload- und Readback-Bereitstellung vor. Speichern Sie Token nicht in der Dokumentation oder im Quellcode.
4. Überprüfen Sie den benutzerdefinierten Domänennamen, HTTPS, Seitenrouting, Textkörper, Bilder, Verfassungsdaten, öffentliche Versionsmarkierung und den tatsächlichen Download-Link.

Die vollständige Rekonstruktion des Quellcodes wird derzeit noch durch die oben genannten fehlenden Skripte eingeschränkt; Die Bereitstellungsfähigkeit des Release-Pakets wird vom Release-Portal anhand realer Assets überprüft.

Der aktuelle Node-Download-Selektor für macOS entspricht immer noch `.dmg`, während der bestehende offizielle Anhang für CitizenChain `.zip` verwendet. Wenn Sie auf ein Download-Element stoßen, das nicht mit der offiziellen Website übereinstimmt, können Sie [CitizenChain offizielle Veröffentlichung](https://github.com/crcfrcn/citizenchain/releases) eingeben, um den tatsächlichen Anhang entsprechend der Plattform auszuwählen. Die Quellcode-Abgleichsregeln müssen von nachfolgenden Funktionen repariert und synchronisiert werden.

## Quellcode-Navigation

| Pfad | Verantwortlichkeiten |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Seitenweiterleitung und gemeinsame Struktur |
| [`frontend/pages/`](../../../../frontend/pages/) | Projektvorstellung, Ökologie, Whitepaper, Verfassung und öffentliche Seite |
| [`frontend/components/`](../../../../frontend/components/) | Header-, Footer-, Download- und freigegebene Anzeigekomponenten |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Quellcode-Aliase, Caches und statische Build-Verzeichnisse |
| [`constitution/`](../../../../constitution/) | Rust/WASM-Verfassungsdatenarbeiter |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Konfigurationsanforderungen und Liefereingangserklärung |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Formale Paketüberprüfung, Freigabeautorisierung und Seitenbereitstellung |
| [`.github/workflows/`](../../../../.github/workflows/) | Formelle Erklärung zum Bau- und Lieferungsprozess |

## Dokumentation und Lizenz

[Offizielle Website-Feature-Beschreibung](../../../../CitizenWeb.md) · [CitizenChain und Weißbücher](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

Der unabhängige eigene Code übernimmt [MIT](../../../../LICENSE), und Abhängigkeiten von Drittanbietern behalten ihre jeweiligen Lizenzen.

---

Bei dieser Übersetzung handelt es sich um eine maschinelle Übersetzung; Die Befehle, Pfade und Schnittstellennamen bleiben gleich und die technische Bedeutung unterliegt dem ursprünglichen Text in vereinfachtem Chinesisch. [简体中文](../../../../README.md)
