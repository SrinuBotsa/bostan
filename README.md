# Helios GreenLight Solar — Backend API

A Spring Boot backend for managing solar installation survey submissions. It supports two roles — **Admin** and **Surveyor** — with JWT authentication, OTP-based 2FA/password reset, AWS S3 image uploads, and Excel/PDF export.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Local Setup](#local-setup)
- [Docker Setup](#docker-setup)
- [Deployment (Render / Railway / any cloud)](#deployment)
- [API Documentation](#api-documentation)
- [First-Time Admin Setup](#first-time-admin-setup)
- [CORS Configuration](#cors-configuration)

---

## Tech Stack

| Layer       | Technology                        |
|-------------|-----------------------------------|
| Language    | Java 25                           |
| Framework   | Spring Boot 4.x                   |
| Database    | PostgreSQL                        |
| ORM         | Spring Data JPA / Hibernate       |
| Auth        | JWT + OTP (email-based)           |
| Storage     | AWS S3                            |
| Email       | SMTP via Brevo (or any relay)     |
| Build       | Maven (wrapper included)          |
| Container   | Docker (multi-stage)              |

---

## Prerequisites

Before you start, make sure you have:

- **Java 25** (or use Docker — no local JDK needed)
- **Maven** — or use the included `./mvnw` wrapper
- **PostgreSQL** — local install or a managed DB (Supabase, Neon, Railway, etc.)
- **AWS account** — S3 bucket for image uploads
- **SMTP credentials** — Brevo free tier works; Gmail SMTP also works

---

## Project Structure

```
src/
├── main/java/com/productapp/backend/
│   ├── config/          # Security, CORS, AWS, Swagger config
│   ├── controller/      # REST endpoints (Admin, Surveyor, Auth)
│   ├── dto/             # Request/Response objects
│   ├── entity/          # JPA entities
│   ├── exception/       # Custom exceptions + global handler
│   ├── repository/      # Spring Data JPA repositories
│   ├── security/        # JWT filter + service
│   └── service/         # Business logic
└── main/resources/
    └── application.properties   
```

---


---

## Local Setup

### 1. Clone the repo

```bash
git clone <your-repo-url>
cd helios-greenlight-solar-main
```

### 2. Create the PostgreSQL database

```sql
CREATE DATABASE your_database_name;
```

### 3. Set environment variables

Either export them in your shell:

```bash
export DB_URL=jdbc:postgresql://localhost:5432/your_database_name
export DB_USERNAME=postgres
# ... etc
```

Or use a `.env` file with a tool like [dotenv-run](https://github.com/dtinth/dotenv-run), or configure them in your IDE's run configuration.

### 4. Run the app

```bash
./mvnw spring-boot:run
```

The API starts on **http://localhost:8080**.

Swagger UI is available at: **http://localhost:8080/swagger-ui/index.html**

---

## Docker Setup

### Build the image

```bash
docker build -t helios-solar-backend .
```


### CORS: update `SecurityConfig.java`

Open `src/main/java/com/productapp/backend/config/SecurityConfig.java` and add your production frontend URL where indicated by the `TODO` comment:

```java
configuration.setAllowedOrigins(List.of(
    "https://your-app.vercel.app",   // ← your frontend URL
    "http://localhost:3000"
));
```

Alternatively, this is also controlled by the `CORS_ALLOWED_ORIGINS` env var in `WebConfig.java`, so setting that env var is usually enough.

---

## API Documentation

After starting the app, visit:

```
http://localhost:8080/swagger-ui/index.html
```

All endpoints are documented there. Key route groups:

| Prefix              | Who can access       | Description                        |
|---------------------|----------------------|------------------------------------|
| `POST /api/auth/**` | Public               | Login, signup, OTP, password reset |
| `GET/POST /api/surveyor/**` | Surveyors  | Submit and manage own surveys      |
| `GET/POST /api/admin/**`    | Admins     | Full submission management, exports|

---

## First-Time Admin Setup

The app does **not** seed a default admin on startup (for security). To create your first admin, connect directly to your PostgreSQL database and insert a row:

```sql
INSERT INTO admins (username, email, password, created_at)
VALUES (
  'admin',
  'admin@yourdomain.com',
  '<bcrypt-hashed-password>',
  NOW()
);
```

To generate a BCrypt hash, use an online tool or run:

```bash
# Using htpasswd (Apache utils)
htpasswd -bnBC 10 "" yourpassword | tr -d ':\n'

# Or a short Java snippet
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
System.out.println(new BCryptPasswordEncoder().encode("yourpassword"));
```

Once inserted, log in via `POST /api/auth/admin/login` — it will trigger a 2FA OTP to the admin email.

---

## CORS Configuration

CORS is configured in two places:

1. **`application.properties`** — `app.cors.allowed-origins` (used by `WebConfig.java`)  
   Set via the `CORS_ALLOWED_ORIGINS` environment variable.

2. **`SecurityConfig.java`** — hardcoded list inside `corsConfigurationSource()`  
   Update the `TODO` line with your production frontend URL.

For local development, `http://localhost:3000` is allowed by default.

--
