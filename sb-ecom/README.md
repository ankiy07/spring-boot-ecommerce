# `sb-ecom` — Spring Boot E-Commerce Backend

REST API backend for the [Spring Boot E-Commerce Platform](https://github.com/ankiy07/spring-boot-ecommerce), built with **Spring Boot 4.0.1**, **Java 24**, **PostgreSQL**, **Spring Security (JWT)**, **Stripe**, and **Springdoc OpenAPI**.

---

## Key Capabilities

- **Authentication & RBAC (`ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN`)**:
  - Stateless Spring Security with `AuthTokenFilter` supporting HTTP-only JWT cookies (`springBootEcom`) and Bearer tokens.
  - Configurable cookie attributes (`app.cookie.secure`, `app.cookie.same-site`) for local and production deployments.
  - CORS configured in `WebConfig` for `http://localhost:3000` and `frontend.url`.
- **Catalog & Product Images**:
  - Paginated & sortable category and product endpoints (`AppConstants`: default `pageNumber=0`, `pageSize=10`).
  - Keyword search, category filtering, and multipart product image uploads saved under `project.image` (`images/`) and served via `/images/**` (`WebMvcConfig`).
- **Cart, Addresses, Orders & Stripe Payments**:
  - Persistent cart and cart-item management per user.
  - Multi-address CRUD for shipping addresses.
  - Stripe `PaymentIntent` creation (`/api/order/stripe-client-secret`) via `stripe-java` (`29.3.0`) and transactional order placement.
- **Admin & Seller Analytics**:
  - Store metrics endpoint (`/api/admin/app/analytics`) returning product count, total revenue, and total orders (`AnalyticsResponse`).
- **OpenAPI / Swagger UI**:
  - Interactive API documentation with Bearer JWT support configured in `SwaggerConfig`.

---

## Project Layout

```text
sb-ecom/
├── Dockerfile
├── pom.xml
└── src/main/
    ├── java/com/ecommerce/project/
    │   ├── SbEcomApplication.java
    │   ├── config/          # AppConfig, AppConstants, SwaggerConfig, WebMvcConfig
    │   ├── controller/      # Auth, Category, Product, Cart, Address, Order, Analytics
    │   ├── exceptions/      # Global exception handler & custom API exceptions
    │   ├── model/           # JPA entities (User, Role, Product, Category, Cart, Order, Payment, Address)
    │   ├── payload/         # Request/Response DTOs
    │   ├── repositories/    # Spring Data JPA repositories
    │   ├── security/        # WebSecurityConfig, CORS, JWT utils/filter, UserDetails
    │   ├── service/         # Service interfaces & implementations (incl. StripeService, FileService)
    │   └── util/            # AuthUtil helper
    └── resources/
        └── application.properties
```

---

## Configuration (`application.properties`)

| Property | Default / Description |
|---|---|
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/ecommerce` |
| `spring.datasource.username` / `password` | `postgres` / `admin@123` |
| `spring.jpa.hibernate.ddl-auto` | `update` |
| `project.image` | `images/` |
| `image.base.url` | `http://localhost:8080/images` |
| `frontend.url` | `http://localhost:5173/` |
| `spring.app.jwtSecret` | Secret key for signing JWTs |
| `spring.app.jwtExpirationMs` | `300000000` |
| `spring.ecom.app.jwtCookieName` | `springBootEcom` |
| `app.cookie.secure` / `app.cookie.same-site` | `false` / `Lax` |
| `stripe.secret.key` | `${STRIPE_SECRET_KEY}` |

---

## Running Locally

### Maven Wrapper
```bash
export STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
./mvnw spring-boot:run
```

- API base URL: `http://localhost:8080/api`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`

### Docker
`Dockerfile` uses a multi-stage build (`maven:3.9-eclipse-temurin-24` → `eclipse-temurin:24-jre`) and listens on `${PORT:-8080}`:
```bash
docker build -t sb-ecom .
docker run -p 8080:8080 -e STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key sb-ecom
```

---

## Seeded Development Accounts

On startup, `WebSecurityConfig` ensures roles (`ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN`) and sample users exist:

| Username | Email | Password | Roles |
|---|---|---|---|
| `user1` | `user1@example.com` | `password1` | `ROLE_USER` |
| `seller1` | `seller1@example.com` | `password2` | `ROLE_SELLER` |
| `admin` | `admin@example.com` | `adminPass` | `ROLE_USER`, `ROLE_SELLER`, `ROLE_ADMIN` |

---

## REST Endpoints

- **Auth (`/api/auth`)**: `POST /signin`, `POST /signup`, `POST /signout`, `GET /username`, `GET /user`, `GET /sellers`
- **Categories**: `GET /api/public/categories`, `POST /api/admin/categories`, `PUT /api/admin/categories/{categoryId}`, `DELETE /api/admin/categories/{categoryId}`
- **Products**: `GET /api/public/products`, `GET /api/public/categories/{categoryId}/products`, `GET /api/public/products/keyword/{keyword}`, plus `/api/admin/**` and `/api/seller/**` product CRUD & `/image` upload
- **Cart**: `POST /api/cart/create`, `POST /api/carts/products/{productId}/quantity/{quantity}`, `GET /api/carts`, `GET /api/carts/users/cart`, `PUT /api/cart/products/{productId}/quantity/{operation}`, `DELETE /api/carts/{cartId}/product/{productId}`
- **Addresses**: `POST /api/addresses`, `GET /api/addresses`, `GET /api/addresses/{addressId}`, `GET /api/users/addresses`, `PUT /api/addresses/{addressId}`, `DELETE /api/addresses/{addressId}`
- **Orders & Stripe**: `POST /api/order/users/payments/{paymentMethod}`, `POST /api/order/stripe-client-secret`, `GET /api/admin/orders`, `GET /api/seller/orders`, `PUT /api/admin/orders/{orderId}/status`, `PUT /api/seller/orders/{orderId}/status`
- **Analytics**: `GET /api/admin/app/analytics`
