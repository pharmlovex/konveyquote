# KonveyQuote — deploy to Cloudflare Pages

Static single-file app. No build step, no dependencies, no server.

## Option A — Dashboard drag & drop (fastest)
1. Log in at https://dash.cloudflare.com
2. Workers & Pages → Create → Pages → "Upload assets" (Direct Upload)
3. Project name: `konveyquote` → drag this folder (or just index.html) in → Deploy
4. Live at: https://konveyquote.pages.dev

## Option B — Wrangler CLI (repeatable)
    npm i -g wrangler
    wrangler login
    wrangler pages deploy . --project-name=konveyquote

Re-run the deploy command any time you change index.html.

## Option C — Git-connected (auto-deploy on push)
1. Push this folder to a GitHub repo
2. Workers & Pages → Create → Pages → "Connect to Git" → pick the repo
3. Build command: (leave empty) · Output directory: `/`
4. Every push to main deploys automatically, with preview URLs per branch

## Custom domain (recommended for pitching)
1. In the Pages project → Custom domains → "Set up a custom domain"
2. Enter e.g. konveyquote.makhaniel.com
3. If the domain's DNS is already on Cloudflare, it adds the CNAME and SSL
   automatically. If not, add a CNAME record pointing to konveyquote.pages.dev
   at your registrar. HTTPS certificate is issued automatically.

## Per-prospect demo links (optional next step)
Add a query param reader so ?firm=McGregor%20MacLeod pre-fills branding —
each prospect gets a link that opens with their own name on it.

## Notes
- Update the contact email in the footer credit (index.html, `.demo-credit`)
  if hello@makhaniel.com isn't the right address.
- Everything runs client-side: no quote data leaves the visitor's browser.
