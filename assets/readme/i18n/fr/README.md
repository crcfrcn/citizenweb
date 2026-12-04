<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Langue"> <strong>Français</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français ✓</a><br>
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

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="Logo CitizenWeb"></p>

# CitoyenWeb · CitizenWeb

**Découvrez CitizenChain, lisez le règlement public et trouvez l'entrée produit qui vous convient.**

CitizenWeb est l'introduction publique, la lecture du livre blanc et de la constitution citoyenne, ainsi que le portail de téléchargement de logiciels pour la série citoyenne. Il aide les visiteurs à comprendre la vision du projet en matière d'identité, d'actifs et de gouvernance, et à trouver des nœuds, CitizenApp, des portefeuilles hors ligne et d'autres produits de support.

[Accès et utilisation](#start) · [Navigation dans les pages](#pages) · [Source du contenu](#content) · [Développement autochtone](#development) · [Déploiement et livraison](#deploy)

![CitizenChain fournit la source principale du texte, le site officiel organise les points de lecture publique et d’entrée des produits, permettant aux visiteurs de continuer à travailler sur le produit correspondant](overview.svg)

<a id="start"></a>

## Comment utiliser le site officiel

L'entrée publique est [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Découvrez le positionnement de CitizenChain sur la page d'accueil et entrez dans l'introduction de la technologie, de la gouvernance et des systèmes monétaires.
2. Lisez le Livre blanc ou la Constitution citoyenne et utilisez la table des matières des chapitres pour localiser le contenu.
3. Sélectionnez le produit et la plateforme d'assistance sur la page écologie et entrez le téléchargement ou l'entrée du magasin actuellement ouvert.
4. Après l'installation, créez un compte dans le produit correspondant, connectez-vous au réseau ou gérez vos affaires ; la lecture publique ne nécessite pas la soumission de clés privées et de phrases mnémoniques.

![Comprendre le projet, lire les règles, sélectionner le produit, obtenir le logiciel, et entrer dans le processus des produits correspondants](workflow.svg)

<a id="pages"></a>

## Navigation dans les pages

| chemin | Lire le contenu |
|---|---|
| `/` | Page d'accueil du projet et entrée principale |
| `/about` | Contexte du projet |
| `/technology` | Introduction à l'architecture technique |
| `/governance` | conception de la gouvernance publique |
| `/tokenomics` | Introduction au système de monnaie et d'émission |
| `/whitepaper` | Lecteur de livre blanc avec table des matières et illustrations |
| `/constitution` | Lecteur de Constitution citoyenne |
| `/ecosystem` | Série de produits et entrée de logiciels |
| `/privacy`、`/terms`、`/support` | Confidentialité, conditions et assistance |

Le canal du magasin ouvert dans la page d'utilisation du produit mobile ; le nœud CitizenChain obtient la pièce jointe de plate-forme correspondante à partir de la version officielle de GitHub. Lorsqu'aucune entrée disponible n'est fournie, les enregistrements de sortie de produit et les annonces officielles prévaudront.

<a id="content"></a>

## D'où vient le contenu ?

- Livre blanc **:**. Le seul texte est `CitizenChainWhitepaper.md` dans le répertoire racine de l'entrepôt CitizenChain et les images se trouvent dans l'entrepôt `assets/icons/`. Vite est emballé sous l'alias `@citizenchain` et ne conserve pas de copie distincte du texte du site officiel.
- **Constitution civile :** La page lit les données du travailleur de soutien via `/constitution/data`. Worker est responsable de son propre processus de lecture de chaîne et de mise en cache, et le frontal affiche les résultats ; l'introduction statique et le texte réel sur la chaîne sont traités séparément.
- Téléchargement du produit **:** fournit des liens de magasin en fonction de la configuration de la page ou des pièces jointes de la plate-forme de requête à partir de la version officielle de CitizenChain.

Le site officiel est responsable de l'explication et de la lecture. Les résultats effectifs réels de l'identité, des actifs et de la gouvernance sur la chaîne sont déterminés par CitizenChain, et les opérations de fonds et de signature sont réalisées dans le produit correspondant.

<a id="development"></a>

## Développement natif et construction front-end

Utilisez Node.js `25.2.1`, appuyez sur `package-lock.json` pour installer les dépendances. Le front-end est React, TypeScript, Vite et Tailwind ; le travailleur constitutionnel est situé à `constitution/`.

Préparez d'abord la caisse `citizenchain/` adjacente ou définissez `CITIZENCHAIN_WHITEPAPER_ROOT` sur le chemin absolu de CitizenChain contenant le livre blanc et l'image originale.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite affiche l'adresse d'accès locale réelle. Le développement frontal à lui seul n'assemblera pas automatiquement le `/constitution/data` Worker, et les interfaces pertinentes nécessitent des environnements de service locaux correspondants.

Créez des ressources statiques frontales :

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

Le catalogue de produits est `target/build/dist/`. Il s'agit d'une version statique frontale uniquement, la livraison officielle complète comprend également les travailleurs de la constitution, le routage et la publication des manifestes.

La limite d'entrée de construction pour la récupération actuelle de **:** `package.json`, les déclarations de produits et les flux de travail font toujours référence à `scripts/build.mjs`, mais ce fichier est manquant dans l'entrepôt actuel, donc `npm run dev`, `npm test` et l'assemblage automatique complet ne peuvent pas être exécutés directement en fonction de leurs déclarations. Ci-dessus figurent les entrées Vite réelles ; le script de construction complet doit être complété lors des tâches d'implémentation ultérieures. Ce document est complet et sa mise en œuvre ne sera pas modifiée.

<a id="deploy"></a>

## Livraison et déploiement formels

Le déploiement officiel cible Cloudflare Pages et contient le Constitution Worker maintenu par ce produit. Le package de version existant peut être obtenu à partir de la page de version officielle de [Page officielle de la sortie](https://github.com/crcfrcn/citizenweb/releases). L'archive de support, la liste JSON et le fichier SHA-256 doivent appartenir à la même version et à la même soumission.

1. Vérifiez que les ressources du site Web, la constitution Worker, `_routes.json` et les balises de version sont incluses dans la livraison officielle.
2. Appuyez sur [`scripts/config.mjs`](../../../../scripts/config.mjs) pour préparer la configuration et l'autorisation réelles correspondant à `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` et `COLDSIGN_PUBLICKEY`.
3. Préparer des versions candidates précises, une autorisation de signature à froid, un déploiement de téléchargement et de relecture via [`scripts/publish.mjs`](../../../../scripts/publish.mjs) et les processus de console existants ; ne sauvegardez pas les jetons dans la documentation ou le code source.
4. Vérifiez le nom de domaine personnalisé, HTTPS, le routage des pages, le corps du texte, les images, les données constitutionnelles, la marque de version publique et le lien de téléchargement réel.

La reconstruction complète du code source est actuellement encore limitée par les scripts manquants mentionnés ci-dessus ; la déployabilité du package de publication sera vérifiée par le portail de publication sur la base d'actifs réels.

Le sélecteur de téléchargement de nœud actuel pour macOS correspond toujours à `.dmg`, tandis que la pièce jointe officielle existante pour CitizenChain utilise `.zip`. Si vous rencontrez un élément téléchargé qui ne peut pas être égalé par le site officiel, vous pouvez saisir la version officielle [CitizenChain communiqué officiel](https://github.com/crcfrcn/citizenchain/releases) pour sélectionner la pièce jointe réelle en fonction de la plate-forme ; les règles de correspondance du code source doivent être réparées et synchronisées par les fonctions suivantes.

## Navigation dans le code source

| chemin | Responsabilités |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Routage des pages et structure partagée |
| [`frontend/pages/`](../../../../frontend/pages/) | Présentation du projet, écologie, livre blanc, constitution et page publique |
| [`frontend/components/`](../../../../frontend/components/) | Composants d’en-tête, de pied de page, de téléchargement et d’affichage partagé |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Alias de code source, caches et répertoires de construction statiques |
| [`constitution/`](../../../../constitution/) | Travailleur de données constitutionnelles Rust/WASM |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Exigences de configuration et déclaration de saisie de livraison |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Vérification formelle du package, autorisation de publication et déploiement de Pages |
| [`.github/workflows/`](../../../../.github/workflows/) | Déclaration formelle du processus de construction et de livraison |

## Documentation et licence

Description des fonctions du site Web officiel de [Description des fonctionnalités du site officiel](../../../../CitizenWeb.md) · [CitizenChain et livres blancs](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

Le propre code indépendant adopte [MIT](../../../../LICENSE) et les dépendances tierces conservent leurs licences respectives.

---

Cette traduction est une traduction automatique ; les commandes, chemins et noms d'interface restent les mêmes et la signification technique est soumise au texte original en chinois simplifié. [简体中文](../../../../README.md)
