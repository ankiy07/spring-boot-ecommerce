# Spring Boot E-Commerce Platform

A full-stack e-commerce web application built with **Spring Boot 4**, **PostgreSQL**, **Spring Security (JWT)**, **Stripe**, and **React (Vite + Redux Toolkit + Tailwind CSS + Material UI)**. The repository contains the backend REST API (`sb-ecom`), the customer storefront and Admin/Seller portal (`ecom-frontend`), and an auxiliary Spring Data JPA practice module (`media`).

---

## Repository Structure

```text
spring-boot-course/
├── sb-ecom/          # Spring Boot 4 REST API (see sb-ecom/README.md)
├── ecom-frontend/    # React 19 + Vite SPA (see ecom-frontend/README.md)
└── media/            # Standalone Spring Boot JPA relationship demo (H2 in-memory DB)
```

- Backend documentation: [sb-ecom/README.md](./sb-ecom/README.md)
- Frontend documentation: [ecom-frontend/README.md](./ecom-frontend/README.md)

---

## Product Features

### Customer Storefront (`ecom-frontend`)
- **Home & Discovery**: Hero image slider (`Swiper`), featured product showcase, About, and Contact pages.
- **Catalog Search & Filtering**: Paginated product listing with keyword search, category filter, and price/field sorting (`useProductFilter`, `useCategoryFilter`), plus a product quick-view modal.
- **Shopping Cart**: Add, increment/decrement quantity, remove items, and real-time subtotal calculation backed by `/api/carts` endpoints.
- **Address Book & Checkout**: Manage multiple shipping addresses and complete purchases with **Stripe** Payment Intents (`@stripe/react-stripe-js`) and order confirmation views. *(Note: PayPal is currently a UI placeholder showing an unavailable notice.)*
- **Authentication**: User registration, login, signout, and protected customer/admin routes (`PrivateRoute`).

### Backend API & Security (`sb-ecom`)
- **Role-Based Access Control (RBAC)**: Stateless Spring Security with `ROLE_USER`, `ROLE_SELLER`, and `ROLE_ADMIN`.
- **JWT Cookie & Bearer Auth**: `JwtUtils` issues HTTP-only `springBootEcom` cookies (`app.cookie.secure`, `app.cookie.same-site`) alongside Bearer token support for Swagger/OpenAPI testing.
- **Product & Image Management**: CRUD operations for categories and products with multipart image upload stored under `project.image` (`images/`) and served statically from `/images/**`.
- **Order & Payment Processing**: Order creation, line-item tracking, status updates (`OrderStatusUpdateDto`), and Stripe `PaymentIntent` creation via `stripe-java`.
- **Store Analytics**: Aggregated product count, total orders, and total revenue (`AnalyticsController`).
- **Interactive API Docs**: OpenAPI 3 / Swagger UI exposed via `springdoc-openapi-starter-webmvc-ui`.

### Admin & Seller Dashboard (`/admin`)
- **Dashboard Overview**: Key store metrics (total products, orders, and revenue).
- **Product & Image Management**: Create, edit, delete products, and upload/update product images (accessible to `ADMIN` and scoped to `SELLER` routes).
- **Category Management**: Create, update, and delete catalog categories (`ADMIN`).
- **Order Management**: Paginated order table (`@mui/x-data-grid`) and order status updates.
- **Seller Management**: View paginated sellers and register new seller accounts.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend (`sb-ecom`)** | Java 24, Spring Boot `4.0.1`, Spring Web MVC, Spring Data JPA, Spring Security, Spring Validation, `jjwt` `0.13.0`, PostgreSQL, ModelMapper `3.0.0`, Lombok `1.18.42`, Stripe Java `29.3.0`, Springdoc OpenAPI `3.0.0` |
| **Frontend (`ecom-frontend`)** | React `19.2.3`, Vite `7.3.1`, Redux Toolkit `2.11.2`, React Router `7.12.0`, Axios `1.13.2`, Tailwind CSS `4.1.18`, Material UI `7.3.7`, `@mui/x-data-grid` `8.25.0`, Headless UI `2.2.9`, React Hook Form `7.71.1`, Stripe React JS `5.4.1`, Swiper `12.0.3`, React Hot Toast `2.6.0` |
| **Containerization** | Multi-stage Docker build (`maven:3.9-eclipse-temurin-24` → `eclipse-temurin:24-jre`) |
| **Practice Module (`media`)** | Java 24, Spring Boot `4.0.1`, Spring Data JPA, H2 In-Memory Database |

---

## Getting Started

### Prerequisites
- **JDK 24** (or Docker)
- **PostgreSQL** running locally (default DB name: `ecommerce`)
- **Node.js & npm**
- **Stripe** test/live secret and publishable keys

### 1. Run the Backend (`sb-ecom`)

1. Create a PostgreSQL database named `ecommerce` (or update `sb-ecom/src/main/resources/application.properties`):
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce
   spring.datasource.username=postgres
   spring.datasource.password=admin@123
   ```
2. Export your Stripe secret key and start the Spring Boot application:
   ```bash
   cd sb-ecom
   export STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
   ./mvnw spring-boot:run
   ```
   - Backend runs on `http://localhost:8080`
   - Swagger UI is available at `http://localhost:8080/swagger-ui/index.html`

#### Optional: Run Backend with Docker
```bash
cd sb-ecom
docker build -t sb-ecom .
docker run -p 8080:8080 -e STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key sb-ecom
```

### 2. Run the Frontend (`ecom-frontend`)

1. Create a `.env` file inside `ecom-frontend/`:
   ```env
   VITE_BACK_END_URL=http://localhost:8080
   VITE_FRONTEND_URL=http://localhost:5173
   VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
   ```
2. Install dependencies and start the Vite development server:
   ```bash
   cd ecom-frontend
   npm install
   npm run dev
   ```
   - Frontend runs on `http://localhost:5173`

### 3. Seeded Development Accounts

On startup, `WebSecurityConfig` initializes roles (`ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN`) and creates default accounts if they do not exist:

| Role(s) | Username | Password |
|---|---|---|
| `ROLE_USER` | `user1` | `password1` |
| `ROLE_SELLER` | `seller1` | `password2` |
| `ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN` | `admin` | `adminPass` |

---

## API Overview (`sb-ecom`)

| Domain | Endpoints |
|---|---|
| **Auth** (`/api/auth`) | `POST /signin`, `POST /signup`, `POST /signout`, `GET /username`, `GET /user`, `GET /sellers` |
| **Categories** | `GET /api/public/categories`, `POST /api/admin/categories`, `PUT /api/admin/categories/{categoryId}`, `DELETE /api/admin/categories/{categoryId}` |
| **Products** | `GET /api/public/products`, `GET /api/public/categories/{categoryId}/products`, `GET /api/public/products/keyword/{keyword}`, plus `/api/admin/**` and `/api/seller/**` CRUD & `/image` upload endpoints |
| **Cart** | `POST /api/cart/create`, `POST /api/carts/products/{productId}/quantity/{quantity}`, `GET /api/carts`, `GET /api/carts/users/cart`, `PUT /api/cart/products/{productId}/quantity/{operation}`, `DELETE /api/carts/{cartId}/product/{productId}` |
| **Addresses** | `POST /api/addresses`, `GET /api/addresses`, `GET /api/addresses/{addressId}`, `GET /api/users/addresses`, `PUT /api/addresses/{addressId}`, `DELETE /api/addresses/{addressId}` |
| **Orders & Payments** | `POST /api/order/users/payments/{paymentMethod}`, `POST /api/order/stripe-client-secret`, `GET /api/admin/orders`, `GET /api/seller/orders`, `PUT /api/admin/orders/{orderId}/status`, `PUT /api/seller/orders/{orderId}/status` |
| **Analytics** | `GET /api/admin/app/analytics` |

---

## Secondary Module (`media`)

`media/` is a standalone Spring Boot project exploring JPA relationships (`SocialUser`, `SocialProfile`, `SocialGroup`, `Post`) backed by an in-memory H2 database (`DataInitializer` seeds sample records).

```bash
cd media
./mvnw spring-boot:run
```
- Endpoints: `GET /social/users`, `POST /social/users`, `DELETE /social/users/{userId}`
- H2 console enabled via `spring.h2.console.enabled=true`
