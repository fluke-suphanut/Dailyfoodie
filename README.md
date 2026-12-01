# Dailyfoodie

> A small PHP and MySQL shop app with user login, product management, a session cart and checkout, built as a learning-level prototype.

## Overview

Dailyfoodie is a set of plain PHP pages that talk to a MySQL database through `mysqli`.
A user registers, logs in, manages products, adds products to a cart and checks out.
The cart lives in the PHP session. Orders are saved to the database.

## Objectives

This is a learning-level prototype, not a production app. It shows a full shop flow in plain PHP without a framework: login, product CRUD, cart and checkout.

## Key Features

- Register and log in with a username and password. Passwords are stored as MD5 hashes.
- Manage products on the home page: create, edit and delete products with a name, price, detail and image.
- Upload product images to `upload_image/`. Products without an image show a placeholder.
- Browse the product list and search products by name.
- Add products to a cart that lives in the PHP session. Change quantities or remove items.
- Check out with full name, phone and email. The app saves the order and its lines to the database and empties the cart.

## Architecture

Each page is a PHP file that includes `config.php` for the database connection and `$base_url`. There is no framework and no router.

| Layer | Files |
| --- | --- |
| Account | `register.php` → `register_db.php`, `login.php` → `login_db.php` |
| Products | `index.php` (form and table) → `product-form.php` (create, update), `product-delete.php` |
| Catalogue | `product-list.php` (list and search) |
| Cart (PHP session) | `cart-add.php`, `cart.php`, `cart-update.php`, `cart-delete.php` |
| Checkout | `checkout.php` → `checkout-form.php` → `checkout-success.php` |
| Shared | `config.php`, `include/menu.php`, `style.css` |
| Data | MySQL tables `user`, `products`, `orders`, `order_details` |

## System Workflow

A user moves through the pages in this order:

```text
register.php -> register_db.php (insert user) -> login.php -> login_db.php (check MD5 hash)
  -> index.php (manage products) -> product-list.php (search)
  -> cart-add.php (session cart +1) -> cart.php -> cart-update.php / cart-delete.php
  -> checkout.php -> checkout-form.php (insert orders + order_details, clear cart)
  -> checkout-success.php
```

## Tech Stack

- PHP with the `mysqli` extension
- MySQL or MariaDB
- Bootstrap 5.3.3 and Font Awesome Free 6.6.0, both stored in `assets/`

## Quick Start

You need a local PHP and MySQL server, for example XAMPP or MAMP. The repo has no environment variables. Database settings are in `config.php`.

1. Copy the repo into your web server's document root as a folder named `shoppingcart`. The app builds its links from `$base_url` in `config.php`, which points to `http://localhost/shoppingcart`.

2. Create a MySQL database named `shoppingcart`. The repo has no schema file. The code reads and writes these tables and columns:

   ```text
   user          (username, email, password)
   products      (id, product_name, price, profile_image, detail)
   orders        (id, order_date, fullname, email, tel, grand_total)
   order_details (order_id, product_id, product_name, price, quantity, total)
   ```

3. Set your database host, user, password and name in `config.php`.

4. Make `upload_image/` writable by the web server.

5. Open http://localhost/shoppingcart/register.php, create an account, then log in.

## Configuration

All settings are PHP variables in `config.php`. There are no environment variables.

| Variable | Purpose |
| --- | --- |
| `$base_url` | Base URL for every link and asset. Default `http://localhost/shoppingcart`. |
| `$db_host` | MySQL host. |
| `$db_user` | MySQL user. |
| `$db_pass` | MySQL password. |
| `$db_name` | Database name. Default `shoppingcart`. |

## Usage

1. Register as `demo_user` with the email `demo@example.com`.
2. On the home page, create a product named "Pad Thai" with the price `60` and an image.
3. Open Product List, search for "pad", and select Cart.
4. In the cart, set the quantity to `2` and select Update Cart. The total shows 120.00.
5. Select Checkout Order, enter a name, phone and email, and continue. The success page shows "Checkout order success!!!".

## Project Structure

| Path | Purpose |
| --- | --- |
| `config.php` | Base URL and database connection. |
| `register.php`, `register_db.php` | Sign-up form and handler. |
| `login.php`, `login_db.php` | Login form and handler. |
| `index.php` | Home page: product form, product table and logout. |
| `product-form.php`, `product-delete.php` | Save and delete a product. |
| `product-list.php` | Product cards and name search. |
| `cart*.php` | Show, add to, update and delete from the session cart. |
| `checkout.php`, `checkout-form.php`, `checkout-success.php` | Checkout form, order insert and result page. |
| `include/menu.php` | Top menu with Home, Product List, Cart count and Logout. |
| `errors.php` | Error list block included by `register.php`. |
| `style.css` | Styles for the login and register pages. |
| `assets/` | Bootstrap, Font Awesome Free and the `no-image.png` placeholder. |
| `upload_image/` | Uploaded product images, with six sample photos. |
| `docs/` | Image assets for the repository. |

## Testing & Evaluation

The repo has no tests. Check the app by hand with the steps in Usage.

## Deployment

The repo has no deployment config. The app runs on a local PHP and MySQL server only.

## Monitoring & Observability

The app has no logging and no health check. Database errors stop the page with `die()` messages such as `connection failed`, `query failed` and `Query failed: <MySQL error>`.

## Security

- Passwords are stored as MD5 hashes. MD5 is not a safe way to store passwords.
- Login and register escape input with `mysqli_real_escape_string`. Many other SQL queries (products, cart, checkout) put request values straight into the SQL string, so the app is open to SQL injection.
- Only the home page checks for a logged-in user. The product list, cart and checkout pages do not.
- The upload code does not check the file type or size on the server.
- Database settings are hard-coded in `config.php`, not read from the environment.

## Troubleshooting

- The page shows `connection failed`: the database settings in `config.php` are wrong or MySQL is not running.
- The page shows `query failed` or `Query failed: ...`: a table or column is missing. Create the tables listed in Quick Start.
- Links, CSS or images do not load: the folder name or host does not match `$base_url` in `config.php`.
- An uploaded image does not appear: make `upload_image/` writable by the web server.
- Login shows "Wrong Username or Password!": check the username, or register first.

## Known Limitations

- This is a learning-level prototype, not a production app.
- Many SQL queries (products, cart, checkout) put request values straight into the SQL string, so the app is open to SQL injection.
- MD5 is not a safe way to store passwords.
- Only the home page checks for a logged-in user. The product list, cart and checkout pages do not.
- The upload code does not check the file type or size on the server.
- Database settings and the base URL are hard-coded in `config.php`.
- The repo has no database schema, no tests and no deployment config.
- Some UI messages are in Thai and some are in English.

## Contributing

This is a personal project. Open an issue to report a bug or suggest a change.

## Documentation

This README is the only documentation.

Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies. Bootstrap is MIT-licensed (see the header of `assets/css/bootstrap.min.css`). Font Awesome Free has its licence in `assets/fontawesome/LICENSE.txt`. The sample photos in `upload_image/` have no credits or licence information in the repo.

Maintained by fluke-suphanut.
