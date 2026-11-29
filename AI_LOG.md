# AI interaction log
Paraphrased interactions and source review, not a claim of student testing.

1. User supplied assignment requirements. AI proposed a full-stack JavaScript architecture. User clarified PHP was mandatory; stack changed to Core PHP/MySQL.
2. User explained lab lacks XAMPP but provides phpMyAdmin and Ubuntu document root. AI revised setup to portable PHP with configurable database credentials. Exact lab server remains unverified.
3. User requested professional, model-independent prompts, unique UI and strong backend. AI proposed editorial Revisit and a separate rewards visual identity.
4. User requested both complete projects for same-day submission on Windows/XAMPP. AI generated source, schema, docs and incremental commits.
5. Build review: AI error handler called db() again while handling database errors, potentially masking the original exception if connection failed. Detected by source inspection; fixed by guarding rollback with try/catch. Runtime database test pending.
6. Build verification: PHP lint was executed; database integration could not be executed because PDO MySQL is unavailable. No claim of end-to-end success. The initial JavaScript stack mistake and error-handler issue above are genuine corrections; student should independently verify and document further issues.


7. User requested Assignment 2 in the same college format with a distinct eye-catching UI. AI reviewed the existing project and found no claim throttling or fulfilment status. Added persistent per-account attempt tracking, code revocation and fulfilment tracking, and a forest/lime visual theme. PHP lint passed; runtime behaviour remains unverified.
8. AI reviewed the proposed monitoring description: invalid attempts cannot be counted separately by the current schema because it records all attempts without outcomes. Documentation corrected to describe total attempts rather than classified fraud events.

9. User requested a complete SaaS experience instead of the basic single-gift interface. AI inspected the baseline source and found the fixed 100-point debit and absence of product catalogue. Replaced these with product-specific batch issuance and stock-aware reward transactions; added outcome classification and membership progress. PHP lint passed; browser tests pending.
10. Source review of the new implementation identified a ledger description length risk for long reward names. New reward names are bounded to 85 bytes so the `Reward: ` prefix fits the existing 100-character ledger field. The student should independently verify these corrections and record their own observations rather than claim AI review as personal testing.
