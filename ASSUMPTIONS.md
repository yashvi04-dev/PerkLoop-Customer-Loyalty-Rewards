# ASSUMPTIONS.md

## PerkLoop â€” Customer Loyalty Rewards System

The client provided a broad requirement for a customer loyalty system for physical products sold in boxes. Several business rules, technical requirements and operational processes were unspecified.

The following assumptions were made to convert the client's requirements into a practical application.

## 1. Proof of Purchase

**Gap:** The client did not specify how customers should prove that they purchased a product.

**Decision:** Each sealed product box contains a randomly generated 24-character hexadecimal secret code.

**Reason:** Concealing the code inside the packaging reduces unauthorised access before purchase and eliminates the need for retailer integration or receipt scanning.

**Limitation:** Possession of a valid code is treated as evidence of purchase, not independent proof of payment. Stolen or copied codes may still be claimed first.

## 2. Customer Identity

**Gap:** Customer identification and authentication requirements were unspecified.

**Decision:** Customers register using a unique email address and password. Passwords are stored as hashes.

**Reason:** Account-based identification allows customers to retain points and reward history across sessions.

**Limitation:** Email verification and password recovery are not implemented to avoid external email service dependencies.

## 3. Product Catalogue

**Gap:** The client did not specify product categories or whether different products should offer different rewards.

**Decision:** The factory owner can create multiple products and assign individual point values between 1 and 1000.

**Reason:** Different products may have different prices, profit margins and promotional priorities.

Products are append-only in the current implementation.

## 4. Product Code Generation

**Gap:** The method and quantity of product code generation were unspecified.

**Decision:** The owner can generate between 1 and 100 cryptographically random codes per batch.

**Reason:** Batch generation supports factory packaging operations while keeping the prototype manageable.

## 5. Product Code Storage

**Gap:** The client did not specify how secret codes should be stored.

**Decision:** Only code digests are stored in the database. Original codes are displayed once during generation.

**Reason:** This reduces the risk of unused codes being exposed through database access.

The owner is responsible for securely copying and printing the generated codes.

## 6. Code Reuse Prevention

**Gap:** The client required fraud prevention but did not define how repeated claims should be handled.

**Decision:** Each product code can be successfully claimed only once. Database transactions and row-level locking protect the claim operation.

**Reason:** This prevents the same code from awarding points repeatedly, including during competing claim requests.

## 7. Code Revocation

**Gap:** No process was specified for damaged packaging, printing errors or compromised codes.

**Decision:** The owner can revoke unclaimed codes.

**Reason:** Revocation allows compromised or incorrectly distributed codes to be invalidated before they are redeemed.

## 8. Fraud Prevention and Rate Limiting

**Gap:** No specific fraud detection policy was provided.

**Decision:** Customers are limited to ten claim attempts per account within a rolling ten-minute period, including successful attempts.

**Reason:** Rate limiting reduces automated guessing and repeated invalid submissions.

**Limitation:** Customers can create additional accounts. The mechanism is not a comprehensive production anti-abuse system.

## 9. Points Allocation

**Gap:** The client did not define the points calculation policy.

**Decision:** The factory owner determines the points awarded for each product. The point value is recorded when its code is generated.

**Reason:** Recording the value at generation time keeps previously issued product codes consistent.

## 10. Points Validity and Restrictions

**Gap:** No rules were provided regarding expiry, transfers, refunds or cash conversion.

**Decision:** Points do not expire and cannot be transferred, refunded or converted into cash.

**Reason:** These restrictions simplify accounting and reduce opportunities for misuse.

## 11. Membership Tiers

**Gap:** The client did not specify additional loyalty incentives.

**Decision:** Membership levels are determined by lifetime earned points.

| Membership | Lifetime earned points |
|---|---:|
| Bronze | 0â€“499 |
| Silver | 500â€“1499 |
| Gold | 1500 and above |

**Reason:** Membership progression encourages repeat purchases and makes the customer experience more engaging.

Spending points does not reduce the membership level. Tiers provide recognition only and do not automatically award additional benefits.

## 12. Reward Catalogue

**Gap:** Reward types, prices and availability were unspecified.

**Decision:** The owner can create rewards with individual point costs and finite stock quantities.

**Reason:** A configurable catalogue allows different rewards while finite stock prevents unlimited redemption requests.

Sample rewards are provided for demonstration.

## 13. Reward Redemption

**Gap:** The client did not define how customers should spend points.

**Decision:** Customers can redeem rewards only when they have sufficient points and the reward is available in stock. A conditional debit protects against overspending.

**Reason:** Balance and stock validation maintain consistency and prevent invalid reward requests.

## 14. Reward Fulfilment

**Gap:** No shipping or reward delivery process was specified.

**Decision:** The factory owner manually contacts customers using their registered email address and marks completed requests as fulfilled.

**Reason:** Manual fulfilment avoids dependencies on shipping providers, payment gateways and external voucher services.

The application does not collect shipping addresses or automatically deliver rewards.

## 15. Catalogue Management Restrictions

**Gap:** The client did not specify whether existing products and rewards could be modified or deleted.

**Decision:** Products are append-only. Rewards can be created and hidden but cannot be edited or permanently deleted through the current interface.

**Reason:** These restrictions preserve historical records and reduce inconsistencies in existing codes and transactions.

Automated stock replenishment is not implemented.

## 16. Factory Owner Authentication

**Gap:** Administrative roles and access permissions were unspecified.

**Decision:** A single factory owner account is represented by a locally configured password and session-based authentication.

**Reason:** The client describes one factory owner, so a complex role-based permission system is unnecessary for this prototype.

CSRF protection is included. Production login throttling and multi-factor authentication are not implemented.

## 17. Business Monitoring

**Gap:** The client requested monitoring but did not specify dashboard metrics.

**Decision:** Factory Studio displays database-driven totals, the latest 100 ledger entries, the latest 100 codes and claim attempt outcomes.

Attempt outcomes include:

- Success
- Duplicate
- Invalid
- Pending
- Error

**Reason:** These indicators provide a practical overview of customer activity, code usage and potential misuse.

## 18. Fraud Monitoring Limitations

**Gap:** No automated fraud investigation or notification process was requested.

**Decision:** Claim outcomes are treated as monitoring signals rather than definitive evidence of fraud.

**Reason:** An invalid or duplicate submission may result from an innocent customer mistake.

Blocked attempts are not stored, and interrupted requests may remain pending. Automated fraud alerts are outside the current scope.

## 19. User Experience and Visual Design

**Gap:** The client did not specify branding, visual style or interface requirements.

**Decision:** PerkLoop uses a modern professional interface with forest green and electric lime branding, colourful reward illustrations, digital membership cards, progress indicators and responsive navigation.

The customer portal and Factory Studio have distinct layouts.

**Reason:** An engaging customer experience encourages participation, while a structured administrative dashboard makes business operations easier to understand.

## 20. Data Retention and Privacy

**Gap:** No data retention or account deletion policy was provided.

**Decision:** Customer, code and transaction records are retained indefinitely in the prototype for audit purposes.

**Reason:** Historical records support reward tracking and investigation of disputed claims.

A production system would require a defined retention policy and account deletion process.

## 21. Technology and Deployment

**Gap:** The client did not specify a programming language, framework or hosting environment.

**Decision:** Core PHP, MySQL, PDO, HTML, CSS, JavaScript and Apache were selected.

**Reason:** This stack supports XAMPP and Ubuntu Apache environments without requiring additional frameworks or build tools.

The database schema is intended for a fresh installation. HTTPS is required outside localhost.

## 22. Application Scope

**Gap:** The client did not specify whether the system should serve multiple factories.

**Decision:** PerkLoop is a single-factory loyalty platform with a modern interface.

**Reason:** Supporting one factory satisfies the stated client requirement while avoiding unnecessary multi-tenant complexity.

The current application does not implement:

- Multi-factory tenancy
- Online payments
- Automated shipping
- Real voucher issuance
- Email delivery
- Production identity verification

## Conclusion

These assumptions balance the client's business requirements, customer engagement, security, implementation complexity and academic project constraints.

The system prioritises secure single-use product verification, transparent points accounting, customer loyalty and practical factory owner management.

All identified limitations are documented rather than presenting the prototype as a fully production-ready commercial service.
