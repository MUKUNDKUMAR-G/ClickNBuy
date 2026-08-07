# ClickNBuy

**Full-stack e-commerce web app** — browse products, manage a cart, place orders, and handle admin catalog CRUD with role-based security.

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.7-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.x-005F0F?logo=thymeleaf&logoColor=white)](https://www.thymeleaf.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

**Live demo:** run locally at `http://localhost:8080` · **Author:** [MUKUNDKUMAR-G](https://github.com/MUKUNDKUMAR-G)

---

## At a Glance

| | |
|---|---|
| **Project type** | E-commerce platform (monolithic MVC) |
| **Users** | Customer (`USER`) + Admin (`ADMIN`) |
| **Core flows** | Register → OTP verify → Shop → Cart → Checkout → Orders |
| **Architecture** | Controller → Service → Repository → PostgreSQL |
| **UI** | Server-rendered Thymeleaf + Bootstrap 5 |

### Skills Demonstrated

Spring Boot · Spring Security · Spring Data JPA · RESTful MVC · PostgreSQL · Thymeleaf · BCrypt auth · OTP verification · Email (SMTP) · File uploads · Docker · Maven · Lombok · Bean Validation

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| Backend | Java 17, Spring Boot 3.5.7, Spring MVC |
| Security | Spring Security 6, BCrypt, role-based access |
| Data | Spring Data JPA, Hibernate, PostgreSQL |
| Frontend | Thymeleaf, Bootstrap 5 |
| Integrations | Spring Mail (OTP email), Twilio SDK (SMS, optional), demo checkout |
| DevOps | Maven, Docker (multi-stage), DevTools |

---

## Features

**Customer**
- Registration with validation, email OTP verification, login/logout
- Forgot password with OTP reset (5 min expiry)
- Product catalog with pagination and sorting
- Shopping cart with stock checks
- Checkout and order history

**Admin**
- Add, edit, and delete products with image upload
- Paginated catalog on the home page

**System**
- Auto-seeded admin account on first run
- Local image storage (`uploads/products`)
- Session flash messages for success/error feedback

---

## Quick Start

**Requirements:** Java 17+, PostgreSQL 14+, Maven (or use `./mvnw`)

```bash
git clone https://github.com/MUKUNDKUMAR-G/clickNbuy-SpringBoot-Thymeleaf.git
cd clickNbuy-SpringBoot-Thymeleaf
```

**1. Create the database**

```sql
CREATE DATABASE clicknbuy;
```

**2. Configure** `src/main/resources/application.properties`

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/clicknbuy
spring.datasource.username=postgres
spring.datasource.password=your_password

spring.mail.username=your_email@gmail.com
spring.mail.password=your_gmail_app_password
```

**3. Run**

```bash
./mvnw spring-boot:run        # Linux / macOS
mvnw.cmd spring-boot:run      # Windows
```

**4. Open** [http://localhost:8080](http://localhost:8080)

| Account | Email | Password |
|---------|-------|----------|
| Admin (auto-created) | `admin@gmail.com` | `admin123` |
| Customer | Register at `/register` | — |

---

## Architecture

```
Browser (Thymeleaf)
       ↓
Controllers  →  ViewController · UserController · AdminController
       ↓
Services     →  UserServiceImpl · AdminServiceImpl
       ↓
Repositories →  JPA (User, Product, CartItem, Order, OrderItem)
       ↓
PostgreSQL
```

---

## Project Structure

```
src/main/java/com/m15/clicknbuy/
├── controller/     # HTTP routes
├── service/impl/   # Business logic
├── entity/         # JPA models
├── repository/     # Data access
├── config/         # Security & web config
├── security/       # UserDetails integration
├── dto/            # Form validation objects
└── util/           # OTP, file upload, admin seed

src/main/resources/
├── application.properties
└── templates/      # Thymeleaf pages (home, cart, checkout, admin, etc.)
```

---

## Configuration

| Property | Purpose | Default |
|----------|---------|---------|
| `server.port` | App port | `8080` |
| `spring.datasource.*` | PostgreSQL connection | `localhost:5432/clicknbuy` |
| `spring.jpa.hibernate.ddl-auto` | Schema management | `update` |
| `upload.dir` | Product image folder | `uploads/products` |
| `twilio.*` | SMS OTP (optional) | disabled |
| `razorpay.*` | Payment (optional) | demo mode |

---

## Security

| Role | Access |
|------|--------|
| Public | Home, login, register, OTP, password reset |
| `ROLE_USER` | `/user/**` — cart, checkout, orders |
| `ROLE_ADMIN` | `/admin/**` — product management |

Passwords are BCrypt-hashed. Unverified users cannot log in.

---

## Docker

```bash
docker build -t clicknbuy:latest .
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/clicknbuy \
  -e SPRING_DATASOURCE_USERNAME=postgres \
  -e SPRING_DATASOURCE_PASSWORD=postgres \
  clicknbuy:latest
```

PostgreSQL must be running and reachable from the container.

---

## MADE BY

[MUKUNDKUMAR-G](https://github.com/MUKUNDKUMAR-G)
