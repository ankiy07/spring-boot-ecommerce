# `ecom-frontend` — React E-Commerce Storefront & Admin Portal

Frontend SPA for the [Spring Boot E-Commerce Platform](https://github.com/ankiy07/spring-boot-ecommerce), built with **React 19**, **Vite 7**, **Redux Toolkit**, **React Router 7**, **Tailwind CSS 4**, **Material UI 7**, and **Stripe**.

---

## Features

- **Storefront & Catalog**:
  - Home page with `HeroBanner` carousel (`Swiper`) and featured products.
  - Paginated product grid (`Products`, `Filter`, `ProductCard`, `ProductViewModal`) with keyword search, category selection, and sorting synced via URL query parameters (`useProductFilter`, `useCategoryFilter`).
- **User Authentication & Route Guards**:
  - `LogIn` and `Register` forms powered by `react-hook-form` and `react-hot-toast`.
  - Cookie-authenticated Axios client (`withCredentials: true`) and `PrivateRoute` gating customer checkout and `/admin` routes.
- **Shopping Cart & Checkout**:
  - Cart item quantity adjustments (`Cart`, `ItemContent`, `SetQuantity`, `CartEmpty`).
  - Address selection, creation, editing, and deletion (`AddressInfo`, `AddressList`, `AddAddressForm`).
  - **Stripe** card checkout (`StripePayment`, `PaymentForm`, `PaymentConfirmation`) with `OrderSummary`. *(PayPal currently displays an unavailable placeholder notice in `PaypalPayment.jsx`.)*
- **Admin & Seller Dashboard (`/admin`)**:
  - Overview metrics (`Dashboard`, `DashboardOverview`), product CRUD & image upload (`AdminProducts`, `AddProductForm`, `ImageUploadForm`), category management (`Category`, `AddCategoryForm`), order table & status updates (`Orders`, `OrderTable`, `UpdateOrderForm`), and seller management (`Sellers`, `SellerTable`, `AddSellerForm`).

---

## Project Structure

```text
ecom-frontend/src/
├── api/            # Axios instance configured with VITE_BACK_END_URL and credentials
├── assets/         # Slider banner images and static SVG assets
├── components/
│   ├── admin/      # Dashboard, products, categories, orders, sellers views & forms
│   ├── auth/       # LogIn & Register pages
│   ├── cart/       # Cart, CartEmpty, ItemContent, SetQuantity
│   ├── checkout/   # Checkout flow, addresses, OrderSummary, Stripe & PayPal views
│   ├── helper/     # MUI DataGrid column definitions (tableColumn.jsx)
│   ├── home/       # Home & HeroBanner
│   ├── products/   # Products & Filter
│   └── shared/     # Navbar, Sidebar, Modal, Loader, Spinners, Paginations, ProductCard, etc.
├── hooks/          # useProductFilter, useCategoryFilter, useOrderFilter
├── store/          # Redux store, action creators, and feature reducers
├── utils/          # Constants, price formatting, text truncation, nav configs
├── App.jsx         # Route definitions
└── main.jsx        # Redux Provider entry point
```

---

## Environment Variables

Create `ecom-frontend/.env` before running locally:

```env
VITE_BACK_END_URL=http://localhost:8080
VITE_FRONTEND_URL=http://localhost:5173
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
```

---

## Scripts

```bash
npm install      # Install dependencies
npm run dev      # Start Vite dev server (http://localhost:5173)
npm run build    # Build production bundle
npm run lint     # Run ESLint
npm run preview  # Preview production build locally
```
