# DudukDulu: Dine-in food order website using Laravel Blade
 
DudukDulu is a dine-in food ordering web app. Customers browse the menu, add
items to their cart, and check out with their table number. Admins manage menus,
categories, and order statuses.
 
**Website link:** https://dudukdulu-laravel.vercel.app/  
**Repository link:** https://github.com/coeyr/dudukdulu-laravel.git
 
## Features
 
**Customer**
- Register / login and edit profile
- Browse the menu catalog
- Add menu items to the cart, change quantities, and remove items
- Check out with a table number and an optional note
- View orders
- Review a completed order
 
**Admin**
- Dashboard
- Manage menus (with image upload and availability toggle)
- Manage categories
- View orders, update their status, and cancel them
 
## Tech Stack
 
Laravel 13 · PHP 8.3+ · Blade · Tailwind CSS · Alpine.js · Vite
 
- **Local database:** SQLite (default in `.env.example`)
- **Production database:** PostgreSQL on Neon
- **Deployment:** Vercel, using `Dockerfile.vercel` (FrankenPHP, PHP 8.4)
 
## Running Locally
 
Requirements: PHP 8.3+, Composer, and Node.js.
 
```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve
# then open http://localhost:8000
```
 
## Deployment
 
1. Create a PostgreSQL database on Neon.
2. Import this repository into Vercel.
3. Set these environment variables:
 
| Name | Value |
|---|---|
| `APP_KEY` | output of `php artisan key:generate --show` |
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_URL` | your Vercel URL |
| `DB_CONNECTION` | `pgsql` |
| `DB_URL` | Neon connection string |
| `LOG_CHANNEL` | `stderr` |
 
4. Create the tables and sample data once, from your computer. Put `APP_KEY`,
   `DB_CONNECTION`, and `DB_URL` in `.env.production` (do not commit it), then run:
 
```bash
docker build -f Dockerfile.vercel -t food .
docker run --rm --env-file .env.production food php artisan migrate --seed --force
```
 
Note: images uploaded after deployment are not stored permanently on Vercel.
 
## Demo Accounts
 
| Role | Email | Password |
|---|---|---|
| Admin | admin@dudukdulu.test | password |
| Customer | customer@dudukdulu.test | password |
 
## Database
 
Main tables: `users`, `categories`, `menus`, `carts`, `orders`, `order_items`,
and `reviews`. Laravel also creates its own tables for sessions, cache, and queues.
 
## Structure
 
```
app/Http/Controllers/   request handling (Admin/ and Auth/ subfolders)
app/Http/Middleware/    AdminMiddleware
app/Models/             Eloquent models
database/               migrations and seeders
resources/views/        Blade views (admin, auth, customer, layouts, components)
routes/                 web.php, admin.php, auth.php
```
 
