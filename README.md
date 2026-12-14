# 🧶 Craftique: Handmade Products Marketplace

A multi-vendor marketplace for handmade goods. Artisans list products, buyers browse, favorite, review and check out, and admins approve listings and manage orders. It is a rebuild of an earlier monolithic PHP app as a decoupled **Laravel 11 REST API** and a **React (Vite) single-page app**.

## Features

**Buyers**
- Browse and view products, each showing its artisan.
- Cart, checkout with **promo codes**, order confirmation, and a profile page.
- Leave reviews and toggle favorites on products.

**Sellers (artisans)**
- Own registration and login.
- Create, edit and delete their own products (a policy keeps them to their own listings).

**Admins**
- Dashboard with platform stats, orders, customers and settings screens.
- Update order status; **approve or reject** pending products before they go live.

**Platform**
- Three separate login types (admin, seller, buyer) using **Laravel Sanctum** tokens with role abilities (`role:admin`, `role:seller`, `role:buyer`).
- Soft-deleted products, so old order history is never broken.
- JSON responses through Laravel API Resources, versioned under `/api/v1`.

## Architecture

```
React + Vite + Tailwind  ──HTTP/JSON──►  Laravel 11 API (Sanctum)  ──►  SQLite / MySQL
   frontend/                                backend/
```

| Area | Details |
| --- | --- |
| API | Controllers for auth, seller auth, products, seller products, checkout, reviews, favorites, promo codes, admin |
| Models | `Admin`, `Seller`, `User`, `Product`, `Cart`, `CartItem`, `Order`, `OrderItem`, `Review`, `Favorite`, `PromoCode` |
| Database | Migrations and seeders create sample sellers, products and promo codes |
| Frontend | Pages for home, product detail, cart, checkout, login/register, profile, seller area and admin area; `AuthContext` and `CartContext` for state; `PrivateRoute` guards |

### Main endpoints (`/api/v1`)

| Method | Path | Access |
| --- | --- | --- |
| `POST` | `/register`, `/login`, `/seller/register`, `/seller/login` | public |
| `GET` | `/products`, `/products/{id}` | public |
| `POST` | `/checkout`, `/products/{id}/reviews`, `/products/{id}/favorite`, `/promo-codes/validate` | buyer |
| `GET` / `POST` / `PUT` / `DELETE` | `/seller/products…` | seller |
| `GET` / `PUT` | `/admin/stats`, `/admin/orders`, `/admin/products/pending`, `/admin/products/{id}/status` | admin |

## Tech stack

**Backend:** PHP 8.2+ · Laravel 11 · Laravel Sanctum · Eloquent · SQLite (MySQL supported)
**Frontend:** React · Vite · Tailwind CSS · Axios · Lucide icons

## Run it locally

**Requirements:** PHP 8.2+, Composer, Node.js 18+.

```bash
# API
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed     # creates the SQLite DB with sample data
php artisan serve                    # http://127.0.0.1:8000

# Frontend (second terminal)
cd frontend
npm install
npm run dev                          # http://localhost:5173
```

## Status

A working MVP with the full buyer, seller and admin flows above. Not deployed, and the backend has only Laravel's placeholder tests so far, so adding feature tests for checkout and the permission rules is the next step.

---

Built by [Laila Mohamed Fikry](https://my-portfolio-mm2c.vercel.app/)
