# Barnastore

A Laravel e-commerce storefront for **Barnastore** — a shop selling clothes and shoes.

## Features

- Home page with category browsing and featured products
- **Clothes** and **Shoes** categories
- Product detail pages with pricing and stock
- SQLite database with sample seed data
- Clean, responsive storefront UI

## Requirements

- PHP 8.2+ with extensions: `curl`, `fileinfo`, `mbstring`, `openssl`, `pdo_sqlite`, `sqlite3`, `zip`
- [Composer](https://getcomposer.org/)

## Setup

```bash
cd C:\Users\UGEAFI\Projects\barnastore

# Install dependencies (already done if cloned fresh)
composer install

# Copy environment file if needed
copy .env.example .env
php artisan key:generate

# Create SQLite database and migrate
type nul > database\database.sqlite
php artisan migrate --seed
```

## Run the development server

```bash
php artisan serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

## Routes

| URL | Description |
|-----|-------------|
| `/` | Barnastore home page |
| `/category/clothes` | Clothes category |
| `/category/shoes` | Shoes category |
| `/product/{slug}` | Product detail page |

## Sample Products

**Clothes:** Classic Cotton T-Shirt, Denim Jacket, Wool Sweater

**Shoes:** Running Sneakers, Leather Boots, Canvas Slip-Ons

## Project Structure

```
app/
  Http/Controllers/ShopController.php
  Models/Category.php, Product.php
database/
  migrations/   # categories & products tables
  seeders/      # CategorySeeder, ProductSeeder
resources/views/
  layouts/app.blade.php
  shop/index.blade.php, category.blade.php, product.blade.php
```

## License

MIT
