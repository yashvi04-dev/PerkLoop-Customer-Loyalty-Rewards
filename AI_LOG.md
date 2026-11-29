# AI interaction log
This is a starter record of actual interactions and build review, not a claim of student testing. Add your own observations and exact prompts from subsequent tests.

1. User supplied assignment requirements. AI proposed a full-stack JavaScript architecture. User clarified PHP was mandatory; stack changed to Core PHP/MySQL.
2. User explained lab lacks XAMPP but provides phpMyAdmin and Ubuntu document root. AI revised setup to portable PHP with configurable database credentials. Exact lab server remains unverified.
3. User requested professional, model-independent prompts, unique UI and strong backend. AI proposed editorial Revisit and a separate rewards visual identity.
4. User requested both complete projects for same-day submission on Windows/XAMPP. AI generated source, schema, docs and incremental commits.
5. Build review: AI error handler called db() again while handling database errors, potentially masking the original exception if connection failed. Detected by source inspection; fixed by guarding rollback with try/catch. Runtime database test pending.
6. Build verification: PHP lint was executed; database integration could not be executed because PDO MySQL is unavailable. No claim of end-to-end success. The initial JavaScript stack mistake and error-handler issue above are genuine corrections; student should independently verify and document further issues.

## Next prompt to use during testing
Act as a PHP security and QA reviewer. Review this repository against the assignment. Identify reproducible failures, give exact reproduction steps, propose minimal patches, and distinguish verified results from hypotheses. Do not claim tests passed without evidence.
