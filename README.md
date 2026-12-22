# Thuê Xe Máy An Nga Đà Nẵng — Landing Page (HTML5 & CSS3 Thuần)

Dự án Landing Page thương mại hoàn chỉnh cho thương hiệu **AN NGA — Dịch vụ cho thuê xe máy Đà Nẵng** (`AN NGA MOTORBIKE RENTAL`), được xây dựng **100% bằng HTML5 và CSS3 thuần** (không JavaScript thực thi, không framework, không thư viện CSS ngoài, tự host font WOFF2).

> Ghi chú minh bạch: Mã nguồn chỉ sử dụng `<script type="application/ld+json">` phục vụ dữ liệu có cấu trúc Schema.org theo đúng yêu cầu kỹ thuật.

---

## 1. Cấu trúc thư mục

```text
an-nga-motorbike-rental/
├── index.html                          # Bản tiếng Việt mặc định (lang="vi", hreflang)
├── en/
│   └── index.html                      # Bản tiếng Anh (lang="en", hreflang)
├── ko/
│   └── index.html                      # Bản tiếng Hàn (lang="ko", hreflang)
├── assets/
│   ├── css/
│   │   └── style.css                   # Design System (CSS Variables) + Mobile-first Responsive
│   ├── fonts/
│   │   ├── lato-regular.woff2          # Lato 400 (subset Latin + tiếng Việt đầy đủ)
│   │   ├── lato-medium.woff2           # Lato 500
│   │   ├── lato-bold.woff2             # Lato 700
│   │   └── lato-black.woff2            # Lato 900
│   ├── icons/
│   │   ├── logo-on-dark.svg            # Logo chính thức tối ưu viewBox (nền tối)
│   │   └── logo-on-light.svg           # Logo chính thức tối ưu viewBox (nền sáng)
│   └── images/
│       ├── hero-danang-coast.webp      # Ảnh Hero 1344x756 (+ -1200, -768 responsive)
│       ├── og-an-nga-danang.jpg        # Ảnh Open Graph 1200x630
│       ├── fleet-new-gen-scooters.webp # Ảnh thực tế cửa hàng (IMG_5999)
│       ├── fleet-automatic-showroom.webp # Ảnh thực tế cửa hàng (IMG_5939)
│       ├── fleet-semi-manual-row.webp  # Ảnh thực tế cửa hàng (IMG_6007)
│       ├── fleet-electric-vespa-lineup.webp # Ảnh thực tế cửa hàng (IMG_6012)
│       ├── fleet-daily-commuters.webp  # Ảnh thực tế cửa hàng (IMG_5942)
│       ├── fleet-inside-collection.webp # Ảnh thực tế cửa hàng (IMG_5946)
│       ├── storefront-an-nga-le-quang-dao.webp # Mặt tiền 08 Lê Quang Đạo (IMG_5961)
│       └── storefront-street-view.webp # Góc nhìn đường phố (IMG_6006)
├── favicon.svg                         # Biểu tượng thương hiệu SVG từ logo gốc
├── robots.txt                          # Cấu hình thu thập dữ liệu (chưa bật sitemap domain thật)
├── sitemap.xml                         # Sitemap mẫu đa ngôn ngữ VI / EN / KO (xhtml:link hreflang)
├── README.md                           # Tài liệu triển khai & bàn giao
└── SEO-REPORT.md                       # Báo cáo nghiên cứu, SEO, IA, Design System & QA
```

---

## 2. Nguồn dữ liệu thương hiệu đã xác thực

Toàn bộ dữ liệu trên Landing Page được trích xuất trực tiếp từ hai nguồn chính thức do chủ dự án cung cấp:

- **Google Drive `BRAND_KIT`**: `Overview.png`, bộ `Logo/` (`LOGO_1.svg`, `LOGO_2.svg`), bộ font `Fonts/` (Lato), và 8 ảnh chụp thực tế `Ảnh mẫu/`.
- **Canva `bảng giá - Business Card`**: danh thiếp 2 mặt / bảng giá ngắn hạn & dài hạn, địa chỉ hai cơ sở, số hotline và chính sách giao xe miễn phí bán kính 2km.

| Hạng mục | Dữ liệu xác thực |
|---|---|
| Tên thương hiệu | **AN NGA** — Dịch vụ cho thuê xe máy Đà Nẵng (`AN NGA MOTORBIKE RENTAL`) |
| Bảng màu gốc (`Overview.png`) | `#0F7005` (Deep Forest Green), `#D5BD9B` (Warm Sand), `#FFFFFF` (White) |
| Font thương hiệu | **Lato** (Primary — tự host `.woff2`, đủ dấu tiếng Việt) |
| Cơ sở 1 | `08 Lê Quang Đạo, Ngũ Hành Sơn, Đà Nẵng` |
| Cơ sở 2 | `K65/99 - 101 Tô Hiến Thành, Đà Nẵng` |
| Hotline chính | `0905 585 575` (xuất hiện trên Overview.png, Canva và biển hiệu cửa hàng) |
| Hotline phụ | `0962 585 575` (xuất hiện trên danh thiếp Canva) |
| Chính sách giao xe | Giao xe tận nơi (`Door-to-door delivery`), **miễn phí trong bán kính 2km** |
| Giá thuê ngắn hạn (ngày) | Xe số: `100.000đ` · Xe tay ga: `120.000đ` · Xe ga đời mới: `150.000đ` |
| Giá thuê dài hạn (tháng) | Xe số: `1.300.000đ` · Xe tay ga: `1.300.000 – 1.600.000đ` · Xe ga đời mới: `1.700.000 – 2.500.000đ` |

---

## 3. Tính năng tương tác bằng HTML & CSS thuần (0% JS)

1. **Menu điều hướng Mobile Drawer**: Dùng `<input type="checkbox">` + `<label>` và CSS selector.
2. **Chuyển đổi bảng giá Ngắn hạn / Dài hạn**: Dùng Pure CSS Radio Tabs (`<input type="radio" name="rental-plan">`). Cả hai bảng giá luôn tồn tại trong mã HTML để đảm bảo công cụ tìm kiếm thu thập đầy đủ nội dung.
3. **Accordion Hỏi đáp (FAQ)**: Dùng thẻ nguyên bản `<details>` và `<summary>` hỗ trợ bàn phím và screen reader.
4. **Thanh CTA cố định trên di động (`< 768px`)**: Nút gọi trực tiếp `tel:+84905585575` và nút cuộn nhanh tới bảng giá.
5. **Biểu mẫu yêu cầu giữ xe**: HTML5 validation nguyên bản (`required`, `type="tel"`, `type="date"`, `label` rõ ràng). **Chưa kết nối máy chủ gửi dữ liệu** (không giả lập gửi thành công).
6. **Chuyển đổi đa ngôn ngữ tĩnh chuẩn SEO (`VI | EN | KO`)**: Dùng liên kết `<a hreflang="...">` giữa 3 trang `index.html`, `en/index.html`, `ko/index.html`, không dùng JavaScript chuyển ngữ để công cụ tìm kiếm thu thập đầy đủ cả 3 phiên bản; tiếng Hàn dùng `word-break: keep-all` và hệ font sans-serif gốc hệ điều hành để tránh tải file font nặng.

---

## 4. Hướng dẫn triển khai thực tế

1. Upload toàn bộ thư mục dự án lên dịch vụ hosting tĩnh (Cloudflare Pages, Netlify, Vercel, GitHub Pages hoặc Nginx/Apache).
   - Repo này có workflow GitHub Pages tại `.github/workflows/deploy-pages.yml`. Cần bật một lần tại **Settings → Pages → Build and deployment → Source: GitHub Actions**; sau đó mỗi lần push lên `main` sẽ tự triển khai tại `https://duylamjunpio.github.io/An-Nga-Landing-Page/`.
2. Cấu hình chứng chỉ HTTPS và tên miền chính thức.
3. Cập nhật đường dẫn tuyệt đối theo tên miền thật tại:
   - Thẻ `<link rel="canonical" href="https://YOUR-DOMAIN.com/">` (thêm vào `<head>` của `index.html`).
   - Thẻ `og:url`, `og:image`, `twitter:image`.
   - File `robots.txt` (bỏ dấu `#` ở dòng `Sitemap:`).
   - File `sitemap.xml` (thay `https://YOUR-DOMAIN.com/`).
4. Kết nối thuộc tính `action` của `<form class="booking-form">` tới backend, Formspree, Google Apps Script webhook hoặc Zalo OA API trước khi chạy quảng cáo.
5. Bật nén Brotli/Gzip và thiết lập `Cache-Control: public, max-age=31536000, immutable` cho các thư mục `assets/fonts/`, `assets/images/`, `assets/icons/`.

---

## 5. Danh sách thông tin cần chủ cửa hàng xác nhận trước khi xuất bản

Các mục dưới đây **chưa được cung cấp** trong Brand Kit / Canva và **không được tự tạo** trên website:

- [ ] **Số điện thoại trên biển hiệu cũ**: Ảnh chụp mặt tiền `IMG_5961` / `IMG_6012` có in `0905 242 965` (khác `0962 585 575` trên Canva). Xác nhận số nào còn hoạt động.
- [ ] **Tên miền chính thức** để bật Canonical URL, `robots.txt`, `sitemap.xml` và URL tuyệt đối cho Open Graph/Schema.
- [ ] **Giờ mở cửa** của hai cơ sở để bổ sung `openingHoursSpecification` vào Schema `AutoRental`.
- [ ] **Đường dẫn Zalo OA / WhatsApp / KakaoTalk / Fanpage Facebook / Google Business Profile** (phục vụ khách Việt, Hàn, Trung, quốc tế như biển hiệu cửa hàng thể hiện).
- [ ] **Bảng giá chính thức cho xe máy điện và dòng xe 150cc+** (xuất hiện trên `Overview.png` nhưng chưa có giá trên danh thiếp Canva).
- [ ] **Quy định cụ thể**: đặt cọc (giữ giấy tờ hay cọc tiền), phụ kiện đi kèm (số mũ bảo hiểm, áo mưa, giá đỡ điện thoại, xăng ban đầu), cách tính 1 ngày thuê (24 giờ hay theo lịch), chính sách đổi xe/cứu hộ và phụ phí giao xe ngoài 2km (sân bay, ga tàu, Hội An).
- [ ] **Chính sách bảo mật / Điều khoản thuê xe** nếu kết nối biểu mẫu thu thập dữ liệu khách hàng trực tuyến.
- [ ] **Tọa độ Google Maps chính xác (`geo` lat/lng)** và link chỉ đường rút gọn của hai cơ sở.
- [ ] **Thông tin pháp lý / MST hộ kinh doanh** (nếu cần hiển thị ở footer).
- [ ] **Đánh giá khách hàng xác thực** (trích dẫn từ Google Maps thực tế khi có quyền sử dụng).
