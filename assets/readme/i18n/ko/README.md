<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="언어"> <strong>한국어</strong></summary>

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
<a href="../ja/README.md" lang="ja" hreflang="ja">日本語</a><br>
<a href="../ko/README.md" lang="ko" hreflang="ko">한국어 ✓</a><br>
<a href="../id/README.md" lang="id" hreflang="id">Bahasa Indonesia</a><br>
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="CitizenWeb 로고"></p>

# 시티즌웹 · CitizenWeb

**CitizenChain에 대해 알아보고, 공개 규칙을 읽고, 귀하에게 적합한 제품 입구를 찾으십시오.**

CitizenWeb는 시민 시리즈의 공개 소개, 백서 및 시민 헌법 낭독, 소프트웨어 다운로드 포털입니다. 방문자가 ID, 자산 및 거버넌스에 대한 프로젝트 비전을 이해하고 노드, CitizenApp, 오프라인 지갑 및 기타 지원 제품을 찾는 데 도움이 됩니다.

[접근 및 사용](#start) · [페이지 탐색](#pages) · [콘텐츠 출처](#content) · [토착 개발](#development) · [배치 및 전달](#deploy)

![공식 웹사이트는 본문 소스를 제공CitizenChain 공개 읽기 및 제품 진입 지점을 정리하여 방문자가 해당 제품에 계속 작업을 할 수 있도록 합니다](overview.svg)에 대해 계속 작업합니다.

<a id="start"></a>

## 공식 홈페이지 이용방법

공용 입구는 [www.crcfrcn.com](https://www.crcfrcn.com/)입니다.

1. 홈페이지에서 CitizenChain의 포지셔닝에 대해 알아보고 기술, 거버넌스 및 통화 시스템 소개를 입력하세요.
2. 백서나 시민헌법을 읽고 각 장의 목차를 사용하여 내용을 찾으세요.
3. 생태 페이지에서 제품 및 지원 플랫폼을 선택하고 현재 열려 있는 다운로드 또는 매장 입구를 입력하세요.
4. 설치 후 해당 제품에 계정을 생성하거나 네트워크에 연결하거나 업무를 처리합니다. 공개 독서에는 개인 키 및 니모닉 문구 제출이 필요하지 않습니다.

![프로젝트를 이해하고, 규칙을 읽고, 제품을 선택하고, 소프트웨어를 획득하고, 해당 제품의 프로세스에 참여하세요](workflow.svg)

<a id="pages"></a>

## 페이지 탐색

| 경로 | 콘텐츠 읽기 |
|---|---|
| `/` | 프로젝트 홈페이지 및 정문 |
| `/about` | 프로젝트 배경 |
| `/technology` | 기술 아키텍처 소개 |
| `/governance` | 공공 거버넌스 디자인 |
| `/tokenomics` | 화폐 및 발행시스템 소개 |
| `/whitepaper` | 목차와 그림이 포함된 백서 리더 |
| `/constitution` | 시민헌법 독자 |
| `/ecosystem` | 제품 시리즈 및 소프트웨어 도입 |
| `/privacy`、`/terms`、`/support` | 개인정보 보호, 이용 약관 및 지원 |

모바일 상품 이용 페이지 내 오픈스토어 채널 CitizenChain 노드는 GitHub 공식 릴리스에서 해당 플랫폼 연결을 얻습니다. 이용 가능한 입장이 제공되지 않는 경우 제품 출시 기록 및 공식 발표가 우선합니다.

<a id="content"></a>

## 콘텐츠의 출처는 어디인가요?

- **백서:**. 유일한 텍스트는 CitizenChain 창고의 루트 디렉터리에 있는 `CitizenChainWhitepaper.md`이고 그림은 `assets/icons/` 창고에 있습니다. Vite는 `@citizenchain`라는 별칭으로 패키지되어 있으며 공식 웹사이트 텍스트의 별도 사본을 유지하지 않습니다.
- **시민 헌법:** 이 페이지는 `/constitution/data`를 통해 지원하는 작업자의 데이터를 읽습니다. 작업자는 자체 체인 읽기 및 캐싱 프로세스를 담당하며 프런트 엔드는 결과를 표시합니다. 정적 소개와 체인의 실제 텍스트는 별도로 처리됩니다.
- **제품 다운로드:**는 페이지 구성에 따라 스토어 링크를 제공하거나 CitizenChain 공식 릴리스의 쿼리 플랫폼 첨부 파일을 제공합니다.

설명과 열람은 공식 홈페이지에서 담당합니다. 체인의 신원, 자산 및 거버넌스의 실제 효과적인 결과는 CitizenChain에 의해 결정되며 자금 및 서명 작업은 해당 제품에서 완료됩니다.

<a id="development"></a>

## 네이티브 개발 및 프런트엔드 구축

Node.js `25.2.1`를 사용하고 `package-lock.json`를 눌러 종속 항목을 설치하세요. 프런트 엔드는 React, TypeScript, Vite 및 Tailwind입니다. Constitution Worker는 `constitution/`에 있습니다.

먼저 인접한 `citizenchain/` 체크아웃을 준비하거나 `CITIZENCHAIN_WHITEPAPER_ROOT`를 백서와 원본 이미지가 포함된 CitizenChain의 절대 경로로 설정합니다.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite는 실제 로컬 액세스 주소를 출력합니다. 프런트엔드 개발만으로는 `/constitution/data` 작업자가 자동으로 조립되지 않으며 관련 인터페이스에는 해당 로컬 서비스 환경이 필요합니다.

프런트엔드 정적 리소스 구축:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

제품 카탈로그는 `target/build/dist/`입니다. 이는 프런트엔드 정적 빌드일 뿐이며 전체 공식 제공에는 구성 작업자, 라우팅 및 게시 매니페스트도 포함됩니다.

**의 현재 체크아웃에 대한 빌드 항목 제한:** `package.json`, 제품 선언 및 작업 흐름은 여전히 `scripts/build.mjs`를 참조하지만 이 파일은 현재 창고에 없기 때문에 `npm run dev`, `npm test` 및 완전한 자동 조립을 해당 지침에 따라 직접 실행할 수 없습니다. 선언. 위에 나열된 것은 실제 Vite 항목입니다. 전체 빌드 스크립트는 후속 구현 작업에서 완료되어야 합니다. 이 문서는 완전하며 그 구현은 수정되지 않습니다.

<a id="deploy"></a>

## 공식 전달 및 배포

공식 배포는 Cloudflare Pages를 대상으로 하며 이 제품에서 유지 관리하는 Constitution Worker를 포함합니다. 기존 릴리스 패키지는 [공식 출시 페이지](https://github.com/crcfrcn/citizenweb/releases)에서 얻을 수 있습니다. 지원 아카이브, JSON 목록 및 SHA-256 파일은 동일한 버전 및 제출물에 속해야 합니다.

1. 웹사이트 리소스, Constitution Worker, `_routes.json` 및 릴리스 버전 태그가 공식 배송에 포함되어 있는지 확인하세요.
2. [`scripts/config.mjs`](../../../../scripts/config.mjs)를 눌러 `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` 및 `COLDSIGN_PUBLICKEY`에 해당하는 실제 구성 및 인증을 준비합니다.
3. [`scripts/publish.mjs`](../../../../scripts/publish.mjs) 및 기존 콘솔 프로세스를 통해 정확한 릴리스 후보, 콜드 사인 인증, 업로드 및 다시 읽기 배포를 준비합니다. 문서나 소스 코드에 토큰을 저장하지 마세요.
4. 커스텀 도메인명, HTTPS, 페이지 라우팅, 본문, 이미지, 구성 데이터, 공개 버전 표시, 실제 다운로드 링크를 확인하세요.

전체 소스 코드 재구성은 현재 위에서 언급한 누락된 스크립트로 인해 제한됩니다. 릴리스 패키지의 배포 가능성은 실제 자산을 기반으로 릴리스 포털을 통해 확인됩니다.

macOS의 현재 노드 다운로드 선택기는 여전히 `.dmg`와 일치하는 반면, CitizenChain에 대한 기존 공식 첨부 파일은 `.zip`를 사용합니다. 공식 웹사이트와 일치하지 않는 다운로드 항목이 있는 경우 [공식 발표CitizenChain](https://github.com/crcfrcn/citizenchain/releases)를 입력하여 플랫폼에 따라 실제 첨부 파일을 선택할 수 있습니다. 소스 코드 일치 규칙은 후속 기능을 통해 복구되고 동기화되어야 합니다.

## 소스 코드 탐색

| 경로 | 책임 |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | 페이지 라우팅 및 공유 구조 |
| [`frontend/pages/`](../../../../frontend/pages/) | 프로젝트 소개, 생태, 백서, 헌법 및 공개 페이지 |
| [`frontend/components/`](../../../../frontend/components/) | 머리글, 바닥글, 다운로드 및 공유 표시 구성 요소 |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | 소스 코드 별칭, 캐시 및 정적 빌드 디렉터리 |
| [`constitution/`](../../../../constitution/) | Rust/WASM 헌법 데이터 작업자 |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | 구성 요구 사항 및 배송 항목 설명 |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | 공식 패키지 검증, 릴리스 승인 및 페이지 배포 |
| [`.github/workflows/`](../../../../.github/workflows/) | 공식적인 구축 및 전달 프로세스 설명 |

## 문서 및 라이센스

[공식 웹사이트 기능 설명](../../../../CitizenWeb.md) · [CitizenChain 및 백서](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

독립적인 자체 코드는 [MIT](../../../../LICENSE)를 채택하고 타사 종속성은 해당 라이센스를 유지합니다.

---

이 번역은 기계 번역입니다. 명령, 경로 및 인터페이스 이름은 동일하게 유지되며 기술적 의미는 원래 중국어 간체 텍스트에 따릅니다. [简体中文](../../../../README.md)
