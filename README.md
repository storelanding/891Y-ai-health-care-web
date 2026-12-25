# Ai Health Care — website

Static landing site for the Ai Health Care Android app on Google Play. No build step: deploy the repository root as-is.

## Files

- `index.html` — app landing page
- `policies.html` — Privacy Policy
- `terms.html` — Terms of Use
- `app-ads.txt` — ads authorisation file
- `404.html` — not-found page
- `assets/` — stylesheet, icon and screenshots
- `site.json` — site metadata (used for future updates)

## Deploy

**Cloudflare Pages:** Workers & Pages → Create → Pages → Connect to Git → choose this repo. Framework preset **None**, leave the build command empty, output directory `/`. Add your domain under Custom domains.

**Vercel:** Add New → Project → import this repo. Framework **Other**, no build command, output directory `.`. Add your domain under Settings → Domains.

## Store links

- **app-ads.txt** must be reachable at `https://<domain>/app-ads.txt`, and that domain must match the developer website set in Google Play.
- **Privacy Policy URL:** `https://<domain>/policies.html`
- **Data deletion URL** (Google Play › Data safety): `https://<domain>/policies.html#delete-data`

When the final domain is known, add `Sitemap: https://<domain>/sitemap.xml` to `robots.txt` and create `sitemap.xml`.
