# EcomVerse — E-Commerce Microservices Platform

A microservices-based e-commerce platform built as a team project. Customers browse products, place orders and pay with an in-app wallet or Razorpay; admins manage products, orders and payments from a dashboard.

> This is my fork of the team repository [dasraj1234/ecommerce-microservices](https://github.com/dasraj1234/ecommerce-microservices). The `main` branch here holds the **final version** of the project.

---

## Architecture

```mermaid
flowchart LR
    UI["React frontend<br/>(Vite :5173)"] --> GW["API Gateway :8080<br/>JWT auth · routing · CORS"]
    GW --> AUTH["Auth & User Service :8081"]
    GW --> PO["Product-Order Service :8082"]
    GW --> PW["Payment-Wallet Service :8083"]
    PO -- REST --> PW
    PW <--> K[("Kafka<br/>fraud events")]
    AUTH --> DB[("MySQL 8")]
    PO --> DB
    PW --> DB
    PW -.-> RZ["Razorpay"]
```

| Service | Port | Responsibility |
|---|---|---|
| `api-gateway` | 8080 | Single entry point: routing, CORS, JWT validation, role and ownership checks |
| `auth-user-service` | 8081 | User registration, login, JWT issuing, user lookups |
| `product-order-service` | 8082 | Products, categories, orders, stock checks |
| `payment-wallet-service` | 8083 | Wallet, payments, Razorpay, Kafka-based fraud detection, email alerts, MIS reports |
| `react-frontend` | 5173 | Customer and admin portals |

## Tech stack

**Backend:** Java 17 · Spring Boot 3 · Spring Security · Spring Cloud Gateway · Spring Data JPA / JDBC · JWT (jjwt) · Apache Kafka · MySQL 8
**Frontend:** React 18 · Vite · React Router · Tailwind CSS · Recharts
**Payments:** Razorpay Checkout
**Tooling:** Docker Compose · Maven

## Getting started

**Prerequisites:** Java 17, Maven, Node.js 18+, Docker Desktop.

1. **Database** — start MySQL in Docker (the schema and seed data are imported automatically on first start):
   ```bash
   docker compose up -d mysql
   ```
   Or import `ecommercedb_11thjuly.sql` into a local MySQL 8 instance.
2. **Configuration** — set your own Razorpay test keys and mail credentials in
   `payment-wallet-service/src/main/resources/application.properties`. Don't commit real secrets.
3. **Backend** — on Windows, `start-all.bat` starts Kafka/Zookeeper (Docker) and all four Spring Boot services. Otherwise, run `mvn spring-boot:run` in each service folder.
4. **Frontend:**
   ```bash
   cd react-frontend
   npm install
   npm run dev
   ```
   Open http://localhost:5173. The Vite dev server proxies API calls to the gateway on :8080.

## Team

Built by a team of contributors. Project lead: [dasraj1234](https://github.com/dasraj1234).
Contributors: [ARKA7781](https://github.com/ARKA7781) · [AnirbanKolay22](https://github.com/AnirbanKolay22) · [Tiyasha496](https://github.com/Tiyasha496) · [nathUjjal](https://github.com/nathUjjal)

## My contributions — Ujjal Nath ([nathUjjal](https://github.com/nathUjjal))

**Auth & User Service** (`auth-user-service`) — designed and built from scratch
- REST API for user registration and login (`POST /users/register`, `POST /auth/login`) with Spring Boot 3 and stateless Spring Security.
- JWT authentication (HS256, jjwt): signed tokens carry `role` and `userId` claims; a custom JWT filter and entry point protect the user endpoints.
- Passwords hashed with BCrypt; role-based access (`ADMIN` / `USER`) on admin-only user endpoints.
- Business user IDs (`USER-1001`, …) generated at signup and backfilled for existing accounts on startup, so the order, payment and wallet services can key on them.
- Centralized exception handling (`@RestControllerAdvice`) with consistent error responses for invalid credentials, duplicate users and missing resources.
- Layered design (controller → service → repository, DTOs) with Spring Data JPA on MySQL.

**Development environment**
- Dockerized MySQL 8 in `docker-compose.yml` with a health check, a persistent volume and automatic schema and seed import on first start.
