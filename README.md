# PerkLoop â€” Customer Loyalty Rewards System

### Unbox. Earn. Repeat.

PerkLoop is a modern customer loyalty rewards platform designed for factories that manufacture and sell physical products in boxes. It converts everyday purchases into reward opportunities through secure, single-use product codes.

## Project Objective

Develop a customer loyalty system that encourages repeat purchases while providing factory owners with tools to manage rewards, verify product codes and monitor suspicious activity.

## Key Features

### Customer Portal
- Customer registration and authentication.
- Product verification using unique codes.
- Digital points wallet.
- Bronze, Silver and Gold membership tiers.
- Interactive rewards marketplace.
- Reward redemption and activity history.
- Responsive and user-friendly interface.

### Factory Studio
- Business overview dashboard.
- Product catalogue management.
- Custom points for different products.
- Batch generation of up to 100 unique codes.
- Product code revocation.
- Reward creation and visibility management.
- Reward stock monitoring.
- Redemption and fulfilment tracking.
- Claim attempt monitoring.

## Purchase Verification and Fraud Prevention

Each physical product box contains a concealed, randomly generated code. Customers enter this code to claim their purchase points.

Security mechanisms include:

- Cryptographically generated product codes.
- Hashed product code storage.
- Single-use code verification.
- Database transactions and locking.
- Claim attempt rate limiting.
- Password hashing.
- PDO prepared statements.
- CSRF protection.
- Password-protected factory dashboard.
- Reward stock and points balance validation.

Possession of a concealed product code is treated as evidence of purchase. It does not independently verify a retail payment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Core PHP | Backend and business logic |
| MySQL | Persistent data storage |
| PDO | Secure database communication |
| HTML5 | Application structure |
| CSS3 | Responsive web application interface |
| JavaScript | Interactive user experience |
| Apache | Web server |
| Git and GitHub | Version control |

Core PHP was selected to minimise external dependencies and maintain compatibility with XAMPP and Ubuntu Apache environments.

## Database Structure

The application uses six database tables:

- customers
- products
- codes
- rewards
- ledger
- claim_attempts

Refer to ARCHITECTURE.md for detailed database relationships and workflows.

## Installation and Setup

### Prerequisites

- PHP 8 or later
- MySQL or compatible MariaDB
- Apache web server
- PHP PDO MySQL extension
- XAMPP for Windows local development

### Windows Setup

1. Clone or download this repository.
2. Place the project folder inside C:\xampp\htdocs\perkloop.
3. Start Apache and MySQL using XAMPP.
4. Open phpMyAdmin.
5. Import schema.sql to create the perkloop database.
6. Copy config.example.php to config.local.php.
7. Configure the database credentials and factory owner password.
8. Open http://localhost/perkloop/.

The schema is intended for a fresh installation. Do not import it over an existing production database.

### Ubuntu Setup

1. Ensure Apache, PHP, MySQL and PDO MySQL are available.
2. Place the project inside the configured Apache document root.
3. Import schema.sql using an authorised database account.
4. Create config.local.php from config.example.php.
5. Configure the database credentials and owner password.
6. Access the application through the configured server URL.

## Application URLs

- Customer Portal: http://localhost/perkloop/
- Factory Studio: http://localhost/perkloop/admin.php

## Customer Workflow

1. Register or sign in.
2. Purchase a participating physical product.
3. Locate the concealed code inside the product box.
4. Enter the code in PerkLoop.
5. Receive points after successful verification.
6. Explore available rewards.
7. Redeem points for an eligible reward.
8. Track reward activity.

## Factory Owner Workflow

1. Sign in to Factory Studio.
2. Create products and assign point values.
3. Generate unique product codes in batches.
4. Print and distribute codes inside product packaging.
5. Monitor successful and unsuccessful claims.
6. Create rewards and manage availability.
7. Review customer redemption requests.
8. Mark completed rewards as fulfilled.

## User Interface

PerkLoop uses a custom professional design featuring:

- Forest green and electric lime branding.
- Responsive dashboard navigation.
- Digital membership cards.
- Colourful reward illustrations.
- Membership progress indicators.
- Customer activity timelines.
- Database-driven business statistics.

## Repository Documentation

| File | Description |
|---|---|
| README.md | Project overview and setup instructions |
| ASSUMPTIONS.md | Requirement gaps and design decisions |
| AI_LOG.md | AI interactions, mistakes and corrections |
| ARCHITECTURE.md | Technology decisions, data model and diagrams |
| tests.md | Testing plan and documented results |
| .env.example | Placeholder configuration values |
| schema.sql | Database structure and initial data |
| config.example.php | PHP configuration template |

## Security and Configuration

Private configuration files must never be committed to GitHub. The repository provides placeholder values through .env.example and config.example.php.

The PHP application uses its local PHP configuration file for runtime credentials.

## Current Limitations

- The application supports a single factory.
- Product codes demonstrate possession rather than independently verified payment.
- Physical reward delivery is managed manually.
- Sample products and rewards are provided for demonstration.
- Production deployment requires additional infrastructure and security review.

## Testing

PHP syntax validation and manual application verification are documented in tests.md. Tests that have not been performed are explicitly identified.

## Deployment Status

The application runs locally using XAMPP. A public application deployment is not currently available.

The source code is intended for submission through a public GitHub repository.

## Academic Submission

Assignment 2 â€” Customer Loyalty Rewards System

Developed as an AI-assisted academic project with documented design decisions, iterative development, testing and version control.

---

**PerkLoop â€” Good things come in boxes.**
