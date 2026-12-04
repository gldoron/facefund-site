# Face Fund: website preview

*Saving face. Literally.*

This is a static, one-page preview of the Face Fund site: a homepage, a savings calculator, a "Gift a Face Fund" page, a plan builder, an account page, an example dashboard and a provider directory. It's a single HTML file with no build step and no dependencies; fonts load from Google Fonts.

```
public/index.html   the whole site (HTML, CSS and JS in one file)
wrangler.jsonc      optional config for Cloudflare Workers
```

## Run it locally
Open `public/index.html` in a browser, or serve the folder:
```
npx serve public
```

## Deploy it
The `public/` folder is the whole site. It works on any static host.

- **Cloudflare Workers:** `npx wrangler deploy` (change `"name"` in `wrangler.jsonc` to choose the `*.workers.dev` subdomain). Add a custom domain in the Cloudflare dashboard.
- **Cloudflare Pages / Netlify / Vercel:** import this repo, with no build command and the output directory set to `public`.
- **GitHub Pages:** Settings > Pages, deploy from the `main` branch, folder `/public` (or move the file to the repo root or `/docs`).
- **Any web server or S3 bucket:** upload `public/index.html`.

## Before it goes public
- The page has `<meta name="robots" content="noindex,nofollow">`, so search engines skip it. Remove that line when it should be indexed.
- **Everything shown is a placeholder:** the partner bank ("Partner Bank, N.A."), the 4.00% APY, the providers, perks and treatment prices, and the example account. Replace them before launch.
- **Banking wording:** Face Fund is not a bank. Never say "Face Fund is FDIC-insured"; name the partner bank (12 CFR 328.102). Have counsel review the footer, FDIC and APY disclosures, and the provider-fee wording (Texas Occ. Code ch. 102 limits paying for patient referrals).
- The calculator's figures are estimates: interest compounds monthly at the rate entered; the financing comparison assumes 26.99% APR over 12 payments.

## Editing
Colors and fonts are CSS variables at the top of `public/index.html` (`--rose` is the burgundy accent, `--display` the serif). Treatment prices for the calculator are in the `PICKS`, `UPKEEP` and `BIG` arrays, and for the plan builder in the `T` array, in the `<script>` near the bottom.
