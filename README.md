# WTECH Eshop "3cko"

A full-stack e-commerce web application built as a school project using Laravel and PstgreSQL database. The project includes both customer and administrator sections with complete shopping workflow functionality, authentication, product management, filtering, searching, and cart persistence.

## Features

- Browse products by category
- Product sorting
- Product filtering
- Detailed product information
- Full-text product search

- Basket hadling (for authenticated and not authenticated users):
    - Add/remove products
    - Change product quantity
    - Shipping method selection
    - Payment method selection
    - Order completion by storing order information in the database
    - Basket is transfered from guest to user's account if the guest decides to log in or register to complete the order

- Authantication:
    - User registration
    - User login
    - User logout

- Administration:
    - Administrator login
    - Administrator logout
    - Create new products
    - Edit existing products
    - Delete products
    - Upload product photos (multiple photos per product support)

## Technologies Used

- Laravel
- PHP
- PostgreSQL
- Blade Templates
- HTML5
- CSS3
- JavaScript

## Authors

- [Ilia Poliak](https://github.com/IliaPoliak)
- [Matúš Béreš](https://github.com/Bcr134)

Course supervisor: [Eduard Kuric](https://github.com/kurice)

The full commit history is available at: https://github.com/IliaPoliak/WTECH-POLIAK-BERES

## Running instructions

Before running the project, make sure you have installed:

- PHP >= 8.x
- Composer
- PostgreSQL
- Node.js
- npm

**1. Clone the Repository**

```bash
git clone https://github.com/IliaPoliak/eshop-web-app
cd eshop-web-app
```

**2. Install PHP Dependencies**

```bash
composer install
```

**3. Install Frontend Dependencies**

```bash
npm install
```

**4. Configure Environment Variables**

Create `.env` file:

```bash
cp .env.example .env
```

Update database configuration inside `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=tricko
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

**5. Generate Application Key**

```bash
php artisan key:generate
```

**6. Run Database Migrations**

```bash
php artisan migrate
```

**7. Seed database**

```bash
php artisan db:seed
```

**8. Start Laravel Development Server**

```bash
php artisan serve
```

The application will be available at:

```text
http://127.0.0.1:8000
```

**9. Accessing the Admin Interface**

To manage products, you need to access the admin interface.

You can do this by logging in with the following credentials:

```text
email: admin@admin.sk
password: password
```

These credentials are stored in the database and can be changed. Additional administrator accounts can also be added.
