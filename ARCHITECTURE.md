# ARCHITECTURE.md

## PerkLoop â€” Customer Loyalty Rewards System

## 1. Architecture Overview

PerkLoop is a database-driven, single-factory customer loyalty platform built using a three-layer architecture.

The application separates the user interface, server-side business logic and persistent data storage.

The system provides two distinct interfaces:

- Customer Portal â€” purchase verification, points wallet, membership progression and reward redemption.
- Factory Studio â€” product management, code generation, reward management, monitoring and fulfilment.

## 2. Technology Stack and Justification

| Technology | Purpose | Reason for Selection |
|---|---|---|
| Core PHP 8+ | Backend development | Compatible with XAMPP and Ubuntu Apache without framework dependencies |
| MySQL/MariaDB | Database | Supports transactions, unique constraints, foreign keys and row-level locking |
| PDO | Database communication | Supports prepared statements and transaction management |
| HTML5 | Page structure | Standard browser compatibility |
| CSS3 | Interface design | Enables responsive layouts and custom web application branding |
| JavaScript | Client-side interaction | Improves usability without requiring additional frameworks |
| Apache | Web server | Compatible with the college laboratory environment |
| Git | Version control | Records incremental development and corrections |
| GitHub | Repository hosting | Enables public access and academic evaluation |

Core PHP was selected instead of a larger framework to minimise installation complexity and make the implementation easier to understand during a live demonstration.

## 3. System Architecture Diagram

```mermaid
flowchart TD
    C[Customer Browser] --> I[Customer Portal - index.php]
    O[Factory Owner Browser] --> A[Factory Studio - admin.php]
    I --> S[Shared Services - common.php]
    A --> S
    S --> AUTH[Session Authentication and CSRF]
    S --> PDO[PDO Database Access]
    CFG[Local Configuration] --> S
    PDO --> D[(MySQL Database)]
    CSS[style.css] --> I
    CSS --> A
```

### Presentation Layer

The presentation layer consists of HTML, CSS and client-side interactions.

It provides responsive navigation, reward cards, membership indicators, forms, activity timelines and administrative dashboards.

### Application Layer

Core PHP handles authentication, product code generation, claim verification, points accounting, reward redemption and administrative operations.

### Data Layer

MySQL stores customer accounts, product information, code digests, rewards, ledger entries and claim attempts.

Database transactions protect operations that modify multiple related records.

## 4. Application File Structure

| File | Responsibility |
|---|---|
| index.php | Customer authentication, wallet, code claims and reward redemption |
| admin.php | Factory authentication, products, codes, rewards and monitoring |
| common.php | Shared configuration, sessions, database access and security helpers |
| style.css | Responsive visual design |
| schema.sql | Database structure and initial demonstration data |
| config.example.php | Configuration template |
| config.local.php | Private runtime configuration |
| .env.example | Placeholder environment configuration reference |

Private runtime configuration is excluded from version control.

## 5. Database Design

The application uses six relational database tables.

### customers

Stores customer account information and available points.

- Unique customer ID
- Unique email address
- Password hash
- Available points balance

### products

Stores factory product information.

- Product ID
- Product name
- Points awarded per product

### codes

Stores generated product code digests and their claim status.

- Code ID
- Unique code digest
- Product reference
- Assigned points
- Batch identifier
- Redeeming customer
- Redemption timestamp
- Revocation status

Original secret codes are not stored in plaintext.

### rewards

Stores the available reward catalogue.

- Reward ID
- Reward name
- Required points
- Available stock
- Active status

### ledger

Maintains customer points transaction history.

- Transaction ID
- Customer reference
- Positive or negative points adjustment
- Transaction description
- Creation timestamp
- Fulfilment timestamp

Positive entries represent earned points. Negative entries represent reward redemptions.

### claim_attempts

Records product verification attempts.

- Attempt ID
- Customer reference
- Attempt timestamp
- Outcome classification

This table supports rate limiting and monitoring.

## 6. Entity Relationship Diagram

```mermaid
erDiagram
    PRODUCTS ||--o{ CODES : identifies
    CUSTOMERS o|--o{ CODES : claims
    CUSTOMERS ||--o{ LEDGER : owns
    CUSTOMERS ||--o{ CLAIM_ATTEMPTS : makes

    CUSTOMERS {
        bigint id PK
        varchar email UK
        varchar password
        int points
    }

    PRODUCTS {
        int id PK
        varchar name
        int points
    }

    CODES {
        bigint id PK
        char digest UK
        int points
        int product_id FK
        varchar batch
        bigint redeemed_by FK
        datetime redeemed_at
        boolean revoked
    }

    REWARDS {
        int id PK
        varchar name
        int cost
        int stock
        boolean active
    }

    LEDGER {
        bigint id PK
        bigint customer_id FK
        int delta
        varchar description
        timestamp created_at
        datetime fulfilled_at
    }

    CLAIM_ATTEMPTS {
        bigint id PK
        bigint customer_id FK
        varchar outcome
        timestamp created_at
    }
```

An unclaimed code does not yet belong to a redeeming customer.

The rewards table does not have a direct foreign key relationship with ledger entries in the current schema. Reward redemption details are represented through ledger descriptions and points deductions.

## 7. Product Code Generation Workflow

```mermaid
flowchart TD
    A[Owner signs in] --> B[Select product]
    B --> C[Enter batch quantity]
    C --> D[Generate random secret codes]
    D --> E[Calculate code digests]
    E --> F[Store digests and assigned points]
    F --> G[Display original codes once]
    G --> H[Owner securely copies and prints codes]
    H --> I[Place codes inside sealed product boxes]
```

Each product code contains a randomly generated 24-character hexadecimal secret.

The point value is recorded at generation time to preserve consistency for previously issued codes.

## 8. Customer Claim Verification Workflow

```mermaid
flowchart TD
    A[Customer signs in] --> B[Enter product code]
    B --> C[Validate request and CSRF token]
    C --> D[Check rolling attempt limit]
    D --> E{Attempt allowed?}
    E -->|No| F[Reject request]
    E -->|Yes| G[Record attempt]
    G --> H[Begin claim transaction]
    H --> I[Find and lock matching code digest]
    I --> J{Valid unused and not revoked?}
    J -->|No| K[Reject and record outcome]
    J -->|Yes| L[Mark code as claimed]
    L --> M[Credit customer points]
    M --> N[Insert ledger entry]
    N --> O[Commit transaction]
    O --> P[Display updated wallet]
```

The rate-limit operation first locks the customer row, checks recent attempts, records the new attempt and commits.

A separate claim transaction locks the matching code and verifies its availability before awarding points.

If the claim transaction fails, its changes are rolled back while the recorded attempt is retained.

## 9. Reward Redemption Workflow

```mermaid
flowchart TD
    A[Customer selects reward] --> B[Begin transaction]
    B --> C[Lock selected active reward]
    C --> D{Reward in stock?}
    D -->|No| E[Reject request]
    D -->|Yes| F{Sufficient points?}
    F -->|No| G[Reject request]
    F -->|Yes| H[Debit customer points]
    H --> I[Decrease reward stock]
    I --> J[Insert negative ledger entry]
    J --> K[Commit transaction]
    K --> L[Owner reviews request]
    L --> M[Manual reward delivery]
    M --> N[Owner marks fulfilled]
```

Reward redemption uses stock validation and a conditional points deduction to prevent overspending.

The points deduction, stock update and ledger entry are performed within one transaction.

## 10. Membership Architecture

Membership levels are calculated using lifetime earned points rather than the available wallet balance.

| Tier | Lifetime earned points |
|---|---:|
| Bronze | 0â€“499 |
| Silver | 500â€“1499 |
| Gold | 1500 and above |

This allows customers to spend points without losing their membership status.

Membership tiers are recognition indicators rather than separate financial balances.

## 11. Security Architecture

| Security mechanism | Purpose |
|---|---|
| Password hashing | Protect customer passwords |
| Random product codes | Reduce predictability |
| Code digest storage | Avoid storing original secret codes |
| Unique database constraints | Prevent duplicate code records |
| Row-level locking | Protect against competing code claims |
| Database transactions | Maintain consistency |
| Conditional points deduction | Prevent overspending |
| Prepared statements | Reduce SQL injection risk |
| CSRF tokens | Protect state-changing requests |
| Session authentication | Restrict customer and owner operations |
| HTML escaping | Reduce HTML injection risks |
| Claim attempt limits | Reduce repeated guessing |
| Code revocation | Invalidate compromised unused codes |

These mechanisms are implemented design controls. Their presence does not imply that every security scenario has been independently tested.

## 12. Factory Owner Monitoring

Factory Studio provides database-driven monitoring of:

- Registered customers
- Generated and claimed product codes
- Points activity
- Available rewards
- Reward redemption requests
- Fulfilment status
- Classified claim attempt outcomes

Claim outcomes are monitoring indicators, not definitive proof of fraudulent activity.

The owner can revoke unused product codes, manage reward visibility and mark completed reward requests as fulfilled.

## 13. Architectural Trade-offs

| Decision | Trade-off |
|---|---|
| Core PHP without a framework | Easier setup but more manual application organisation |
| Single-factory architecture | Simpler implementation but no multi-tenant support |
| Concealed product codes | Convenient verification but not independent payment proof |
| Hashed code storage | Better secret protection but original codes cannot be retrieved |
| Manual reward fulfilment | No external dependencies but requires owner involvement |
| Ledger-based reward history | Simple accounting but limited reward-specific reporting |
| Per-account rate limiting | Reduces guessing but does not prevent multi-account abuse |

## 14. Deployment Architecture

The application runs through Apache with PHP and MySQL.

During local development, XAMPP provides these services on Windows.

The same source code is intended to run in a configured Ubuntu Apache environment with appropriate PHP extensions and database credentials.

No frontend build process is required.

Production deployment would require HTTPS, restricted database permissions, stronger administrative authentication, backups and additional security testing.

## 15. Future Improvements

- Email verification and password recovery
- Multi-factor authentication
- Automated fraud alerts
- Retailer purchase verification
- Shipping and voucher integrations
- Dedicated reward redemption records
- Advanced reporting and exports
- Account deletion and retention policies
- Automated concurrency and security testing

## Conclusion

PerkLoop combines a customer-friendly loyalty experience with practical factory management functionality.

The architecture prioritises transaction consistency, single-use product verification, transparent points accounting, portability and understandable implementation.

The current system is an academic modern prototype rather than a fully production-ready commercial service.
