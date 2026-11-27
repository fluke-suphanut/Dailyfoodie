# Dailyfoodie

![Banner: a shopping cart full of tomatoes, bread, eggs and an apple, with a blank price tag](docs/banner.png)

A small PHP and MySQL shop app with user login, product management, a session cart and checkout.

Portfolio: https://suphanut.pages.dev

## What it does

- Register and log in with a username and password. Passwords are stored as MD5 hashes.
- Manage products on the home page: create, edit and delete products with a name, price, detail and image.
- Upload product images to `upload_image/`. Products without an image show a placeholder.
- Browse the product list and search products by name.
- Add products to a cart that lives in the PHP session. Change quantities or remove items.
- Check out with full name, phone and email. The app saves the order and its lines to the database and empties the cart.

## Tech stack

- PHP with the `mysqli` extension
- MySQL or MariaDB
- Bootstrap 5.3.3 and Font Awesome Free 6.6.0, both stored in `assets/`

## How to run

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

## Example

1. Register as `demo_user` with the email `demo@example.com`.
2. On the home page, create a product named "Pad Thai" with the price `60` and an image.
3. Open Product List, search for "pad", and select Cart.
4. In the cart, set the quantity to `2` and select Update Cart. The total shows 120.00.
5. Select Checkout Order, enter a name, phone and email, and continue. The success page shows "Checkout order success!!!".

## Limits

- This is a learning-level prototype, not a production app.
- Many SQL queries (products, cart, checkout) put request values straight into the SQL string, so the app is open to SQL injection.
- MD5 is not a safe way to store passwords.
- Only the home page checks for a logged-in user. The product list, cart and checkout pages do not.
- The upload code does not check the file type or size on the server.
- Database settings and the base URL are hard-coded in `config.php`.
- The repo has no database schema, no tests and no deployment config.
- Some UI messages are in Thai and some are in English.

## Licence

This repository has no licence file, so default copyright applies. Bootstrap is MIT-licensed (see the header of `assets/css/bootstrap.min.css`). Font Awesome Free has its licence in `assets/fontawesome/LICENSE.txt`. The sample photos in `upload_image/` have no credits or licence information in the repo.
