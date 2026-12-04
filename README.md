# Face Fund

*Saving face. Literally.*

A static, single-page Face Fund website: homepage, savings calculator, Gift a Face Fund, plan builder, account setup, personal demo dashboard, and a provider directory. One HTML file, no build step, no dependencies; fonts load from Google Fonts.

```
public/index.html   the whole site (HTML, CSS and JS in one file)
public/favicon.svg  site icon
package.json        local start scripts
wrangler.jsonc      optional Cloudflare Workers config
```

## Run it locally

```bash
npm start
```

Then open [http://localhost:4173](http://localhost:4173).

Or serve the folder any other way:

```bash
npx serve public
# or open public/index.html directly in a browser
```

## What works in this local demo

- **Calculator** — three modes (time, monthly amount, budget fit) with live charts
- **Plan builder** — city pricing, treatment quantities, deposit estimate; **Choose where to save** stores the plan in `localStorage`
- **Account** — open Face Fund Savings or link a bank (demo); creates a personal fund from your plan
- **My Fund** — dashboard driven by your demo account (add deposits, reset, claim provider perks)
- **Gift** — stages a gift locally; if the recipient name matches your fund, it credits the balance
- **Providers** — filter NY / LA listings and save a demo perk to your fund

Everything banking-related is simulated in the browser. Nothing is charged and no real accounts are opened.

## Deploy it

The `public/` folder is the whole site. It works on any static host.

- **Cloudflare Workers:** `npm run deploy` (change `"name"` in `wrangler.jsonc` for the `*.workers.dev` subdomain)
- **Cloudflare Pages / Netlify / Vercel:** import this repo, no build command, output directory `public`
- **GitHub Pages:** Settings → Pages, deploy from `main`, folder `/public`
- **Any web server or S3 bucket:** upload `public/`

## Before it goes public

- The page has `<meta name="robots" content="noindex,nofollow">`. Remove that when it should be indexed.
- Replace placeholder partner bank, APY, providers, perks, and treatment prices.
- **Banking wording:** Face Fund is not a bank. Never say "Face Fund is FDIC-insured"; name the partner bank (12 CFR 328.102). Have counsel review the footer, FDIC and APY disclosures, and provider-fee wording (Texas Occ. Code ch. 102).
- Calculator figures are estimates: interest compounds monthly at the rate entered; financing comparison assumes 26.99% APR over 12 payments.

## Editing

Colors and fonts are CSS variables at the top of `public/index.html` (`--rose` is the burgundy accent, `--display` the serif). Treatment prices live in the `PICKS`, `UPKEEP`, `BIG`, and `T` arrays in the `<script>` near the bottom. Demo state is stored under the `facefund-demo-v1` key in `localStorage`.
