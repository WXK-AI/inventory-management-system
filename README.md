# Inventory Management System

A simple PHP and MySQL web application for tracking items, stock, purchases, sales, vendors and customers in a small shop.

![Item details](screenshots/item.PNG)

## Features

- **Login** with username and password, plus registration and password reset pages (`login.php`).
- **Items**: add, update and delete items (item number, name, status, description, discount, unit price, stock). Each item can have an image (JPG, JPEG, PNG or GIF), stored under `data/item_images/<item number>/`.
- **Purchases**: record purchases from a vendor. Adding a purchase increases the item's stock; editing one adjusts the stock of the affected items.
- **Sales**: record sales to a customer. A new sale is refused if there is not enough stock; adding or editing a sale adjusts the item's stock.
- **Vendors and customers**: add, update and delete contact records (name, email, phone numbers, address, city, district, status).
- **Search**: searchable, sortable tables (DataTables) for items, customers, sales, purchases and vendors. Hovering over an item name shows a popover with its image, price, discount and stock.
- **Reports**: report tables for every entity, date-range reports for sales and purchases with totals, and export to clipboard, CSV, Excel, PDF or print.
- Type-ahead suggestions for item numbers, item names and record IDs while filling in forms.

## Screenshots

| Sale | Search |
| --- | --- |
| ![Sale details](screenshots/sale.PNG) | ![Search](screenshots/search.PNG) |

| Customer | Vendor |
| --- | --- |
| ![Customer details](screenshots/customer.PNG) | ![Vendor details](screenshots/vendor.PNG) |

## Requirements

- PHP 7.0 or later with the PDO MySQL extension (`pdo_mysql`). The bundled SQL dump was exported from PHP 7.0 and MariaDB 10.1. The code also runs on PHP 8.1 and later, but it uses `FILTER_SANITIZE_STRING`, which is deprecated there and raises deprecation notices.
- MySQL or MariaDB.
- A web server that runs PHP, such as Apache (for example through XAMPP or a LAMP stack).
- A modern browser with JavaScript enabled. All front-end libraries are bundled in `vendor/`, so no CDN access is needed.

## Installation

1. Copy or clone the project into your web server's document root. The default configuration assumes it is served at `http://localhost/inventory/`:

   ```bash
   git clone https://github.com/WXK-AI/inventory-management-system.git /path/to/htdocs/inventory
   ```

2. Create the database and a database user. The default configuration expects a database named `shop_inventory` and a user named `inventoryUser`:

   ```sql
   CREATE DATABASE shop_inventory;
   CREATE USER 'inventoryUser'@'localhost' IDENTIFIED BY 'choose-a-strong-password';
   GRANT ALL PRIVILEGES ON shop_inventory.* TO 'inventoryUser'@'localhost';
   FLUSH PRIVILEGES;
   ```

3. Import the schema and sample data:

   ```bash
   mysql -u inventoryUser -p shop_inventory < inc/config/shop_inventory.sql
   ```

4. Edit [`inc/config/constants.php`](inc/config/constants.php) to match your environment (see [Configuration](#configuration)).

5. Make sure the web server user can write to `data/item_images/`, because item folders and uploaded images are created there.

## Usage

1. Open `login.php` in your browser, for example `http://localhost/inventory/login.php`.
2. Sign in with the demo account from the sample data: username `guest`, password `1234`.
3. Use the tabs on the left (Item, Purchase, Vendor, Sale, Customer, Search, Reports) to manage records.

To create your own account, use **Register** on the login page. Change or remove the demo account before using the application anywhere other than your own machine.

## Configuration

All settings are PHP constants in [`inc/config/constants.php`](inc/config/constants.php):

| Constant | Default | Purpose |
| --- | --- | --- |
| `ROOT_URL` | `http://localhost/inventory/` | Link target of the "Inventory System" brand in the navigation bar. |
| `DSN` | `mysql:host=localhost;dbname=shop_inventory` | PDO data source name used to connect to the database. Change the host and database name here. |
| `DB_USER` | `inventoryUser` | Database user name. |
| `DB_PASSWORD` | `password` | Database password. Set it to the password you chose in step 2. |
| `DB_HOST`, `DB_NAME` | `localhost`, `shop_inventory` | Defined but not used; the connection reads only `DSN`. |

## Project structure

```text
.
├── index.php                 Main application page (requires login)
├── login.php                 Login, registration and password reset pages
├── assets/
│   ├── css/shop-styles.css   Custom styles
│   └── js/                   scripts.js (application logic), login.js (login forms)
├── data/item_images/         Uploaded item images, one folder per item number
├── inc/
│   ├── config/
│   │   ├── constants.php     Site URL and database settings
│   │   ├── db.php            PDO connection
│   │   └── shop_inventory.sql  Database schema and sample data
│   └── ...                   Shared header, footer, navigation and select-list partials
├── model/                    PHP endpoints called over AJAX, grouped by entity:
│                             customer, image, item, login, purchase, sale, vendor
├── screenshots/              Screenshots used in this README
└── vendor/                   Bundled front-end libraries
```

## Security notice

This is a learning and demonstration project and is not ready to be exposed to the internet as it is:

- Only `index.php` checks that a user is logged in. The PHP scripts under `model/` can be called directly without a session.
- The password reset page lets anyone set a new password for any existing username.
- Passwords are stored as unsalted MD5 hashes.
- The sample data includes a default `guest` account, and the database password in `constants.php` is a placeholder.

Run it only on a trusted local machine or network, or fix these issues first.

## Built with

- PHP with PDO
- MySQL / MariaDB
- [Bootstrap 4.0.0](https://getbootstrap.com/) with a Cerulean theme
- [jQuery 3.6.4](https://jquery.com/)
- [DataTables 1.10.16](https://datatables.net/) with the Buttons extension, JSZip and pdfmake for exports
- [Chosen 1.8.2](https://github.com/harvesthq/chosen) for select boxes
- [bootstrap-datepicker 1.6.4](https://github.com/eternicode/bootstrap-datepicker)
- [Bootbox 4.4.0](http://bootboxjs.com/) for dialogs

## License

Released under the MIT License. See [LICENSE.md](LICENSE.md).

## Acknowledgments

Originally created by KryptonB. Inspired by many similar projects online.
