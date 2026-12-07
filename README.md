# gcr-trip-swipe-new

A late-May 2026 working-tree copy of the Gulf Coast Radar (GCR) site, with the CyberCheck login pages and a restaurant menu editor added. It is a code snapshot, not a deployed service. It has no build step at the root, and no CI or tests. Status: archive. Later work moved to `gulf-coast-radar` and `restaurant-menu-editor`.

## Where it fits

- GCR is a static local-guide site (businesses, events, a trip-swipe idea) backed by Supabase and a separate GCR API deployed on Vercel.
- CyberCheck is the business-owner SaaS side: signup, login, dashboards, and a module "app store".
- This repo bundles both, plus a Next.js menu editor that uploads images through the GCR API. Despite the name, most of the work here went into that editor.

## How it works

- Front end: about 34 root HTML pages plus `js/` (145 files) and `css/` (70 files). Pages load data through `js/business-loader.js`, `js/gcr-supabase-loader.js`, `js/api-manager.js` and `js/fallback-data.js` (Supabase reads, with a bundled fallback dataset).
- `saas-api/`: an Express 4 server (`server.js`, `saas-server.js`) mounting `/api/saas/auth`, `/api/saas/apps` and `/api/saas/user`. It uses Supabase, bcryptjs and JWT. Schemas are in `saas-api/db/saas-schema.sql` and `schema.sql`.
- `saas-dashboard/`: static login, signup and dashboard pages, plus `apps/`.
- `CYBERCHECK-MODULAR-PLATFORM/`: an admin page, `api-routes/gcr.js`, and a modules dashboard (`app-store.html`, `module-loader.js`, `bookings-unified.js`).
- `restaurant-menu-editor/`: Next.js (pages router, React 19). `pages/index.js` and `new.js` edit menu sections, specials and images. `pages/api/data.js` and `upload.js` proxy to the GCR API (base URL from `NEXT_PUBLIC_GCR_API`, with a hard-coded Vercel default). `scripts/seed-menu.js` seeds from `gulfislandgrill.json`. It has a PIN gate (demo PIN is in its own README).
- Root Node scripts load data into Supabase: `upload-to-supabase.js`, `populate-all-data.js`, `import-cobalt-complete.js`, `import-cobalt-fixed.js`, `check-businesses.js`, `check-menu-data.js`, `test-csv-import.js`.

## What's inside

| Path | What it holds |
|---|---|
| `*.html` (root) | Public site and admin pages |
| `js/`, `css/` | Front-end code and styles |
| `data/` | `data.js`, `services-and-attractions.js`, `social-feed-data.js` |
| `CSV-TEMPLATES/` | 32 CSV import templates |
| `saas-api/` | Express SaaS backend |
| `saas-dashboard/` | Static SaaS dashboard pages |
| `CYBERCHECK-MODULAR-PLATFORM/` | Modular admin and app-store pages |
| `cybercheck-login/` | Copies of `admin.html` and `menu-editor.html` |
| `restaurant-menu-editor/` | Next.js menu editor (about 470 files, most of them a committed `.next/` build output) |
| Root `*.md` | About 20 planning, status and setup notes |

## Run / deploy

- Root scripts: `npm install`, then run with node. Variables: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, `GOOGLE_MAPS_API_KEY`.
- `saas-api`: `npm install && npm start`. Variables (see `saas-api/saas-env.example`): `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_KEY`, `JWT_SECRET`, `PORT`.
- Menu editor: `cd restaurant-menu-editor && npm install && npm run dev`. Variable: `NEXT_PUBLIC_GCR_API`.
- The static pages can be served from any static host.
- Nothing was run for this README.

## Last month

Since 2026-11-07 there are two commits on `main`:
- 2026-11-11: README rewritten to a short overview.
- 2026-11-16: "Remove hardcoded secrets; read them from the environment". `populate-all-data.js` and `API-KEYS-NEEDED.md` now read from the environment, and the old values stay in git history and must be rotated.

Other remote branches: `chore/redact-leaked-credentials`, `claude/repo-code-analysis-y4n1k7`, `docs/product-readme`.

## Gaps and risks

- Credentials were committed in history. Rotate the Supabase service-role key, database password and Google keys.
- Browser-side Supabase anon keys remain in `js/business-loader.js` and `js/gcr-supabase-loader.js`. Google API keys remain in `js/fallback-data.js` and `js/api-manager.js`. These are shipped to browsers, so restrict them by referrer and quota.
- `admin-dashboard.html`, `js/encryption.js` and two admin copies contain Stripe-style placeholder text only, but admin logic runs in the browser.
- The `.next/` build output is committed in the menu editor.
- Many pages are duplicated across folders, and the planning notes may not match the code.
- `saas-api` enables open CORS.
- There are no tests.
