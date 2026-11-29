# Architecture — PerkLoop
Core PHP 8+ fits the lab Apache environment without framework dependencies. MySQL/MariaDB provides transactions, unique keys and foreign keys. PDO prepared statements separate SQL from input. HTML and custom CSS provide a responsive interface without a build step.

```mermaid
flowchart TD
 C[Customer browser] --> I[index.php]
 O[Factory owner] --> A[admin.php]
 I --> S[common.php: sessions, CSRF, PDO]
 A --> S
 S --> D[(MySQL)]
```

## Data model
```mermaid
erDiagram
 PRODUCTS ||--o{ CODES : identifies
 CUSTOMERS ||--o{ CODES : claims
 CUSTOMERS ||--o{ LEDGER : owns
 CUSTOMERS ||--o{ CLAIM_ATTEMPTS : makes
 CUSTOMERS {
 bigint id PK
 varchar email UK
 varchar password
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
 LEDGER {
 bigint id PK
 bigint customer_id FK
 int delta
 varchar description
 timestamp created_at
 datetime fulfilled_at
 }
 PRODUCTS {
 int id PK
 varchar name
 int points
 }
 REWARDS {
 int id PK
 varchar name
 int cost
 int stock
 boolean active
 }
 CLAIM_ATTEMPTS {
 varchar outcome
 bigint id PK
 bigint customer_id FK
 timestamp created_at
 }
```

## Claim and reward flow
Authenticated claim first locks the customer row in a short transaction, checks the rolling attempt count, records the attempt and commits. A separate transaction locks the matching code by digest, checks unused and not revoked, marks it claimed, increments points and writes a ledger credit. Failure rolls back the claim transaction but retains the attempt. Reward requests lock the selected active reward, check stock, conditionally debit its cost, decrement stock and insert a negative ledger entry in one transaction. Owner can mark negative entries fulfilled and revoke unused codes. Password hashes, CSRF tokens and HTML escaping protect common request paths. No plaintext product code is stored in the database. Deadlocks may cause a request to fail safely; retry manually.
