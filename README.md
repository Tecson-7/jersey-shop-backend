# Jersey Shop – Backend (Spring Boot REST API)

REST API for **Jersey Shop**, a full-stack e-commerce web app for buying sports jerseys. It handles user authentication, the product catalogue, shopping carts, checkout and order management for customers and admins.

**Frontend repo:** [jersey-shop-frontend](https://github.com/Tecson-7/jersey-shop-frontend) · **Live app:** https://jersey-shop-frontend-omega.vercel.app

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot (Web MVC, Data JPA, Validation) |
| Security | Spring Security, JWT (jjwt), stateless sessions |
| Database | MySQL (via Spring Data JPA / Hibernate) |
| Build | Maven (wrapper included) |
| Deployment | Docker (multi-stage build) |
| Other | Lombok |

## Features

- **Authentication & roles** – Register and log in with email and password; passwords are hashed and every request is authenticated with a JWT. Two roles: `CUSTOMER` and `ADMIN`.
- **Role-based access** – Public: auth, products, categories. Customer/Admin: cart and orders. Admin only: everything under `/api/admin/**`.
- **Product catalogue** – List all products, view one product, search by name, filter by category or size.
- **Cart** – Add items (quantity is merged if the item is already in the cart), update quantity, remove items.
- **Checkout** – Converts the cart into an order with shipping details, checks stock for every item, reduces stock, records the price at purchase time and clears the cart.
- **Orders** – Customers see their own order history. Admins see all orders and update order status (`PENDING → CONFIRMED → SHIPPED → DELIVERED`) and payment status. Payment method: Cash on Delivery / Online (recorded, no payment gateway).
- **Admin product management** – Create, update and delete products.
- **Global exception handling** – Consistent error responses through a global exception handler.
- **Seed data** – Categories are loaded automatically on first start.

## Architecture

```
React (Vite) frontend ──HTTP + JWT──▶ Spring Boot API ──JPA──▶ MySQL

Controller → Service → Repository → Entity (layered)
JwtAuthFilter → SecurityConfig (role checks)
```

```
src/main/java/com/jerseyshop/jersey_shop_backend/
├── controller/   Auth, Product, Category, Cart, Order REST controllers
├── service/      Business logic (auth, cart & checkout, orders, products)
├── repository/   Spring Data JPA repositories
├── model/        Entities: User, Product, Category, Cart, CartItem, Order, OrderItem + enums
├── dto/          Request/response objects (LoginRequest, CheckoutRequest, ...)
├── Security/     JWT utility, JWT filter, security & CORS configuration
├── config/       Category seed data loader
└── exception/    Global exception handler
```

## API Overview

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a customer, returns JWT |
| POST | `/api/auth/login` | Public | Log in, returns JWT |
| GET | `/api/products` | Public | List products (`?search=`, `?categoryId=`, `?size=`) |
| GET | `/api/products/{id}` | Public | Product details |
| GET | `/api/categories` | Public | List categories |
| GET | `/api/cart` | Customer | View cart |
| POST | `/api/cart/add` | Customer | Add item to cart |
| PUT | `/api/cart/update/{cartItemId}?quantity=` | Customer | Change quantity |
| DELETE | `/api/cart/remove/{cartItemId}` | Customer | Remove item |
| POST | `/api/cart/checkout` | Customer | Place order |
| GET | `/api/orders/my-orders` | Customer | Order history |
| GET | `/api/orders/{id}` | Customer | Order details |
| POST / PUT / DELETE | `/api/admin/products[/{id}]` | Admin | Manage products |
| GET | `/api/admin/orders` | Admin | All orders |
| PUT | `/api/admin/orders/{id}/status?status=` | Admin | Update order status |
| PUT | `/api/admin/orders/{id}/payment-status?status=` | Admin | Update payment status |

## Getting Started

**Prerequisites:** Java 17, MySQL 8, Maven (or use the included `mvnw`).

1. Create a MySQL database, e.g. `jersey_shop`.
2. Set these environment variables: `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DB`, `MYSQL_USER`, `MYSQL_PASSWORD` and optionally `PORT` (default `8080`).
3. Run:

```bash
cd jersey-shop-backend
./mvnw spring-boot:run
```

The API starts on `http://localhost:8080`.

**With Docker:**

```bash
cd jersey-shop-backend
docker build -t jersey-shop-backend .
docker run -p 8080:8080 --env-file .env jersey-shop-backend
```

## Future Improvements

- Payment gateway integration (e.g. Razorpay) for online payments
- Make checkout fully transactional (`@Transactional`) so stock is rolled back if any item fails
- Pagination and sorting for product lists
- Unit and integration tests for services and controllers

## Author

**Tecson T** – Software Developer (Fresher) · [GitHub](https://github.com/Tecson-7)
