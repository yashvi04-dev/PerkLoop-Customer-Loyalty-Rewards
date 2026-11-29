# Architecture
Core PHP and PDO run without framework installation. MySQL transactions protect points and code claims; custom CSS gives a distinct visual identity.
```mermaid
flowchart LR
 O[Factory owner] --> A[Admin PHP]
 A --> D[(MySQL)]
 A --> B[Secret inside box]
 B --> C[Customer]
 C --> P[PHP claim and wallet]
 P --> D
```
Customers 1:N ledger entries and 1:N redeemed codes. Unique code digest, password hash, points balance and redemption timestamp. Claim locks code row, credits balance and inserts ledger in one transaction. Reward uses conditional debit and ledger in one transaction. CSRF and prepared statements protect mutations.
