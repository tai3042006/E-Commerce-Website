<a id="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/tai3042006/E-Commerce-Website">
    <img src="Website/Main.jpg" alt="CloFit" width="600">
  </a>

  <h3 align="center">CloFit</h3>

  <p align="center">
    Website thương mại điện tử thời trang với React, Spring Boot, MySQL và thanh toán VietQR qua payOS.
    <br />
    <a href="https://github.com/tai3042006/E-Commerce-Website"><strong>Xem tài liệu »</strong></a>
    <br />
    <br />
    <a href="https://github.com/tai3042006/E-Commerce-Website">Xem Demo</a>
    &middot;
    <a href="https://github.com/tai3042006/E-Commerce-Website/issues/new?labels=bug">Báo lỗi</a>
    &middot;
    <a href="https://github.com/tai3042006/E-Commerce-Website/issues/new?labels=enhancement">Đề xuất tính năng</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Mục lục</summary>
  <ol>
    <li>
      <a href="#about-the-project">Giới thiệu dự án</a>
      <ul>
        <li><a href="#built-with">Công nghệ sử dụng</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Bắt đầu</a>
      <ul>
        <li><a href="#prerequisites">Yêu cầu</a></li>
        <li><a href="#installation">Cài đặt</a></li>
      </ul>
    </li>
    <li><a href="#usage">Sử dụng</a></li>
    <li><a href="#roadmap">Lộ trình</a></li>
    <li><a href="#contributing">Đóng góp</a></li>
    <li><a href="#license">Giấy phép</a></li>
    <li><a href="#contact">Liên hệ</a></li>
    <li><a href="#acknowledgments">Ghi nhận</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
<h2 id="about-the-project">Giới thiệu dự án</h2>

CloFit là website bán quần áo trực tuyến, gồm:

* Giao diện khách hàng: xem danh mục, lọc sản phẩm theo danh mục / giá, giỏ hàng, wishlist, đặt hàng, quản lý tài khoản.
* Trang quản trị: quản lý sản phẩm và đơn hàng.
* Thanh toán VietQR qua payOS, có xác thực webhook phía backend.
* Đăng ký / đăng nhập, quên mật khẩu qua email (SMTP).

Backend Java nằm trong `Website/src/main/java/com/clofit/backend` (gồm `api`, `model`, `factory`, `MVC`). Thư mục `Website/server` giữ backend Express cũ để tham khảo.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<h3 id="built-with">Công nghệ sử dụng</h3>

* [![React][React.js]][React-url]
* [![TypeScript][TypeScript]][TypeScript-url]
* [![Vite][Vite]][Vite-url]
* [![TailwindCSS][Tailwind]][Tailwind-url]
* [![Spring Boot][Spring]][Spring-url]
* [![Java][Java]][Java-url]
* [![MySQL][MySQL]][MySQL-url]
* [![Docker][Docker]][Docker-url]

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- GETTING STARTED -->
<h2 id="getting-started">Bắt đầu</h2>

Làm theo các bước dưới đây để chạy dự án trên máy.

<h3 id="prerequisites">Yêu cầu</h3>

* Java 21 và Maven
* Node.js 22.12 trở lên
* MySQL hoặc MariaDB (hoặc Docker)

<h3 id="installation">Cài đặt</h3>

1. Clone repo
   ```sh
   git clone https://github.com/tai3042006/E-Commerce-Website.git
   cd E-Commerce-Website/Website
   ```
2. Đặt biến môi trường cho backend (danh sách đầy đủ trong `.env.example`). Mặc định backend kết nối `127.0.0.1:3306`, database `clofit`, user `root`, mật khẩu rỗng.
   ```powershell
   $env:DB_USER="root"
   $env:DB_PASSWORD=""
   $env:ADMIN_EMAIL="<email-admin>"
   $env:ADMIN_PASSWORD="<mat-khau-admin>"
   ```
   > Mã nguồn **không có tài khoản admin mặc định**. Khi khởi động, `AuthApi.createAdmin` tạo user `Site Admin` (role `admin`) từ `ADMIN_EMAIL` / `ADMIN_PASSWORD`. Để trống cả hai thì không tạo admin. Mật khẩu tối thiểu 6 ký tự.
3. Build và chạy backend
   ```sh
   mvn package
   java -jar target/clofit-api-1.0.0.jar
   ```
   Kiểm tra: `http://localhost:4000/health`
4. Cài và chạy frontend (terminal khác)
   ```sh
   npm ci
   npm run dev
   ```
   Mở `http://localhost:8080`. Có thể chạy cả hai bằng `npm run dev:all`.
5. (Tuỳ chọn) Chạy toàn bộ bằng Docker — MySQL mở ở cổng `3307`
   ```sh
   docker compose up --build
   ```

#### Biến môi trường

| Biến | Mô tả |
|---|---|
| `JAVA_API_URL` | (Vercel) Origin HTTPS của backend Java, không thêm `/api` |
| `JDBC_DATABASE_URL`, `DB_USER`, `DB_PASSWORD` | Kết nối MySQL |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Tài khoản quản trị tạo lúc khởi động |
| `SEED_CATALOG` | `true` để nạp sản phẩm mẫu (mặc định), `false` để tự nhập |
| `STORE_URL` | Origin HTTPS của cửa hàng |
| `USD_VND_RATE` | Tỷ giá VND / 1 USD (giá lưu bằng USD, VietQR nhận VND) |
| `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY` | Thông tin kênh payOS |
| `MAIL_FROM`, `SPRING_MAIL_*` | SMTP cho chức năng quên mật khẩu |

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- USAGE -->
<h2 id="usage">Sử dụng</h2>

* **Khách hàng:** đăng ký tại `/signup`, duyệt sản phẩm, thêm vào giỏ, thanh toán tại `/checkout`, xem đơn tại `/account`.
* **Quản trị:** đăng nhập bằng tài khoản tạo từ `ADMIN_EMAIL` / `ADMIN_PASSWORD` để quản lý sản phẩm và đơn hàng.

#### Triển khai

1. **Backend:** deploy `Website/Dockerfile` lên dịch vụ chạy container Java, cấu hình `JDBC_DATABASE_URL`, `DB_USER`, `DB_PASSWORD` (và TLS nếu cần). Kiểm tra `/health` qua HTTPS.
2. **Frontend (Vercel):** Root Directory = `Website`, Framework Preset = Vite, đặt `JAVA_API_URL`. `vercel.ts` chuyển tiếp `/api/*` và `/health` tới Java; các route React mở trực tiếp được nhờ cấu hình SPA.

#### Thanh toán VietQR qua payOS

Đăng ký webhook trong dashboard payOS:
```
https://<java-domain>/api/payments/payos/webhook
```
API tính tổng đơn từ MySQL, lưu số tiền VND cố định và tạo QR. Đơn chỉ được xác nhận khi backend đối chiếu số tiền, mã đơn, mã thanh toán và trạng thái với payOS; webhook gửi lại chỉ ghi nhận một giao dịch. Mã tích hợp nằm ở `PayOsClient.java` và `PaymentApi.java`.

#### Kiểm thử

* Frontend: `npm run build`, `npm run lint`, `npm test`
* Backend: `mvn package` và `GET /health`

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- ROADMAP -->
<h2 id="roadmap">Lộ trình</h2>

- [x] Danh mục sản phẩm, giỏ hàng, wishlist
- [x] Đăng ký / đăng nhập, quên mật khẩu
- [x] Trang quản trị
- [x] Thanh toán VietQR qua payOS
- [x] Docker & triển khai Vercel
- [ ] Đa ngôn ngữ
- [ ] Giá sản phẩm bằng VND

Xem [open issues](https://github.com/tai3042006/E-Commerce-Website/issues) để biết danh sách đầy đủ.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- CONTRIBUTING -->
<h2 id="contributing">Đóng góp</h2>

Mọi đóng góp đều được hoan nghênh.

1. Fork dự án
2. Tạo nhánh tính năng (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên nhánh (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- LICENSE -->
<h2 id="license">Giấy phép</h2>

Chưa có giấy phép. Thêm file `LICENSE` nếu muốn phân phối dự án.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- CONTACT -->
<h2 id="contact">Liên hệ</h2>

Link dự án: [https://github.com/tai3042006/E-Commerce-Website](https://github.com/tai3042006/E-Commerce-Website)

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- ACKNOWLEDGMENTS -->
<h2 id="acknowledgments">Ghi nhận</h2>

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* [shadcn/ui](https://ui.shadcn.com/)
* [payOS](https://payos.vn/)
* [Img Shields](https://shields.io/)

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://react.dev/
[TypeScript]: https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org/
[Vite]: https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white
[Vite-url]: https://vitejs.dev/
[Tailwind]: https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white
[Tailwind-url]: https://tailwindcss.com/
[Spring]: https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white
[Spring-url]: https://spring.io/projects/spring-boot
[Java]: https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white
[Java-url]: https://openjdk.org/
[MySQL]: https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white
[MySQL-url]: https://www.mysql.com/
[Docker]: https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://www.docker.com/