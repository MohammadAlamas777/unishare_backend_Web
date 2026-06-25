# UniShare — Backend 🎓

The **REST API** powering UniShare, a peer-to-peer rental marketplace for
university students. Built with **Java & Spring Boot**.

This is the backend of a collaborative full-stack project:
- **Backend (this repo):** developed by **Emran Youssef Al-Khaleel**
- **Frontend:** [UniShare_Frontend](https://github.com/MohammadAlamas777/UniShare_Frontend), developed by Mohammad Alamas

## ✨ Features

- 🔐 **Authentication & security** — JWT-based auth with Spring Security
- 👥 **Users & roles** — student and admin roles
- 📦 **Listings** — full CRUD, categories, conditions, and image uploads
- 📅 **Bookings** — rent items by the day with booking status tracking
- 💳 **Payments** — online and cash payment handling
- 💬 **Chat** — messaging between users
- ⭐ **Reviews** — owner ↔ renter ratings
- 📍 **Meet-up locations** — arrange item handovers
- 📧 **Password reset** — OTP via email
- 🛠️ **Admin** — manage users, listings, and bookings
- 📖 **API docs** — interactive Swagger / OpenAPI UI

## 🧰 Tech Stack

- **Java** + **Spring Boot**
- **Spring Data JPA** + **Hibernate**
- **MySQL** database
- **Flyway** for versioned database migrations
- **Spring Security** + **JWT** (jjwt)
- **MapStruct** for DTO mapping
- **Lombok**
- **Spring Mail** for transactional emails
- **springdoc-openapi** (Swagger UI)
- **Maven**

## 🚀 Getting Started

> Requires **Java 21+**, **Maven**, and a running **MySQL** server.

```bash
# 1. Clone the repo
git clone https://github.com/MohammadAlamas777/unishare_backend_Web.git
cd unishare_backend_Web

# 2. Configure your environment (see below), then run:
./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`. Once running, explore the endpoints
via Swagger UI at `http://localhost:8080/swagger-ui.html`.

### Configuration

Provide these as environment variables (do **not** hardcode them):

| Variable        | Description                  |
| --------------- | ---------------------------- |
| `DB_USERNAME`   | MySQL username               |
| `DB_PASSWORD`   | MySQL password               |
| `JWT_SECRET`    | Secret key for signing JWTs  |
| `MAIL_USERNAME` | SMTP username                |
| `MAIL_PASSWORD` | SMTP password                |

## 👥 Authors

- **Emran Youssef Al-Khaleel** — Backend
- **Mohammad Alamas** — Frontend ([UniShare_Frontend](https://github.com/MohammadAlamas777/UniShare_Frontend))
