<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Idioma"> <strong>Português</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="../de/README.md" lang="de" hreflang="de">Deutsch</a><br>
<a href="../it/README.md" lang="it" hreflang="it">Italiano</a><br>
<a href="../pt/README.md" lang="pt" hreflang="pt">Português ✓</a><br>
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

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="Logotipo CitizenWeb"></p>

# CitizenWeb

**Conheça o CitizenChain, leia as regras públicas e encontre a entrada do produto que mais combina com você.**

CitizenWeb é a introdução pública, a leitura do white paper e da constituição do cidadão e o portal de download de software para a série do cidadão. Ele ajuda os visitantes a compreender a visão do projeto sobre identidade, ativos e governança e a encontrar nós, CitizenApp, carteiras offline e outros produtos de suporte.

[Acesso e uso](#start) · [Navegação na página](#pages) · [Fonte do conteúdo](#content) · [Desenvolvimento nativo](#development) · [Implantação e entrega](#deploy)

![CitizenChain fornece a fonte principal do texto, o site oficial organiza pontos de leitura pública e de entrada de produtos, permitindo que os visitantes continuem trabalhando no produto correspondente](overview.svg)

<a id="start"></a>

## Como usar o site oficial

A entrada pública é [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Conheça o posicionamento de CitizenChain na página inicial e entre na introdução de tecnologia, governança e sistemas monetários.
2. Leia o Livro Branco ou a Constituição dos Cidadãos e use o índice do capítulo para localizar o conteúdo.
3. Selecione o produto e a plataforma de suporte na página de ecologia e insira o download atualmente aberto ou a entrada da loja.
4. Após a instalação, crie uma conta no produto correspondente, conecte-se à rede ou faça negócios; a leitura pública dispensa o envio de chaves privadas e frases mnemônicas.

![Entenda o projeto, leia as regras, selecione o produto, obtenha o software e entre no processo correspondente dos produtos](workflow.svg)

<a id="pages"></a>

## Navegação na página

| caminho | Leia o conteúdo |
|---|---|
| `/` | Página inicial do projeto e entrada principal |
| `/about` | Histórico do projeto |
| `/technology` | Introdução à arquitetura técnica |
| `/governance` | projeto de governança pública |
| `/tokenomics` | Introdução ao Sistema de Moeda e Emissão |
| `/whitepaper` | Leitor de white paper com índice e ilustrações |
| `/constitution` | Leitor de Constituição Cidadã |
| `/ecosystem` | Série de produtos e entrada de software |
| `/privacy`、`/terms`、`/support` | Privacidade, Termos e Suporte |

O canal de loja aberta na página de uso do produto móvel; o nó CitizenChain obtém o anexo da plataforma correspondente do lançamento oficial do GitHub. Quando nenhuma entrada disponível for fornecida, os registros de lançamento do produto e os anúncios oficiais prevalecerão.

<a id="content"></a>

## De onde vem o conteúdo?

- Documento técnico **:**. O único texto é `CitizenChainWhitepaper.md` no diretório raiz do armazém CitizenChain e as imagens estão localizadas no armazém `assets/icons/`. Vite é empacotado sob o pseudônimo `@citizenchain` e não mantém uma cópia separada do texto do site oficial.
- **Constituição Civil:** A página faz a leitura dos dados do Trabalhador apoiador através de `/constitution/data`. O Worker é responsável por seu próprio processo de leitura e cache da cadeia, e o front-end exibe os resultados; a introdução estática e o texto real na cadeia são processados ​​separadamente.
- Download do produto **:** fornece links de lojas de acordo com a configuração da página ou consulta anexos da plataforma do lançamento oficial do CitizenChain.

O site oficial é responsável pela explicação e leitura. Os resultados efetivos reais da identidade, ativos e governança na cadeia são determinados por CitizenChain, e as operações de fundo e assinatura são concluídas no produto correspondente.

<a id="development"></a>

## Desenvolvimento nativo e construção front-end

Use Node.js `25.2.1`, pressione `package-lock.json` para instalar dependências. O front-end é React, TypeScript, Vite e Tailwind; o Trabalhador da Constituição está localizado em `constitution/`.

Primeiro, prepare a verificação `citizenchain/` adjacente ou defina `CITIZENCHAIN_WHITEPAPER_ROOT` como o caminho absoluto de CitizenChain que contém o white paper e a imagem original.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite gera o endereço de acesso local real. O desenvolvimento front-end por si só não montará automaticamente o `/constitution/data` Worker, e as interfaces relevantes requerem ambientes de serviço locais correspondentes.

Crie recursos estáticos de front-end:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

O catálogo de produtos é `target/build/dist/`. Esta é apenas uma construção estática de front-end, a entrega oficial completa também inclui os trabalhadores da constituição, roteamento e publicação de manifestos.

O limite de entrada de construção para o checkout atual de **:** `package.json`, declarações de produto e fluxos de trabalho ainda fazem referência a `scripts/build.mjs`, mas este arquivo está faltando no armazém atual, portanto `npm run dev`, `npm test` e montagem automática completa não podem ser executados diretamente de acordo com seus declarações. Listadas acima estão as entradas reais do Vite; o script de construção completo precisa ser concluído nas tarefas de implementação subsequentes. Este documento está completo e sua implementação não será modificada.

<a id="deploy"></a>

## Entrega e implantação formais

A implantação oficial tem como alvo Cloudflare Pages e contém o Constitution Worker mantido por este produto. O pacote de lançamento existente pode ser obtido na página de lançamento oficial [Página oficial de lançamento](https://github.com/crcfrcn/citizenweb/releases). O arquivo de suporte, a lista JSON e o arquivo SHA-256 devem pertencer à mesma versão e envio.

1. Verifique se os recursos do site, constituição Worker, `_routes.json` e tags de versão de lançamento estão incluídos na entrega oficial.
2. Pressione [`scripts/config.mjs`](../../../../scripts/config.mjs) para preparar a configuração e autorização reais correspondentes a `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` e `COLDSIGN_PUBLICKEY`.
3. Preparar candidatos a lançamento precisos, autorização de assinatura a frio, upload e implantação de readback por meio de [`scripts/publish.mjs`](../../../../scripts/publish.mjs) e processos de console existentes; não salve tokens na documentação ou no código-fonte.
4. Verifique o nome de domínio personalizado, HTTPS, roteamento de página, corpo de texto, imagens, dados constitucionais, marca de versão pública e link de download real.

A reconstrução completa do código-fonte ainda é limitada pelos scripts ausentes mencionados acima; a capacidade de implantação do pacote de lançamento será verificada pelo portal de lançamento com base em ativos reais.

O seletor de download de nó atual para macOS ainda corresponde a `.dmg`, enquanto o anexo oficial existente para CitizenChain usa `.zip`. Se você encontrar um item de download que não pode ser correspondido pelo site oficial, você pode inserir [CitizenChain lançamento oficial](https://github.com/crcfrcn/citizenchain/releases) para selecionar o anexo real de acordo com a plataforma; as regras de correspondência do código-fonte devem ser reparadas e sincronizadas pelas funções subsequentes.

## Navegação do código-fonte

| caminho | Responsabilidades |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Roteamento de página e estrutura compartilhada |
| [`frontend/pages/`](../../../../frontend/pages/) | Introdução do projeto, ecologia, white paper, constituição e página pública |
| [`frontend/components/`](../../../../frontend/components/) | Componentes de cabeçalho, rodapé, download e exibição compartilhada |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Aliases de código-fonte, caches e diretórios de construção estáticos |
| [`constitution/`](../../../../constitution/) | Trabalhador de dados constitucionais Rust/WASM |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Requisitos de configuração e declaração de entrada de entrega |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Verificação formal de pacotes, autorização de lançamento e implantação de páginas |
| [`.github/workflows/`](../../../../.github/workflows/) | Declaração formal do processo de construção e entrega |

## Documentação e Licença

[Descrição do recurso do site oficial](../../../../CitizenWeb.md) · [CitizenChain e white papers](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

O código próprio independente adota [MIT](../../../../LICENSE), e as dependências de terceiros mantêm suas respectivas licenças.

---

Esta tradução é uma tradução automática; os comandos, caminhos e nomes de interface permanecem os mesmos e o significado técnico está sujeito ao texto original em chinês simplificado. [简体中文](../../../../README.md)
