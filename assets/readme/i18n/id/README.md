<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Bahasa"> <strong>Bahasa Indonesia</strong></summary>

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
<a href="../id/README.md" lang="id" hreflang="id">Bahasa Indonesia ✓</a><br>
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="Logo CitizenWeb"></p>

# CitizenWeb

**Pelajari tentang CitizenChain, baca peraturan umum, dan temukan pintu masuk produk yang cocok untuk Anda.**

CitizenWeb adalah pengenalan publik, buku putih dan pembacaan konstitusi warga negara, dan portal pengunduhan perangkat lunak untuk seri warga negara. Ini membantu pengunjung memahami visi proyek tentang identitas, aset, dan tata kelola, serta menemukan node, CitizenApp, dompet offline, dan produk pendukung lainnya.

[Akses dan penggunaan](#start) · [Navigasi halaman](#pages) · [Sumber konten](#content) · [Perkembangan Asli](#development) · [Penerapan dan pengiriman](#deploy)

![CitizenChain menyediakan sumber teks utama, situs resmi mengatur titik bacaan dan masuk produk untuk publik, memungkinkan pengunjung untuk terus mengerjakan produk terkait](overview.svg)

<a id="start"></a>

## Cara menggunakan situs resmi

Pintu masuk umum adalah [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Pelajari tentang posisi CitizenChain di beranda dan masukkan pengenalan teknologi, tata kelola, dan sistem mata uang.
2. Baca Buku Putih atau Konstitusi Warga Negara dan gunakan daftar isi bab untuk menemukan isinya.
3. Pilih produk dan platform dukungan di halaman ekologi dan masukkan unduhan yang sedang terbuka atau pintu masuk toko.
4. Setelah instalasi, buat akun di produk yang sesuai, sambungkan ke jaringan, atau tangani bisnis; pembacaan publik tidak memerlukan penyerahan kunci pribadi dan frasa mnemonik.

![Pahami proyek, baca aturan, pilih produk, dapatkan perangkat lunak, dan masukkan proses produk terkait](workflow.svg)

<a id="pages"></a>

## Navigasi halaman

| jalan | Baca konten |
|---|---|
| `/` | Beranda proyek dan pintu masuk utama |
| `/about` | Latar belakang proyek |
| `/technology` | Pengantar arsitektur teknis |
| `/governance` | desain tata kelola publik |
| `/tokenomics` | Pengantar Mata Uang dan Sistem Penerbitannya |
| `/whitepaper` | Pembaca kertas putih dengan daftar isi dan ilustrasi |
| `/constitution` | Pembaca Konstitusi Warga Negara |
| `/ecosystem` | Seri produk dan pintu masuk perangkat lunak |
| `/privacy`、`/terms`、`/support` | Privasi, Syarat & Dukungan |

Saluran toko terbuka di halaman penggunaan produk seluler; node CitizenChain memperoleh lampiran platform yang sesuai dari rilis resmi GitHub. Jika tidak tersedia pintu masuk, catatan pelepasan produk dan pengumuman resmi akan berlaku.

<a id="content"></a>

## Dari mana kontennya berasal?

- Kertas putih **:**. Satu-satunya teks adalah `CitizenChainWhitepaper.md` di direktori root gudang CitizenChain, dan gambarnya terletak di gudang `assets/icons/`. Vite dikemas dengan alias `@citizenchain` dan tidak menyimpan salinan terpisah dari teks situs web resmi.
- **Konstitusi Sipil:** Halaman tersebut membaca data Pekerja pendukung melalui `/constitution/data`. Pekerja bertanggung jawab atas proses pembacaan rantai dan cachingnya sendiri, dan front-end menampilkan hasilnya; pengenalan statis dan teks sebenarnya pada rantai diproses secara terpisah.
- Unduhan produk **:** menyediakan tautan toko sesuai dengan konfigurasi halaman, atau lampiran platform kueri dari rilis resmi CitizenChain.

Situs web resmi bertanggung jawab atas penjelasan dan pembacaan. Hasil efektif aktual dari identitas, aset, dan tata kelola pada rantai ditentukan oleh CitizenChain, dan operasi dana serta tanda tangan diselesaikan dalam produk terkait.

<a id="development"></a>

## Pengembangan asli dan pembangunan front-end

Gunakan Node.js `25.2.1`, tekan `package-lock.json` untuk menginstal dependensi. Front-endnya adalah React, TypeScript, Vite, dan Tailwind; Pekerja Konstitusi terletak di `constitution/`.

Pertama siapkan checkout `citizenchain/` yang berdekatan, atau atur `CITIZENCHAIN_WHITEPAPER_ROOT` ke jalur absolut CitizenChain yang berisi kertas putih dan gambar asli.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite menampilkan alamat akses lokal yang sebenarnya. Pengembangan front-end saja tidak akan secara otomatis merakit Pekerja `/constitution/data`, dan antarmuka yang relevan memerlukan lingkungan layanan lokal yang sesuai.

Bangun sumber daya statis front-end:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

Katalog produknya adalah `target/build/dist/`. Ini hanyalah build statis front-end, pengiriman resmi lengkap juga mencakup pekerja konstitusi, perutean, dan manifes penerbitan.

Batas entri build untuk checkout saat ini **:** `package.json`, deklarasi produk dan alur kerja masih merujuk `scripts/build.mjs`, tetapi file ini hilang di gudang saat ini, jadi `npm run dev`, `npm test` dan perakitan otomatis lengkap tidak dapat dijalankan secara langsung sesuai dengan mereka deklarasi. Tercantum di atas adalah entri Vite yang sebenarnya; skrip build yang lengkap perlu diselesaikan dalam tugas implementasi berikutnya. Dokumen ini sudah lengkap dan implementasinya tidak akan diubah.

<a id="deploy"></a>

## Pengiriman dan penyebaran formal

Penerapan resmi menargetkan Halaman Cloudflare dan berisi Pekerja Konstitusi yang dikelola oleh produk ini. Paket rilis yang ada dapat diperoleh dari halaman rilis resmi [Halaman rilis resmi](https://github.com/crcfrcn/citizenweb/releases). Arsip pendukung, daftar JSON, dan file SHA-256 harus memiliki versi dan pengiriman yang sama.

1. Periksa apakah sumber daya situs web, Pekerja konstitusi, `_routes.json`, dan tag versi rilis disertakan dalam pengiriman resmi.
2. Tekan [`scripts/config.mjs`](../../../../scripts/config.mjs) untuk menyiapkan konfigurasi dan otorisasi aktual yang terkait dengan `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY`, dan `COLDSIGN_PUBLICKEY`.
3. Mempersiapkan kandidat rilis yang akurat, otorisasi tanda dingin, pengunggahan dan pembacaan kembali penerapan melalui [`scripts/publish.mjs`](../../../../scripts/publish.mjs) dan proses konsol yang ada; jangan menyimpan token dalam dokumentasi atau kode sumber.
4. Periksa nama domain khusus, HTTPS, perutean halaman, teks isi, gambar, data konstitusional, tanda versi publik, dan tautan unduhan sebenarnya.

Rekonstruksi kode sumber secara lengkap saat ini masih dibatasi oleh hilangnya skrip yang disebutkan di atas; kemampuan penerapan paket rilis akan diverifikasi oleh portal rilis berdasarkan aset nyata.

Pemilih unduhan node saat ini untuk macOS masih cocok dengan `.dmg`, sedangkan lampiran resmi yang ada untuk CitizenChain menggunakan `.zip`. Jika Anda menemukan item unduhan yang tidak dapat ditandingi oleh situs resminya, Anda dapat memasukkan [CitizenChain rilis resmi](https://github.com/crcfrcn/citizenchain/releases) untuk memilih lampiran sebenarnya sesuai dengan platform; aturan pencocokan kode sumber harus diperbaiki dan disinkronkan dengan fungsi selanjutnya.

## Navigasi kode sumber

| jalan | Tanggung jawab |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Perutean halaman dan struktur bersama |
| [`frontend/pages/`](../../../../frontend/pages/) | Pengenalan proyek, ekologi, buku putih, konstitusi dan halaman publik |
| [`frontend/components/`](../../../../frontend/components/) | Komponen header, footer, download, dan tampilan bersama |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Alias ​​kode sumber, cache, dan direktori build statis |
| [`constitution/`](../../../../constitution/) | Pekerja Data Konstitusional Rust/WASM |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Persyaratan konfigurasi dan pernyataan entri pengiriman |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Verifikasi paket formal, otorisasi rilis, dan penerapan Halaman |
| [`.github/workflows/`](../../../../.github/workflows/) | Pernyataan proses pembuatan dan pengiriman formal |

## Dokumentasi dan Lisensi

Deskripsi fungsi situs web resmi [Deskripsi fitur situs resmi](../../../../CitizenWeb.md) · [CitizenChain dan makalah putih](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

Kode independen sendiri mengadopsi [MIT](../../../../LICENSE), dan dependensi pihak ketiga mempertahankan lisensinya masing-masing.

---

Terjemahan ini adalah terjemahan mesin; perintah, jalur, dan nama antarmuka tetap sama, dan arti teknisnya tunduk pada teks asli Mandarin Sederhana. [简体中文](../../../../README.md)
