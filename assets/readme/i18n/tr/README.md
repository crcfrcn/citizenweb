<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Dil"> <strong>Türkçe</strong></summary>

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
<a href="../ko/README.md" lang="ko" hreflang="ko">한국어</a><br>
<a href="../id/README.md" lang="id" hreflang="id">Bahasa Indonesia</a><br>
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe ✓</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="CitizenWeb işareti"></p>

# VatandaşWeb · CitizenWeb

**CitizenChain hakkında bilgi edinin, genel kuralları okuyun ve size uygun ürün girişini bulun.**

CitizenWeb, Citizen Serisi, beyaz kitaplar ve vatandaş anayasası okumaları ile yazılım indirme portalına halka açık bir giriştir. Ziyaretçilerin kimlik, varlıklar ve yönetişim için proje vizyonunu anlamalarına ve düğümler, CitizenApp, çevrimdışı cüzdanlar ve diğer destekleyici ürünleri bulmalarına yardımcı olur.

[Erişim ve kullanım](#start) · [Sayfa navigasyonu](#pages) · [İçerik kaynağı](#content) · [Yerli gelişim](#development) · [Dağıtım ve teslimat](#deploy)

![CitizenChain ana metin kaynağını sağlarken, resmi web sitesi halka açık okuma ve ürün giriş noktaları düzenleyerek ziyaretçilerin ilgili ürün üzerinde çalışmaya devam etmesini sağlar](overview.svg) ürünü üzerinde çalışmaya devam eder

<a id="start"></a>

## Resmi web sitesi nasıl kullanılır

Halka açık giriş noktası [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Ana sayfada CitizenChain konumlandırma hakkında bilgi edinin ve teknoloji, yönetişim ve finansal sistemlere giriş bölümüne girin.
2. Beyaz kitabı veya belediye anayasasını okuyun ve içeriği bulmak için bölüm rehberini kullanın.
3. Ekosistem sayfasında, şu anda açık olan indirme veya mağaza portalına erişmek için ürün ve destek platformunu seçin.
4. Kurulumdan sonra hesap oluşturun, ağa bağlanın veya ilgili üründe işleri yürütün; Halka açık okuma, özel anahtarların veya mnemonik ifadelerin sunulmasını gerektirmez.

![Projeyi anlayın, kuralları okuyun, ürünü seçin, yazılımı edinin ve ilgili ürünlerin sürecine girin](workflow.svg)

<a id="pages"></a>

## Sayfa navigasyonu

| Yol | İçeriği okuyun |
|---|---|
| `/` | Proje ana sayfası ve ana giriş |
| `/about` | Proje Arka Planı |
| `/technology` | Teknik mimariye giriş |
| `/governance` | Kamu yönetimi tasarımı |
| `/tokenomics` | Para ve ihraç sistemine giriş |
| `/whitepaper` | İçindekiler tablosu ve görsellerle beyaz kağıt okuyucu |
| `/constitution` | Vatandaş Anayasası Okuyucu |
| `/ecosystem` | Seri ürünleri ve yazılım girişi |
| `/privacy`、`/terms`、`/support` | Gizlilik, Şartlar ve Destek |

Mobil ürün kullanım sayfaları mağaza kanallarını açsın; CitizenChain düğüm, resmi GitHub sürümünden ilgili platform eklerini alır. Mevcut bir başvuru sağlanmazsa, ürün sürüm kaydı ve resmi duyuru geçerli olacaktır.

<a id="content"></a>

## İçerik nereden geliyor?

- **teknik inceleme:**. CitizenChain deposunun kök dizinindeki tek metin `CitizenChainWhitepaper.md`'dir ve resimler `assets/icons/` deposunda bulunur. Vite, `@citizenchain` takma adı altında paketlenmiştir ve resmi web sitesi metninin ayrı bir kopyasını bulundurmaz.
- **Sivil Anayasa:** Sayfa, destekleyen İşçinin verilerini `/constitution/data` aracılığıyla okur. Çalışan kendi zincir okuma ve önbelleğe alma sürecinden sorumludur ve ön uç sonuçları görüntüler; statik giriş ve zincirdeki asıl metin ayrı ayrı işlenir.
- **ürün indirme:**, sayfa yapılandırmasına göre mağaza bağlantıları veya CitizenChain resmi sürümündeki sorgu platformu eklerini sağlar.

Açıklama ve okuma resmi web sitesi tarafından sağlanır. Zincir üzerindeki kimliğin, varlıkların ve yönetimin gerçek etkinliği CitizenChain tarafından belirlenirken, fonlar ve imza işlemleri ilgili ürün içinde tamamlanır.

<a id="development"></a>

## Yerel geliştirme ve ön uç inşaatı

Node.js `25.2.1` kullanın, bağımlılıkları yüklemek için `package-lock.json` tuşuna basın. Ön uç React, TypeScript, Vite ve Tailwind'dir; Anayasa İşçisi `constitution/` adresinde bulunmaktadır.

Önce bitişik `citizenchain/` ödeme için hazırlanın veya `CITIZENCHAIN_WHITEPAPER_ROOT` beyaz kağıt ve orijinal resmi içeren CitizenChain mutlak yol olarak ayarlayın.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite gerçek yerel erişim adresini verir. Ön uç geliştirme tek başına `/constitution/data` Worker'ı otomatik olarak birleştirmeyecektir ve ilgili arayüzler ilgili yerel hizmet ortamlarını gerektirir.

Ön yüz statik kaynakları oluşturun:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

Ürün kataloğu `target/build/dist/`'dir. Bu yalnızca ön uç statik bir yapıdır; tam resmi teslimat aynı zamanda anayasa çalışanlarını, yönlendirmeyi ve yayınlama manifestolarını da içerir.

**:** `package.json`'nin mevcut satın alma işlemine ilişkin yapı girişi sınırı, ürün bildirimleri ve iş akışları hala `scripts/build.mjs`'ye referans veriyor ancak bu dosya mevcut depoda eksik, bu nedenle `npm run dev`, `npm test` ve tam otomatik montaj, bunlara göre doğrudan yürütülemez. beyanlar. Yukarıda listelenenler gerçek Vite girişleridir; derleme komut dosyasının tamamının sonraki uygulama görevlerinde tamamlanması gerekir. Bu belge eksiksizdir ve uygulanmasında değişiklik yapılmayacaktır.

<a id="deploy"></a>

## Resmi teslimat ve dağıtım

Resmi dağıtım hedefi, bu ürün tarafından sürdürülen Constitution Worker'ı da içeren Cloudflare Pages'tir. Mevcut sürüm paketleri [Resmi yayın sayfası](https://github.com/crcfrcn/citizenweb/releases) eşlik eden arşiv, JSON listesi ve SHA-256 dosyaları aynı sürüm ve gönderimde olmalıdır.

1. Web sitesi kaynaklarını, anayasa çalışanı, `_routes.json` ve sürüm sürüm etiketlerini resmi teslimatta dahil ederek doğrulayın.
2. [`scripts/config.mjs`](../../../../scripts/config.mjs)'a göre `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` ve `COLDSIGN_PUBLICKEY` ile ilgili gerçek yapılandırmaları ve yetkilendirmeleri hazırlayın.
3. Doğru aday yayınlama, soğuk imzalama yetkilendirmesi, yükleme ve geri okuma dağıtımı için [`scripts/publish.mjs`](../../../../scripts/publish.mjs) ve mevcut konsol süreçleri üzerinden hazırlanın; Belgelerde veya kaynak kodda belirteçleri kaydetmeyin.
4. Özel alan adlarını, HTTPS'i, sayfa yönlendirmeni, gövde metnini, görselleri, anayasal verileri, genel sürüm etiketlerini ve gerçek indirme bağlantılarını doğrulayın.

Tam kaynak kod yeniden yapılandırması hâlâ bahsedilen eksik betiklerle sınırlıdır; Sürüm paketlerinin dağıtılabilirliği, sürüm portalı tarafından gerçek varlıklara karşı doğrulanır.

Mevcut düğüm indirme seçici hâlâ macOS `.dmg` ile eşleşirken, mevcut resmi eklerin CitizenChain `.zip` kullanıyor. Resmi web sitesinden eşleşemeyen indirmelerle karşılaşırsanız, resmi [CitizenChain resmi sürüm](https://github.com/crcfrcn/citizenchain/releases) dosyasına girip platforma göre gerçek eki seçebilirsiniz; Kaynak kodu eşleştirme kuralları, sonraki özellik düzeltmeleriyle senkronize edilmelidir.

## Kaynak kodu navigasyonu

| Yol | Sorumluluklar |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Sayfa yönlendirme ve paylaşılan yapı |
| [`frontend/pages/`](../../../../frontend/pages/) | Proje tanıtımı, ekoloji, beyaz kitap, anayasa ve halka açık sayfalar |
| [`frontend/components/`](../../../../frontend/components/) | Üstbilgi, altbilgi, indirmeler ve paylaşılan görüntü bileşenleri |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Kaynak kodu takma adları, önbellekler ve statik derleme dizinleri |
| [`constitution/`](../../../../constitution/) | Rust/WASM Anayasal Veri Çalışanı |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Gereksinimleri ve teslimat giriş ifadelerini yapılandırın |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Resmi paket doğrulaması, sürüm yetkilendirmesi ve Pages dağıtımı |
| [`.github/workflows/`](../../../../.github/workflows/) | Resmi derleme ve teslimat süreci bildirimi |

## Dokümantasyon ve lisanslar

[Resmi web sitesi özellik açıklaması](../../../../CitizenWeb.md) · [CitizenChain ve beyaz kitaplar](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

Bağımsız özel kod [MIT](../../../../LICENSE) kullanır ve üçüncü taraflar kendi lisanslarını korur.

---

Bu çeviri makine çevirisi; Komutlar, yollar ve arayüz adları değişmeden kalır ve teknik anlamları Çince Basitleştirilmiş orijinaline dayanır. [简体中文](../../../../README.md)
