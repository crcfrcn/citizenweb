<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Ngôn ngữ"> <strong>Tiếng Việt</strong></summary>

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
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt ✓</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="Logo CitizenWeb"></p>

# CitizenWeb

**Tìm hiểu về CitizenChain, đọc các quy tắc chung và tìm lối vào sản phẩm phù hợp với bạn.**

CitizenWeb là phần giới thiệu công khai, sách trắng và đọc hiến pháp công dân cũng như cổng tải xuống phần mềm dành cho loạt bài công dân. Nó giúp khách truy cập hiểu được tầm nhìn của dự án về danh tính, tài sản và quản trị, đồng thời tìm các nút, CitizenApp, ví ngoại tuyến và các sản phẩm hỗ trợ khác.

[Truy cập và sử dụng](#start) · [Điều hướng trang](#pages) · [Nguồn nội dung](#content) · [Phát triển bản địa](#development) · [Triển khai và bàn giao](#deploy)

![CitizenChain cung cấp nguồn văn bản chính, trang web chính thức tổ chức các điểm đọc công khai và điểm truy cập sản phẩm, cho phép khách truy cập tiếp tục làm việc trên sản phẩm tương ứng](overview.svg)

<a id="start"></a>

## Cách sử dụng trang web chính thức

Lối vào công cộng là [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Tìm hiểu về vị trí của CitizenChain trên trang chủ và tham gia phần giới thiệu về hệ thống công nghệ, quản trị và tiền tệ.
2. Đọc Sách Trắng hoặc Hiến pháp Công dân và sử dụng mục lục chương để xác định nội dung.
3. Chọn sản phẩm và nền tảng hỗ trợ trên trang sinh thái và nhập lối vào cửa hàng hoặc tải xuống hiện đang mở.
4. Sau khi cài đặt, tạo tài khoản trên sản phẩm tương ứng, kết nối mạng hoặc xử lý công việc; việc đọc công khai không yêu cầu nộp khóa riêng và cụm từ ghi nhớ.

![Hiểu rõ dự án, đọc các quy tắc, chọn sản phẩm, lấy phần mềm và bắt đầu quy trình sản xuất các sản phẩm tương ứng](workflow.svg)

<a id="pages"></a>

## Điều hướng trang

| con đường | Đọc nội dung |
|---|---|
| `/` | Trang chủ dự án và lối vào chính |
| `/about` | Nền dự án |
| `/technology` | Giới thiệu kiến trúc kỹ thuật |
| `/governance` | thiết kế quản trị công |
| `/tokenomics` | Giới thiệu về tiền tệ và hệ thống phát hành |
| `/whitepaper` | Máy đọc sách trắng có mục lục và hình minh họa |
| `/constitution` | Người đọc Hiến pháp công dân |
| `/ecosystem` | Dòng sản phẩm và lối vào phần mềm |
| `/privacy`、`/terms`、`/support` | Quyền riêng tư, Điều khoản & Hỗ trợ |

Kênh cửa hàng mở trong trang sử dụng sản phẩm di động; nút CitizenChain nhận được tệp đính kèm nền tảng tương ứng từ bản phát hành chính thức của GitHub. Khi không có lối vào sẵn có, hồ sơ phát hành sản phẩm và thông báo chính thức sẽ được ưu tiên áp dụng.

<a id="content"></a>

## Nội dung đến từ đâu?

- Giấy trắng **:**. Văn bản duy nhất là `CitizenChainWhitepaper.md` trong thư mục gốc của kho CitizenChain và các hình ảnh nằm trong kho `assets/icons/`. Vite được đóng gói dưới bí danh `@citizenchain` và không duy trì một bản sao riêng của văn bản trang web chính thức.
- **Hiến pháp dân sự:** Trang đọc dữ liệu của Người lao động hỗ trợ thông qua `/constitution/data`. Worker chịu trách nhiệm về quy trình đọc và lưu vào bộ nhớ đệm của chuỗi riêng của mình và giao diện người dùng sẽ hiển thị kết quả; phần giới thiệu tĩnh và văn bản thực tế trên chuỗi được xử lý riêng biệt.
- Tải xuống sản phẩm **:** cung cấp các liên kết cửa hàng theo cấu hình trang hoặc tệp đính kèm nền tảng truy vấn từ bản phát hành chính thức của CitizenChain.

Trang web chính thức có trách nhiệm giải thích và đọc. Kết quả hiệu quả thực tế của danh tính, tài sản và quản trị trên chuỗi được xác định bởi CitizenChain, đồng thời các hoạt động quỹ và chữ ký được hoàn thành trong sản phẩm tương ứng.

<a id="development"></a>

## Phát triển bản địa và xây dựng front-end

Sử dụng Node.js `25.2.1`, nhấn `package-lock.json` để cài đặt các phần phụ thuộc. Giao diện người dùng là React, TypeScript, Vite và Tailwind; Công nhân Hiến pháp được đặt tại `constitution/`.

Trước tiên, hãy chuẩn bị thanh toán `citizenchain/` liền kề hoặc đặt `CITIZENCHAIN_WHITEPAPER_ROOT` thành đường dẫn tuyệt đối của CitizenChain chứa giấy trắng và hình ảnh gốc.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite xuất ra địa chỉ truy cập cục bộ thực tế. Chỉ riêng việc phát triển giao diện người dùng sẽ không tự động lắp ráp `/constitution/data` Worker và các giao diện có liên quan yêu cầu môi trường dịch vụ cục bộ tương ứng.

Xây dựng tài nguyên tĩnh phía trước:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

Danh mục sản phẩm là `target/build/dist/`. Đây chỉ là một bản dựng tĩnh ở mặt trước, việc phân phối chính thức đầy đủ cũng bao gồm các nhân viên lập hiến, định tuyến và xuất bản các bảng kê khai.

Giới hạn mục nhập bản dựng cho quá trình thanh toán hiện tại của **:** `package.json`, các khai báo sản phẩm và quy trình làm việc vẫn tham chiếu `scripts/build.mjs`, nhưng tệp này bị thiếu trong kho hiện tại, vì vậy `npm run dev`, `npm test` và quá trình lắp ráp tự động hoàn chỉnh không thể được thực thi trực tiếp theo yêu cầu của họ các tuyên bố. Danh sách trên là các mục Vite thực tế; tập lệnh xây dựng hoàn chỉnh cần được hoàn thành trong các nhiệm vụ triển khai tiếp theo. Tài liệu này đã hoàn tất và việc thực hiện nó sẽ không được sửa đổi.

<a id="deploy"></a>

## Giao hàng và triển khai chính thức

Việc triển khai chính thức nhắm vào các Trang Cloudflare và bao gồm Công nhân Hiến pháp được sản phẩm này duy trì. Bạn có thể lấy gói phát hành hiện có từ trang phát hành chính thức [Trang phát hành chính thức](https://github.com/crcfrcn/citizenweb/releases). Kho lưu trữ hỗ trợ, danh sách JSON và tệp SHA-256 phải thuộc cùng một phiên bản và cùng một bản gửi.

1. Kiểm tra xem tài nguyên trang web, Hiến pháp Worker, `_routes.json` và thẻ phiên bản phát hành có được bao gồm trong bản phân phối chính thức hay không.
2. Nhấn [`scripts/config.mjs`](../../../../scripts/config.mjs) để chuẩn bị cấu hình thực tế và ủy quyền tương ứng với `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` và `COLDSIGN_PUBLICKEY`.
3. Chuẩn bị các ứng cử viên phát hành chính xác, ủy quyền dấu hiệu lạnh, triển khai tải lên và đọc lại thông qua [`scripts/publish.mjs`](../../../../scripts/publish.mjs) và các quy trình bảng điều khiển hiện có; không lưu mã thông báo trong tài liệu hoặc mã nguồn.
4. Kiểm tra tên miền tùy chỉnh, HTTPS, định tuyến trang, nội dung, hình ảnh, dữ liệu cấu thành, nhãn phiên bản công khai và liên kết tải xuống thực tế.

Việc xây dựng lại mã nguồn hoàn chỉnh hiện vẫn còn bị hạn chế bởi các tập lệnh bị thiếu nêu trên; khả năng triển khai của gói phát hành sẽ được cổng phát hành xác minh dựa trên tài sản thực.

Bộ chọn tải xuống nút hiện tại cho macOS vẫn khớp với `.dmg`, trong khi tệp đính kèm chính thức hiện có cho CitizenChain sử dụng `.zip`. Nếu bạn gặp một mục tải xuống mà trang web chính thức không thể khớp, bạn có thể nhập [CitizenChain phát hành chính thức](https://github.com/crcfrcn/citizenchain/releases) để chọn tệp đính kèm thực theo nền tảng; các quy tắc so khớp mã nguồn phải được sửa chữa và đồng bộ bằng các chức năng tiếp theo.

## Điều hướng mã nguồn

| con đường | Trách nhiệm |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Định tuyến trang và cấu trúc chia sẻ |
| [`frontend/pages/`](../../../../frontend/pages/) | Giới thiệu dự án, sinh thái, sách trắng, hiến pháp và trang công khai |
| [`frontend/components/`](../../../../frontend/components/) | Các thành phần hiển thị đầu trang, chân trang, tải xuống và chia sẻ |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Bí danh mã nguồn, bộ đệm và thư mục xây dựng tĩnh |
| [`constitution/`](../../../../constitution/) | Nhân viên dữ liệu hiến pháp Rust/WASM |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Yêu cầu cấu hình và báo cáo nhập giao hàng |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Xác minh gói chính thức, ủy quyền phát hành và triển khai Trang |
| [`.github/workflows/`](../../../../.github/workflows/) | Tuyên bố chính thức về quy trình xây dựng và phân phối |

## Tài liệu và giấy phép

Mô tả chức năng trang web chính thức của [Mô tả tính năng trên trang web chính thức](../../../../CitizenWeb.md) · [Các tài liệu CitizenChain và báo cáo chuyên sâu](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

Mã riêng độc lập áp dụng [MIT](../../../../LICENSE) và các phần phụ thuộc của bên thứ ba giữ lại giấy phép tương ứng của họ.

---

Bản dịch này là bản dịch máy; các lệnh, đường dẫn và tên giao diện vẫn giữ nguyên và ý nghĩa kỹ thuật tuân theo văn bản gốc tiếng Trung giản thể. [简体中文](../../../../README.md)
