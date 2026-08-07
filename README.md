<div align="center">

# 🛒 ClickNBuy

### A Full-Stack E-Commerce Web Application

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.7-brightgreen?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java)](https://www.oracle.com/java/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?style=for-the-badge&logo=postgresql)](https://www.postgresql.org/)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.x-green?style=for-the-badge&logo=thymeleaf)](https://www.thymeleaf.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?style=for-the-badge&logo=docker)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**ClickNBuy** is a feature-rich, production-ready e-commerce platform built with **Spring Boot**, **Spring Security**, **Thymeleaf**, and **PostgreSQL**. It supports role-based access for Admins and Users, complete shopping cart management, OTP-based email/SMS verification, and a simulated checkout flow with Razorpay-style order tracking.

[🌐 GitHub Profile](https://github.com/MUKUNDKUMAR-G) · [🐛 Report a Bug](https://github.com/MUKUNDKUMAR-G/clickNbuy-SpringBoot-Thymeleaf/issues) · [✨ Request Feature](https://github.com/MUKUNDKUMAR-G/clickNbuy-SpringBoot-Thymeleaf/issues)

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🏗️ Architecture](#️-architecture)
- [🧱 Tech Stack](#-tech-stack)
- [📁 Project Structure](#-project-structure)
- [⚙️ Prerequisites](#️-prerequisites)
- [🚀 Getting Started](#-getting-started)
  - [Local Setup](#local-setup)
  - [Docker Setup](#docker-setup)
- [🔧 Configuration](#-configuration)
- [🔐 Security & Roles](#-security--roles)
- [📦 Key Modules](#-key-modules)
- [🗃️ Database Schema](#️-database-schema)
- [📬 OTP & Notifications](#-otp--notifications)
- [🖼️ Image Storage](#️-image-storage)
- [🛣️ API Routes](#️-api-routes)
- [🤝 Contributing](#-contributing)

---

## ✨ Features

### 👤 User Features
- 📝 **Registration** with email & mobile uniqueness validation
- 📧 **Dual OTP Verification** — sent via Email (SMTP) and SMS (Twilio)
- 🔒 **Secure Login** with Spring Security & BCrypt password hashing
- 🔑 **Forgot Password** flow with OTP-based password reset (5-minute expiry)
- 🛍️ **Browse Products** with pagination, sorting by name / price / category
- 🛒 **Shopping Cart** — add, increase, decrease quantity (real-time stock management)
- 💳 **Checkout** with address input and simulated payment processing
- 📦 **Order History** with status tracking (PENDING / PAID / DELIVERED / CANCELLED)

### 🔧 Admin Features
- ➕ **Add Products** with image upload (Cloudinary integration)
- ✏️ **Edit Products** — update all fields including image replacement
- 🗑️ **Delete Products** — safely removes cart items and nullifies order history references
- 🏠 **Home Page** — paginated product catalog with sorting controls

### 🏗️ System Features
- 🐳 **Docker Support** — multi-stage production-ready Dockerfile
- 🔄 **Auto Admin Initializer** — seeds default admin on startup
- 📊 **Pagination** — configurable page size and sort direction
- 🔁 **Session Flash Messages** — success/error messaging across redirects

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Browser (Thymeleaf)                  │
└────────────────────────┬────────────────────────────────┘
                         │ HTTP Requests
┌────────────────────────▼────────────────────────────────┐
│              Spring MVC Controller Layer                  │
│   ViewController  │  UserController  │  AdminController   │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                  Service Layer                            │
│         UserService  │  AdminService                     │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│           Repository Layer (Spring Data JPA)             │
│  UserRepository │ ProductRepository │ OrderRepository    │
│  CartItemRepository │ OrderItemRepository                 │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                 PostgreSQL Database                       │
└─────────────────────────────────────────────────────────┘
```

---

## 🧱 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend Framework** | Spring Boot 3.5.7 |
| **Language** | Java 17 |
| **Security** | Spring Security 6 + BCrypt |
| **Template Engine** | Thymeleaf 3 + `thymeleaf-extras-springsecurity6` |
| **ORM** | Spring Data JPA + Hibernate |
| **Database** | PostgreSQL |
| **Email** | Spring Mail (Gmail SMTP) |
| **SMS** | Twilio SDK 8.10.0 |
| **Image Storage** | Cloudinary (+ local fallback) |
| **Payment** | Razorpay (simulated / demo mode) |
| **Build Tool** | Maven |
| **Containerization** | Docker (multi-stage build) |
| **Utilities** | Lombok, Spring Validation |
| **Dev Tools** | Spring Boot DevTools |

---

## 📁 Project Structure

```
clickNbuy-SpringBoot-Thymeleaf/
├── 📄 Dockerfile                        # Multi-stage Docker build
├── 📄 pom.xml                           # Maven dependencies
├── 📄 mvnw / mvnw.cmd                   # Maven wrapper scripts
└── src/
    └── main/
        ├── java/com/m15/clicknbuy/
        │   ├── 🚀 ClickNBuyApplication.java     # Main entry point
        │   ├── config/
        │   │   ├── MySecurityConfiguration.java  # Spring Security config
        │   │   └── WebMvcConfig.java             # Static resource mapping
        │   ├── controller/
        │   │   ├── ViewController.java           # Public page routes
        │   │   ├── UserController.java           # User-facing routes
        │   │   └── AdminController.java          # Admin-only routes
        │   ├── service/
        │   │   ├── UserService.java              # User service interface
        │   │   ├── AdminService.java             # Admin service interface
        │   │   └── impl/
        │   │       ├── UserServiceImpl.java      # Business logic: user flows
        │   │       └── AdminServiceImpl.java     # Business logic: product mgmt
        │   ├── entity/
        │   │   ├── User.java                     # User JPA entity
        │   │   ├── Product.java                  # Product JPA entity
        │   │   ├── CartItem.java                 # Cart item entity
        │   │   ├── Order.java                    # Order entity
        │   │   └── OrderItem.java                # Order line item entity
        │   ├── repository/
        │   │   ├── UserRepository.java
        │   │   ├── ProductRepository.java
        │   │   ├── CartItemRepository.java
        │   │   ├── OrderRepository.java
        │   │   └── OrderItemRepository.java
        │   ├── dto/
        │   │   ├── UserDto.java                  # Registration form DTO
        │   │   ├── ProductDto.java               # Product form DTO
        │   │   └── PasswordDto.java              # Password reset DTO
        │   ├── dao/
        │   │   └── UserDao.java                  # Custom user queries
        │   ├── security/
        │   │   ├── CustomUserDetails.java        # UserDetails implementation
        │   │   └── CustomUserDetailService.java  # UserDetailsService impl
        │   └── util/
        │       ├── OtpSender.java               # Email + SMS OTP dispatcher
        │       ├── CloudinaryHelper.java         # Cloudinary upload/delete
        │       └── AdminInitializer.java         # Seeds default admin user
        └── resources/
            ├── application.properties            # App configuration
            └── templates/                        # Thymeleaf HTML pages
                ├── home.html                     # Product listing
                ├── login.html                    # Login page
                ├── register.html                 # Registration form
                ├── otp.html                      # OTP verification
                ├── forgot-password.html          # Forgot password
                ├── reset-password.html           # Password reset
                ├── cart.html                     # Shopping cart
                ├── checkout.html                 # Checkout page
                ├── orders.html                   # Order history
                ├── add-product.html              # Admin: add product
                ├── edit.html                     # Admin: edit product
                └── email-template.html           # Email OTP template
```

---

## ⚙️ Prerequisites

Make sure the following are installed on your system:

| Tool | Version | Download |
|------|---------|----------|
| Java JDK | 17+ | [Adoptium](https://adoptium.net/) |
| Maven | 3.8+ | [Maven Download](https://maven.apache.org/) |
| PostgreSQL | 14+ | [PostgreSQL Download](https://www.postgresql.org/download/) |
| Docker | Latest | [Docker Desktop](https://www.docker.com/products/docker-desktop/) *(optional)* |

---

## 🚀 Getting Started

### Local Setup

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/MUKUNDKUMAR-G/clickNbuy-SpringBoot-Thymeleaf.git
cd clickNbuy-SpringBoot-Thymeleaf
```

#### 2️⃣ Configure PostgreSQL Database

Create the database (the app will auto-create tables on startup):

```sql
CREATE DATABASE clicknbuy;
```

#### 3️⃣ Configure Application Properties

Edit `src/main/resources/application.properties`:

```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/clicknbuy
spring.datasource.username=your_postgres_username
spring.datasource.password=your_postgres_password

# Email (Gmail SMTP)
spring.mail.username=your_gmail@gmail.com
spring.mail.password=your_app_password          # Use Gmail App Password

# Twilio (SMS OTP) - optional
twilio.sid=your_twilio_account_sid
twilio.auth.token=your_twilio_auth_token
twilio.mobile=your_twilio_phone_number

# Razorpay - optional (runs in demo mode without this)
razorpay.id=your_razorpay_key_id
razorpay.secret=your_razorpay_key_secret

# Cloudinary (Image Uploads)
# Configure your Cloudinary credentials in CloudinaryHelper.java
```

> **💡 Tip:** For Gmail, generate an [App Password](https://support.google.com/accounts/answer/185833) instead of your regular password.

#### 4️⃣ Build & Run

```bash
# Using Maven Wrapper (recommended)
./mvnw spring-boot:run

# OR using Maven directly
mvn spring-boot:run
```

#### 5️⃣ Access the Application

| URL | Description |
|-----|-------------|
| `http://localhost:8080/` | Home page (product listing) |
| `http://localhost:8080/login` | Login page |
| `http://localhost:8080/register` | Registration page |
| `http://localhost:8080/admin/add-product` | Admin: Add product *(requires ADMIN role)* |

> **🔑 Default Admin Credentials** are auto-seeded by `AdminInitializer.java` on first startup. Check the class for the default email/password.

---

### Docker Setup

#### 1️⃣ Build the Docker Image

```bash
docker build -t clicknbuy:latest .
```

#### 2️⃣ Run with Docker

```bash
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/clicknbuy \
  -e SPRING_DATASOURCE_USERNAME=postgres \
  -e SPRING_DATASOURCE_PASSWORD=postgres \
  clicknbuy:latest
```

#### 3️⃣ Run with Docker Compose *(recommended)*

Create a `docker-compose.yml`:

```yaml
version: '3.8'
services:
  app:
    image: clicknbuy:latest
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/clicknbuy
      - SPRING_DATASOURCE_USERNAME=postgres
      - SPRING_DATASOURCE_PASSWORD=postgres
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: clicknbuy
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

```bash
docker-compose up -d
```

---

## 🔧 Configuration

All configurations are in `src/main/resources/application.properties`:

| Property | Description | Default |
|----------|-------------|---------|
| `server.port` | Server port | `8080` |
| `spring.datasource.url` | PostgreSQL JDBC URL | `localhost:5432/clicknbuy` |
| `spring.jpa.hibernate.ddl-auto` | DB schema strategy | `update` |
| `spring.mail.host` | SMTP host | `smtp.gmail.com` |
| `spring.mail.port` | SMTP port | `587` |
| `upload.dir` | Local image upload path | `uploads/products` |
| `spring.servlet.multipart.max-file-size` | Max upload file size | `10MB` |

---

## 🔐 Security & Roles

The app uses **Spring Security 6** with role-based access control:

| Role | Access |
|------|--------|
| **PUBLIC** | `/`, `/login`, `/register`, `/otp`, `/resend-otp`, `/forgot-password`, `/reset-password`, `/uploads/**` |
| **ROLE_USER** | All `/user/**` routes (cart, checkout, orders) |
| **ROLE_ADMIN** | All `/admin/**` routes (add/edit/delete products) |

- Passwords are hashed with **BCryptPasswordEncoder**
- Session-based authentication with custom login page at `/login`
- Default redirect after login: `/` (home page)
- Logout clears session and redirects to `/login?logout`

---

## 📦 Key Modules

### 🛒 Cart Management
- Session-aware cart per authenticated user
- Real-time stock decrement on add-to-cart
- Stock replenishment on item removal/decrease
- Prevents adding out-of-stock items

### 📦 Order Processing
- Generates a demo Razorpay-style Order ID and Payment ID
- Saves order with delivery address, total, date, and status
- Atomically clears the cart after successful order placement
- Soft-deletes product references in order history on product deletion

### 🔑 OTP Verification
- 6-digit random OTP generated on registration and password reset
- OTP expires in **5 minutes**
- Delivered via **Email (Gmail SMTP)** and **SMS (Twilio)**
- Resend OTP resets the 5-minute window

### 🖼️ Image Management (Cloudinary)
- Admin uploads product images via `MultipartFile`
- Images stored in Cloudinary with auto-generated URLs
- Old images are deleted from Cloudinary on product update/delete
- Local storage fallback available via `upload.dir`

---

## 🗃️ Database Schema

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│     user     │     │   cart_item  │     │     product      │
├──────────────┤     ├──────────────┤     ├──────────────────┤
│ id (PK)      │◄────│ user_id (FK) │     │ id (PK)          │
│ name         │     │ product_id   │────►│ name             │
│ email        │     │ quantity     │     │ price            │
│ password     │     └──────────────┘     │ stock            │
│ mobile       │                          │ description      │
│ gender       │     ┌──────────────┐     │ imageLink        │
│ otp          │     │    orders    │     │ category         │
│ verified     │     ├──────────────┤     │ createdTime      │
│ role         │◄────│ user_id (FK) │     └──────────────────┘
│ createdTime  │     │ totalAmount  │
└──────────────┘     │ deliveryAddr │     ┌──────────────────┐
                     │ orderDate    │     │   order_item     │
                     │ status       │     ├──────────────────┤
                     │ razorpay*    │◄────│ order_id (FK)    │
                     └──────────────┘     │ product_id (FK)  │
                                          │ quantity         │
                                          │ price            │
                                          └──────────────────┘
```

---

## 📬 OTP & Notifications

The `OtpSender` utility handles dual-channel OTP delivery:

- **Email Channel**: Uses Spring Mail with Gmail SMTP (TLS on port 587). Sends a styled HTML email from `email-template.html`.
- **SMS Channel**: Uses the Twilio SDK to send an SMS to the registered mobile number.

> Both channels are triggered simultaneously during registration and password reset. OTP validity window is **5 minutes**.

---

## 🖼️ Image Storage

Product images use **Cloudinary** as the primary storage backend via `CloudinaryHelper.java`:

- `saveToCloudinary(MultipartFile)` — uploads image and returns the secure URL
- `deleteFromCloudinary(imageLink)` — removes image by extracting public ID from the URL

> Local file storage is available as a fallback (configured via `upload.dir=uploads/products`).

---

## 🛣️ API Routes

### Public Routes

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Home — paginated product listing |
| GET | `/login` | Login page |
| GET | `/register` | Registration form |
| POST | `/register` | Submit registration |
| POST | `/otp` | Verify OTP |
| GET | `/resend-otp?id={id}` | Resend OTP |
| GET | `/forgot-password` | Forgot password form |
| POST | `/forgot-password` | Send reset OTP |
| GET | `/reset-password` | Reset password form |
| POST | `/reset-password` | Submit new password |

### User Routes (`ROLE_USER`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/user/add-cart/{id}` | Add product to cart |
| GET | `/user/cart` | View cart |
| GET | `/user/cart/increase/{id}` | Increase cart item quantity |
| GET | `/user/cart/decrease/{id}` | Decrease cart item quantity |
| GET | `/user/checkout` | Checkout page |
| POST | `/user/payment/dummy` | Place order (demo payment) |
| GET | `/user/orders` | View order history |

### Admin Routes (`ROLE_ADMIN`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/admin/add-product` | Add product form |
| POST | `/admin/add-product` | Submit new product |
| GET | `/admin/edit/{id}` | Edit product form |
| POST | `/admin/update-product` | Update product |
| GET | `/admin/delete/{id}` | Delete product |

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** this repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m 'Add: your feature description'`
4. **Push** to the branch: `git push origin feature/your-feature-name`
5. **Open** a Pull Request

---

<div align="center">

**Made with ❤️ by [MUKUNDKUMAR-G](https://github.com/MUKUNDKUMAR-G)**

⭐ If you found this project helpful, please give it a star!

</div>
