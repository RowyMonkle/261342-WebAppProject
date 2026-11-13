# Stella — E-Commerce Web Application
*Built as part of the FFundamentals of Database Systems course (261342), Chiang Mai University.*

Stella is a full-stack e-commerce web application built with Laravel 12, developed as an academic hands-on project to simulate how a real online marketplace works, from product browsing through to order fulfillment and payment. The goal was to touch as many real-world backend concepts as possible in one codebase: role-based access, transactional stock management, a multi-step order flow, cloud image storage, and production deployment.

---

## Objective

Developed as a university project with the goal of building an e-commerce web application that goes beyond basic CRUD operations by considering practical business scenarios, such as concurrent stock updates, order cancellations, and different responsibilities between sellers and administrators. 
The project focuses on normalized relational database design, Laravel MVC architecture, multi-role access control through middleware, and order lifecycle management with controlled status transitions, alongside Cloudinary integration for image storage and Railway deployment with MySQL.

---

## Tech Stack

```
Browser
  ├── Blade (server-side templating)
  ├── Tailwind CSS v3  (utility-first styling + custom design tokens)
  └── Alpine.js        (lightweight reactivity)
       │
Laravel 12 (PHP 8.4)
  ├── Controllers, Models, Middleware, Breeze (auth scaffolding)
  └── Eloquent ORM — relationships, casts, DB::transaction
       │
Database
  ├── SQLite  (local)
  └── MySQL   (production via Railway)
       │
Cloud
  ├── Cloudinary  (image uploads)
  └── Railway     (hosting)
```

---

## User Roles

All users share a single `users` table with a `role` column (`customer`, `seller`, `admin`). There's no separate admins or sellers table — role promotion happens at runtime, enforced at the middleware layer.

**Customers** are the default. They can browse products, manage a cart, wishlist items, and place orders either from the cart or via a "Buy Now" shortcut. Stock is checked on add-to-cart and locked at the database level on checkout to prevent overselling:

```php
$products = Product::whereIn('product_id', $productIds)
    ->lockForUpdate()->get()->keyBy('product_id');
```

**Sellers** aren't registered directly — any customer can submit a seller application (shop name, description, contact, shipping address), which creates a `seller_forms` record in `pending` status. An admin approves it inside a transaction that updates both the form status and the user's role atomically. Once approved, sellers manage their own product listings under `/seller` and are responsible for advancing their orders through packing and delivery.

```php
return DB::transaction(function () use ($id) {
    $form->update(['status' => 'approved']);
    $form->user->update(['role' => 'seller']);
});
```

**Admins** have platform-wide access — user management (including role changes and creating new admins), product moderation, full order control, and the seller approval queue. The admin dashboard surfaces aggregate stats: total users, products, orders, and revenue summed from paid payments.

---

## Order Lifecycle

Orders follow a strict one-direction flow enforced at the application level:

```
Pending → Processing → Packing → Delivering → Complete
                                ↘ Cancelled  (up to Packing stage)
```

Stock is deducted on order creation and restored automatically on cancellation or payment failure. If a paid order is cancelled, the payment record flips to `refunded`. All of this runs inside a transaction. Seller-linked orders block admin from touching packing or delivery — that step belongs to the seller.

---

## Project Structure

```
app/
├── Http/Controllers/   AdminController, CartController, OrderController,
│                       PaymentController, SellerProductController, ...
├── Http/Middleware/    AdminMiddleware, SellerMiddleware
└── Models/             User, Product, Order, Cart, Payment, Wishlist, Tag, ...
database/migrations/    Incremental schema history (25 migrations)
resources/views/        admin/, seller/, products/, orders/, payments/,
                        carts/, wishlists/, profile/, auth/, layouts/, components/
routes/web.php          Grouped by role: public / auth / admin / seller
```

---

## Getting Started

**If you have PHP 8.4+ and Composer installed:**

Clone this project first then,

```bash
composer run setup   # install → .env → key:generate → migrate → npm install → build
composer run dev     # Laravel server + queue + log watcher + Vite, all at once
composer run test    # run PHPUnit test suite
```

**If you don't have PHP or Composer, use Docker (Laravel Sail):**

The project ships with a `compose.yaml` pre-configured via Laravel Sail, which spins up PHP and MySQL in containers. You only need [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed.

```bash
# Bootstrap vendor directory using a temporary PHP container (no local PHP needed)
docker run --rm -v "$(pwd):/app" -w /app composer:latest composer install --ignore-platform-reqs

# Copy env, then update DB settings to match Sail's MySQL container
cp .env.example .env
```

Update the database block in `.env` to point at Sail's MySQL service:

```dotenv
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=sail
DB_PASSWORD=password
```

```bash
# Start containers in background
./vendor/bin/sail up -d

# First-time setup inside the container
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
./vendor/bin/sail npm install
./vendor/bin/sail npm run build
```

The app will be available at `http://localhost`. To stop everything: `./vendor/bin/sail down`.

> **Windows (PowerShell):** replace `$(pwd)` in the docker run step with `${PWD}`, or run the whole thing inside WSL2 for the smoothest experience with Sail.

For production, set environment variables from `.env.railway` (MySQL via Railway) and add a `CLOUDINARY_URL` for image uploads.

---
