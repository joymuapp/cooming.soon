# joymu — coming soon

Single static page for `joymu.app` while the product is built. No build step, no dependencies.

## Preview locally
Open `index.html` in a browser (double-click it). Fonts load from Google Fonts over the network.

## Deploy (free, Rp0 — no hosting/VPS needed)
Static files only. Pick one:

- **Cloudflare Pages** (recommended): connect the GitHub repo → framework preset "None" → output dir = repo root. Add `joymu.app` as a custom domain.
- **Vercel**: import the repo → framework "Other" → deploy. Add `joymu.app` as a domain.

Both are free and give HTTPS automatically. Connecting the domain = a DNS change, not a purchase.

## To finish
- **Email capture:** set `FORM_ENDPOINT` in `index.html` to a free form backend (Formspree) or a Cloudflare Worker. Until then the form shows a friendly fallback (points to Instagram) and stores nothing.
- **Social preview image:** add `og-image.png` (1200×630, reuse the Kunang banner) to this folder.
- **Verify social URLs** in the `<nav>` and the JSON-LD `sameAs` match the real handles.

## Notes
- The wordmark is approximated with Plus Jakarta Sans + an overlaid glowing dot. Swap in the official hand-drawn joymu logo SVG when it's exported.
- Do NOT add the private `claude-knowledge/` strategy docs to this public repo.
