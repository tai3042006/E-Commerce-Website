<a id="readme-top"></a>

<div align="center">
  <img src="Website/Main.jpg" alt="CloFit" width="600">
  <h3 align="center">CloFit</h3>
  <p align="center">Website bán quần áo trực tuyến</p>
</div>

## Mục lục

1. [Giới thiệu](#giới-thiệu)
2. [Công nghệ](#công-nghệ)
3. [Cài đặt và chạy](#cài-đặt-và-chạy)
4. [Sử dụng](#sử-dụng)
5. [Liên hệ](#liên-hệ)

## Giới thiệu

CloFit là website thương mại điện tử bán quần áo. Khách hàng có thể xem sản phẩm, thêm vào giỏ hàng, đặt hàng và thanh toán bằng VietQR. Admin quản lý sản phẩm và đơn hàng.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Công nghệ

* **Frontend:** React, Vite, Tailwind CSS
* **Backend:** Java 21, Spring Boot
* **Database:** MySQL
* **Thanh toán:** payOS (VietQR)

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Cài đặt và chạy

### Yêu cầu

* Java 21, Maven
* Node.js 22.12 trở lên
* MySQL

### Các bước

1. Clone dự án và vào thư mục `Website`
   ```sh
   git clone https://github.com/tai3042006/E-Commerce-Website.git
   cd E-Commerce-Website/Website
   ```

2. Đặt tài khoản admin (code không có tài khoản mặc định, mật khẩu tối thiểu 6 ký tự)
   ```powershell
   $env:ADMIN_EMAIL="<email-admin>"
   $env:ADMIN_PASSWORD="<mat-khau-admin>"
   ```
   Mặc định backend kết nối MySQL `127.0.0.1:3306`, user `root`, không mật khẩu. Các biến khác xem trong `.env.example`.

3. Chạy backend
   ```sh
   mvn package
   java -jar target/clofit-api-1.0.0.jar
   ```

4. Chạy frontend (mở terminal khác)
   ```sh
   npm ci
   npm run dev
   ```

5. Mở trình duyệt tại `http://localhost:8080`

> Hoặc chạy tất cả bằng Docker: `docker compose up --build`

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Sử dụng

* **Khách hàng:** đăng ký tại `/signup`, chọn sản phẩm, thanh toán tại `/checkout`.
* **Admin:** đăng nhập bằng `ADMIN_EMAIL` / `ADMIN_PASSWORD` đã đặt ở bước 2.

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>

## Liên hệ

Link dự án: [https://github.com/tai3042006/E-Commerce-Website](https://github.com/tai3042006/E-Commerce-Website)

<p align="right">(<a href="#readme-top">về đầu trang</a>)</p>