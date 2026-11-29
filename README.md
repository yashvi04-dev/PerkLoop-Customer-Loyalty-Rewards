# perkloop
Factory-issued secret product codes, customer accounts, points wallet, one-time claims, gift requests and owner monitoring.

Core PHP 8+, MySQL/MariaDB, PDO, custom CSS and vanilla JavaScript. No build step.

## Setup
1. Copy this folder into `C:/xampp/htdocs/perkloop` or your Ubuntu domain document root.
2. Start Apache and MySQL (on Ubuntu use the existing services). Import `schema.sql` in phpMyAdmin. If database creation is restricted, select your assigned database and import without the CREATE DATABASE and USE lines.
3. Copy `config.example.php` to `config.local.php`; set database credentials and a strong admin password. Do not commit this file.
4. Open `http://localhost/perkloop/` (or your assigned domain).
5. Use HTTPS outside localhost. PHP requires pdo_mysql and fileinfo.

No deployed URL yet. See tests.md for verification status.

Open admin.php to issue a code, then register a customer and claim it on index.php.
