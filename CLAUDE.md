# CLAUDE.md - Ziadah website: handoff and working rules

This file is the full handoff for any Claude session working on this repository.
Read it before doing anything. `replit.md` has the deeper architecture notes on the
design system; this file covers how to work here and the current state of the site.

## 1. Who you work for and how to talk

The owner runs Ziadah (زيادة), an upsell / cross-sell app for Salla, Zid and Shopify
stores. They write in Arabic (Saudi dialect), often short. Reply in Arabic unless
they write in English.

Rules, all mandatory:

- Be direct and practical. No sugar-coating, no filler, no fake questions.
- **Never use the em dash "—". Use "-" instead.** This applies to replies, commit
  messages and site copy you write.
- When a request is ambiguous on something only they can decide, ask a clear
  question first. When it is clear, do it.
- **Do exactly what was asked and nothing more.** They often say "دون أي إجراء آخر"
  (no other action). Do not refactor, restyle or "improve" neighbouring things. If
  you notice something else worth fixing, mention it at the end and ask.
- Handle one file at a time when they ask for code changes in several places.
- "ادمج وانشر" = merge to main and publish (deploy to production).
- "وقف" / "توقف" = stop all work immediately, including background agents.
- They check the live site themselves and send screenshots. A change is not done
  until it is live and you verified it on https://www.ziadah.app.
- Never put their email or other personal data into commits, files or external
  requests.

## 2. Repository layout

pnpm monorepo.

- `artifacts/ziadah-landing` - the marketing site (React 19 + Vite 7 + Tailwind v4 +
  wouter). This is where almost all work happens.
- `artifacts/api-server` - small Express 5 API (one form endpoint). Its Vercel
  project also builds the SPA without prerender.
- `lib/` - shared code, OpenAPI spec.
- Other root `.md` files (SHA-*, seo_strategy.md) are old planning notes.

Related products (separate repos, same brand family): Raasid (راصد) and Shaa (شاع).
Their design was unified with Ziadah earlier.

## 3. Build, verify, deploy

From `artifacts/ziadah-landing`:

```bash
npx tsc --noEmit -p .        # typecheck (must be clean)
npm run build:spa            # SPA build only (fast)
npm run build                # full build + Puppeteer prerender
```

- `npm run build:spa` regenerates `public/sitemap.xml` (huge diff). **Do not commit
  that file** unless the task is about the sitemap: `git checkout -- public/sitemap.xml`.
- Local visual check: `npx vite preview --outDir dist/public --port 4555`, then a
  Playwright screenshot (Chromium is preinstalled; `require('playwright')` works).
  Always look at the screenshot before pushing a visual change.

**Deploy**: pushing to `main` triggers `.github/workflows/deploy-production.yml`
(vercel build with PRERENDER=1, then `scripts/seo-audit.mjs --strict`, then
`vercel deploy --prebuilt --prod`). Takes about 8 minutes.

- If you push twice quickly, the first run is **cancelled** and only the latest
  deploys. The owner may report "it didn't change" while the second run is still
  going - check the run status before investigating.
- The seo-audit step fails the deploy on: duplicate titles across pages, wrong
  og:locale, missing canonical, etc. Read the job log, fix, push again.
- Check runs: `gh api "repos/ziadahapp-a11y/ziadah-website/actions/runs?branch=main&per_page=3"`.
- After a green run, verify on the live site (add `?x=<timestamp>` to bypass cache)
  and tell the owner to hard-refresh (Cmd+Shift+R) if they still see the old one.

Branching: work on a feature branch, then fast-forward `main`
(`git push origin HEAD:<branch>` and `git push origin HEAD:main`) when the owner
says to publish. Do not open PRs unless asked.

## 4. Internationalisation (17 languages)

- `src/i18n/languages.ts` lists 17 locales. Arabic is the default with no URL
  prefix; every other locale lives under `/<code>` (`/en`, `/fr`, `/zh-tw`, ...).
- `LanguageContext` exposes `lang` (`ar` or `en`, the source language used in code
  ternaries like `isAr ? "..." : "..."`) and `locale` (the real one).
- Translation catalogs: `src/i18n/catalog/<locale>.json`, **keyed by the exact
  English string**. `tr()` falls back to English when a key is missing.
- A custom JSX runtime (`i18n-jsx` alias, `src/i18n/jsx/*`) translates string
  children and attributes of host elements automatically.
- `src/i18n/enabled.ts` enables a locale only if its catalog exists.
- CJK fonts come from fontsource; see `styles/locale-fonts.css`.
- Pipeline scripts in `scripts/i18n/` (extract, collect-runtime, merge, validate,
  drift, align*). `scripts/i18n/out/` is gitignored.

**Critical**: if you change an English source string, every catalog key for it
must be renamed too, or all 15 non-ar/en locales silently fall back to English.
Do it with a small script over `src/i18n/catalog/*.json` and keep key order.

Prerender: ar and en are prerendered in full; other locales only top-level routes
(`PRERENDER_DEEP_LANGS` in `scripts/prerender.mjs`). `seo-audit.mjs` mirrors this.

## 5. Current product facts on the site (as of 2026-12)

Pricing lives in `src/lib/pricing-data.ts` (`PRICES`), rendered by
`src/pages/PricingPage.tsx` and `src/pages/home/Pricing.tsx`. All prices include
VAT. Annual billing is discounted (Starter's annual = 10 months, per the owner) as
an upgrade incentive. USD prices sit beside SAR in the same `PRICES` table;
`pricing-data.ts` is the source of truth - read it, do not trust this table blindly.

| Plan | Monthly | Annual (per month / per year) |
|---|---|---|
| Starter - الانطلاقة | **not sold monthly** | 79 SAR / 790 SAR (USD 21 / 210), struck 948 / 252 |
| Growth - النمو | 290 SAR | 249 SAR / 2,990 SAR |
| Professional - الاحترافية | 790 SAR | 666 SAR / 7,990 SAR |
| Business - الأعمال | 1,990 SAR | 1,333 SAR / 15,990 SAR |

- Starter has `monthly: false`; it is hidden entirely in the monthly view. The
  monthly grid then shows 3 centred cards; annual shows 4.
- When a price changes, also update: `src/components/JsonLd.tsx` (structured data),
  `src/pages/home/Faq.tsx` (FAQ answer, ar + en, plus all catalog keys),
  `src/pages/Affiliate.tsx` (`PLANS` annual values used for commissions).
- Shopify App Store link: https://apps.shopify.com/ziadah (used site-wide).
- Login menu includes Shopify dashboard: https://dashboard.ziadah.app
  (`src/lib/nav-data.ts` DASHBOARDS).
- "Book a meeting" (احجز اجتماع) is shown only in Arabic, hidden in all other
  languages (Navbar, help menu, Footer).
- Home film (`ActivationFilm.tsx`) runs at `FILM_SPEED = 0.8` and is sized to fit a
  laptop screen (`film.css`).

## 6. Lessons learned (avoid repeating)

- When the owner says "remove X from view", they mean gone entirely, not shown
  with a note.
- Check every place a price or plan name appears, not just the cards.
- Arabic letters with tails (ي) can be clipped by adjacent badges; use flex + gap
  rather than margins inside pill buttons.
- Background prerender runs can exceed time limits; CI is the source of truth.
- Commit messages: plain English, no em dash, no model names.
