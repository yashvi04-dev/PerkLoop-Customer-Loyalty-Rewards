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
