# Verification
Actual PHP 8.4 CLI results:
- admin.php: PASS — PHP syntax check
- common.php: PASS — PHP syntax check
- config.example.php: PASS — PHP syntax check
- index.php: PASS — PHP syntax check

## Manual integration plan — NOT RUN
No MySQL server or PDO MySQL driver is available in the build environment. Run these in XAMPP and record actual outcomes.
- Owner generates code; customer claims and balance increases.
- Claim same code again and from another account; expect rejection.
- Submit same code concurrently from two sessions; exactly one succeeds.
- Request gift with fewer than 100 points; expect rejection; with enough points debit 100.
- Try invalid login and unauthenticated admin mutation; expect rejection.
- Verify dashboard counts and ledger match claims and requests.

## Updated edition
PHP CLI syntax checks passed for admin.php, common.php, config.example.php and index.php after the new changes. PDO MySQL is unavailable here; no integration results are claimed.

| Manual test | Expected | Result |
|---|---|---|
| Generate 100-point code, register, claim | Balance 100 and one credit | Pending |
| Reuse from same and different account | Rejected, no extra credit | Pending |
| Simultaneous claim of same code | Exactly one succeeds | Pending |
| Ten attempts then eleventh within ten minutes | Eleventh blocked | Pending |
| Revoke unused code then claim | Rejected | Pending |
| Request gift at 100 points | Balance zero, pending ledger entry | Pending |
| Request again at zero points | Rejected | Pending |
| Owner marks gift fulfilled | Customer sees fulfilled status | Pending |
| Unauthorized owner action / invalid CSRF | No mutation | Pending |
| Compare dashboard totals and ledger | Consistent records | Pending |

## SaaS extension (latest)
All four PHP files passed `php -l` after the extension. Earlier fixed-gift tests now refer to the seeded Eco tote. Additional tests below are pending.

| Test | Expected | Result |
|---|---|---|
| Generate batch of five Premium collection codes | Five unique codes worth 250 each | Pending |
| Add reward and hide it | Appears then disappears from customer catalogue | Pending |
| Redeem last stock concurrently | At most one succeeds | Pending |
| Claim 500 lifetime points then spend | Silver remains | Pending |
| Invalid and duplicate attempts | Separate outcome counts | Pending |
| Mobile layout and keyboard navigation | Usable forms and navigation | Pending |
