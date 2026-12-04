## Summary
Internal concept redesign of the Face Fund static site per Gil’s finalized brief. **Do not merge to `main` until reviewed** (live site is GitHub Pages from `main`).

- Private-bank look: deep navy / forest, restrained gold, ivory, Cormorant + Source Sans, generous whitespace, no stock faces
- Brand is **Face Fund** only (`myfacefund.com` is the domain, never the logo/headline brand)
- Homepage order: why it exists → how it works (3 steps) → calculator → Robin → banking & security → practitioners → quiet testimonials → FAQ → footer
- Slim top banner on every view + footer disclosure + **Illustrative** tags on partner/press/practitioners/testimonials/rates/calculator outputs
- Working savings calculator (procedure, city, monthly or target date, starting deposit, gifts, adjustable yield default **0%**, cost inflation / planning age, recovery add-ons, progress + chart); wires into existing account/dashboard demo
- Founder section for Robin Levine Shobin (draft copy, Charlotte’s Book credit + portrait)
- Icon/share set: favicon svg/png, apple-touch-icon, og/twitter 1200×630, web manifest, meta; `noindex,nofollow` kept
- Mobile nav sheet (fixes clipped horizontal tabs); removed “(working name)” / “placeholders for this local website”

## Screenshots
Full set also in the agent store: `/cursor/stores/bc-01a23edc-68b3-718e-91ad-490f69f43a15/media/site-redesign/`

| Desktop hero | Calculator |
|---|---|
| ![hero](docs/preview/desktop-hero.png) | ![calc](docs/preview/desktop-calculator.png) |

| Robin | Banking |
|---|---|
| ![robin](docs/preview/desktop-robin.png) | ![banking](docs/preview/desktop-banking.png) |

| Mobile nav | Dashboard demo |
|---|---|
| ![nav](docs/preview/mobile-nav.png) | ![dash](docs/preview/desktop-dashboard.png) |

## Test plan
- [x] `npm start` → http://localhost:4173
- [x] Desktop + mobile screenshots
- [x] Calculator edge cases: zero budget, already funded, APY out of range, target-date mode, gifts + add-ons, future-age inflation
- [x] Calculator → Start my plan → open demo account → dashboard
- [x] Confirm concept banner, illustrative labels, noindex, no “working name” / local-placeholder copy
- [ ] Owner review of draft Robin copy and illustrative Chase / Vogue / goop placeholders
