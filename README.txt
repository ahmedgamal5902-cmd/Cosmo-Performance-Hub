COSMO PERFORMANCE HUB — DEPLOY PACKAGE

Files:
- index.html   : Admin portal
- branch.html  : Branch portal
- mobile.html  : Mobile branch portal
- manifest.json + sw.js + icons/: installable PWA support

Suggested URLs after Cloudflare deployment:
- /index.html   Admin
- /branch.html  Branches
- /mobile.html  Mobile

Install as an app:
1. Open the deployed site in Chrome or Edge.
2. Open browser menu.
3. Choose Install app / Add to Home screen.
4. The app opens in its own window.

Important:
- Supabase RLS remains the real security layer.
- Branch users must have role='branch' and branch_name matching sales_transactions.branch.
- The publishable key is intentionally included in browser code; never include the secret key.