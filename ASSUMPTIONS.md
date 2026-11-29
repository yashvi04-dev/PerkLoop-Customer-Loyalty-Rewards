# Assumptions
- Factory prints a random 24-character secret inside each sealed box; possession is a proxy for purchase, not proof of payment. Codes are shown once to owner and stored as SHA-256 digests.
- One account per email, password authentication without email verification or recovery. Owner password configured locally.
- Owner chooses 1–1000 points per box. One gift costs 100 points. Owner manually fulfils requests using ledger; no delivery or fulfilment status tracking.
- Codes never expire; no transfers, cash conversion or refunds. Transaction and row lock prevent reuse; conditional debit prevents negative balances.
- Dashboard shows totals and latest 100 ledger entries. No production rate limiting, automated fraud analytics or bulk printing. HTTPS required for deployment.
