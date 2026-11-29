# tests.md

## PerkLoop â€” Testing and Verification Report

## 1. Testing Objective

The purpose of testing is to verify that PerkLoop satisfies the customer loyalty requirements, maintains consistent points accounting, prevents product code reuse and provides appropriate factory owner management functionality.

Testing consists of PHP syntax validation, manual integration testing, security testing and user interface verification.

## 2. Testing Environment

| Component | Environment |
|---|---|
| Operating system | Windows |
| Local server | XAMPP |
| Web server | Apache |
| Backend | Core PHP |
| Database | MySQL/MariaDB |
| Database management | phpMyAdmin |
| Code editor | Visual Studio Code |
| Version control | Git |
| Application URL | http://localhost/perkloop/ |

## 3. PHP Syntax Validation

PHP 8.4 CLI syntax validation was performed during AI-assisted development.

| File | Test | Result |
|---|---|---|
| admin.php | PHP syntax validation | PASS |
| common.php | PHP syntax validation | PASS |
| config.example.php | PHP syntax validation | PASS |
| index.php | PHP syntax validation | PASS |

Syntax checks were repeated following the web application extension. The updated customer and factory interface PHP files also passed reported syntax validation.

Syntax validation confirms that PHP files contain no detected parsing errors. It does not guarantee correct runtime behaviour.

## 4. Local Installation and Integration Testing

The application was installed and opened in the student's local XAMPP environment.

| Test ID | Test case | Expected result | Actual result | Status |
|---|---|---|---|---|
| T01 | Start application | Customer portal opens | Customer portal displayed | PASS |
| T02 | Database setup | Application retrieves database records | Product and reward catalogue displayed | PASS |
| T03 | Open Factory Studio | Owner authentication page appears | Login page displayed | PASS |
| T04 | Incorrect owner password | Authentication rejected | Incorrect password message displayed | PASS |
| T05 | Correct owner password | Owner dashboard opens | Factory Studio accessed | PASS |
| T06 | Product catalogue | Product and assigned points displayed | Premium Chocolate Box displayed with 100 points | PASS |
| T07 | Reward catalogue | Rewards, costs and stock displayed | Eco tote, Gift voucher and Mystery box displayed | PASS |
| T08 | Updated web application interface | Redesigned dashboard loads | Updated Factory Studio displayed | PASS |

## 5. Customer Functionality Test Plan

| Test ID | Test case | Expected result | Status |
|---|---|---|---|
| T09 | Register a customer | New customer account created | Pending explicit verification |
| T10 | Customer login | Customer wallet opens | Pending explicit verification |
| T11 | Generate a valid product code | Unique secret code generated | Pending explicit verification |
| T12 | Claim a 100-point code | Balance increases by 100 points | Pending explicit verification |
| T13 | Claim another unused code | Additional points credited | Pending |
| T14 | Refresh customer dashboard | Points balance persists | Pending |
| T15 | Claim 500 lifetime points | Silver membership achieved | Pending |
| T16 | Claim 1500 lifetime points | Gold membership achieved | Pending |
| T17 | Spend points after achieving Silver | Membership level remains Silver | Pending |
| T18 | View transaction history | Correct credits and debits displayed | Pending |

## 6. Fraud Prevention and Security Testing

| Test ID | Test case | Expected result | Status |
|---|---|---|---|
| T19 | Reuse an already claimed code | Rejected without additional points | Pending |
| T20 | Claim used code from another account | Rejected | Pending |
| T21 | Submit randomly invented code | Invalid code rejected | Pending |
| T22 | Claim a revoked code | Rejected | Pending |
| T23 | Submit eleventh attempt within ten minutes | Rate limit blocks request | Pending |
| T24 | Simultaneous claims of the same code | Exactly one succeeds | Pending |
| T25 | Unauthenticated owner mutation | Request rejected | Pending |
| T26 | Submit invalid CSRF token | Request rejected without mutation | Pending |
| T27 | SQL injection input | Input does not alter SQL execution | Pending |
| T28 | HTML injection input | Output safely escaped | Pending |
| T29 | Inspect stored product codes | Only digests stored | Pending runtime inspection |
| T30 | Inspect customer password storage | Passwords stored as hashes | Pending runtime inspection |

These tests evaluate the implemented security controls. Untested controls are not presented as independently verified security guarantees.

## 7. Reward Redemption Testing

| Test ID | Test case | Expected result | Status |
|---|---|---|---|
| T31 | Redeem reward with insufficient points | Request rejected | Pending |
| T32 | Redeem Eco tote with 100 points | 100 points deducted | Pending |
| T33 | Successful reward redemption | Stock decreases by one | Pending |
| T34 | Redeem out-of-stock reward | Request rejected | Pending |
| T35 | Concurrent redemption of last available reward | At most one succeeds | Pending |
| T36 | Owner views redemption request | Pending request displayed | Pending |
| T37 | Owner marks reward fulfilled | Fulfilment status updated | Pending |
| T38 | Customer checks fulfilled reward | Updated status displayed | Pending |

## 8. Factory Owner Management Testing

| Test ID | Test case | Expected result | Status |
|---|---|---|---|
| T39 | Create product with custom points | Product added to catalogue | Pending independent creation verification |
| T40 | Generate batch of five codes | Five unique codes generated | Pending |
| T41 | Generate more than 100 codes | Invalid quantity rejected | Pending |
| T42 | Revoke unused code | Code becomes unavailable | Pending |
| T43 | Create reward | Reward appears in catalogue | Pending |
| T44 | Hide reward | Reward disappears from customer catalogue | Pending |
| T45 | Compare dashboard totals with database | Counts remain consistent | Pending |
| T46 | Submit invalid and duplicate codes | Outcomes classified separately | Pending |
| T47 | Enter reward name exceeding allowed length | Input rejected safely | Pending |

## 9. User Interface Testing

| Test ID | Test case | Expected result | Status |
|---|---|---|---|
| T48 | Customer desktop interface | Customer portal displayed | PASS |
| T49 | Factory desktop interface | Administrative dashboard displayed | PASS |
| T50 | Updated visual design | Revised dashboard and navigation visible | PASS |
| T51 | Mobile responsive layout | Usable layout without horizontal overflow | Pending |
| T52 | Keyboard navigation | Forms and controls accessible | Pending |
| T53 | Success and error feedback | Appropriate messages displayed | Partially verified |

The initial interface was reviewed using actual browser screenshots. The student requested a more professional modern experience, resulting in revised navigation, spacing, reward illustrations and dashboard presentation.

## 10. Database Consistency Verification

The following invariants are intended to be maintained:

- A product code cannot award points more than once.
- A customer balance cannot become negative through reward redemption.
- Reward stock cannot become negative.
- Successful claims create corresponding positive ledger entries.
- Successful reward redemptions create corresponding negative ledger entries.
- Revoked codes cannot be claimed.
- Membership levels are based on lifetime earned points.

Database transactions, row-level locking, unique constraints and conditional updates are used to support these invariants.

Concurrent transaction testing remains pending.

## 11. Issues Identified and Corrective Actions

| Issue | Correction | Verification |
|---|---|---|
| Database error handler could mask original exception | Guarded rollback handling | Syntax verified; failure simulation pending |
| Initial monitoring lacked classified outcomes | Added outcome classification | Runtime classification testing pending |
| Initial reward system used a fixed reward cost | Added configurable reward catalogue | Catalogue display verified |
| Long reward names could exceed ledger field capacity | Added reward name length validation | Boundary testing pending |
| Initial interface lacked desired web application appearance | Redesigned customer and owner interfaces | Updated owner interface observed |

## 12. Testing Limitations

The AI-assisted build environment did not provide a MySQL server or PDO MySQL driver for database integration testing.

The student subsequently installed the application in XAMPP and verified basic application access, owner authentication and catalogue visibility.

Individual security, concurrency, reward redemption and rate-limit tests have not all been explicitly recorded.

Pending tests are intentionally retained rather than reported as passed without supporting evidence.

## 13. Test Conclusion

PerkLoop has passed reported PHP syntax validation and demonstrated basic local execution, factory owner authentication, catalogue visibility and the upgraded desktop interface.

The application is available for further manual testing and an academic live demonstration.

Comprehensive integration, concurrency and production security testing remain necessary before commercial deployment.
