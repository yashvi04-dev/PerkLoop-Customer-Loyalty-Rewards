# PerkLoop — Unbox. Earn. Repeat.
A factory loyalty system for boxed physical products. Customers register, claim concealed single-use product codes, earn points and redeem catalogue rewards. The owner issues and revokes codes, monitors balances and activity, and marks reward requests fulfilled.

## Stack
Core PHP 8+, MySQL/MariaDB (PDO MySQL), HTML, custom CSS, Apache. No build tools.

## Setup and run
1. Extract the `perkloop` folder into `C:/xampp/htdocs/` or the assigned Ubuntu Apache document root.
2. Start Apache and MySQL. Import `schema.sql` in phpMyAdmin into a fresh database. If database creation is restricted, select the assigned database and remove the CREATE DATABASE and USE statements before import.
3. Copy `config.example.php` to `config.local.php`. Set database host, name, username, password and a strong owner password. Never commit local configuration. `.env.example` documents placeholders; PHP reads the local PHP configuration instead.
4. Open http://localhost/perkloop/ and http://localhost/perkloop/admin.php. Use the assigned domain on Ubuntu. HTTPS required outside localhost.
5. Sign in as owner, generate a batch for Everyday essentials and copy it (shown once). Register a customer, claim the code, attempt reuse, request the 100-point Eco tote and mark it fulfilled in the owner dashboard.

## Documentation
- [Assumptions](ASSUMPTIONS.md)
- [AI interaction log](AI_LOG.md)
- [Architecture and diagrams](ARCHITECTURE.md)
- [Tests and results](tests.md)

Deployment: no public deployed URL available. Local integration testing is pending; see tests.md.

## SaaS edition
Customer wallet, lifetime Bronze/Silver/Gold tiers, reward stock and activity timeline. Factory studio supports product creation, batches of up to 100 codes, reward creation and visibility, outcome monitoring, revocation and fulfilment. Sample products and rewards are seeded; all metrics start from actual database records. Fresh installation only; do not import over an existing database.
