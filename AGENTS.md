# AGENTS.md: The Brownie Press — storefront and owner dashboard

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. People can read it too.

## What this is
Storefront and owner dashboard for a home-based brownie business in Mangalore. Customers build a cart and send one prefilled WhatsApp message; nothing is ordered automatically. Freelance client project.

## Stack
React + TypeScript + Vite, React Router, Supabase (Postgres + RLS, migrations in `supabase/`), Vitest, Playwright.

## Run it
```bash
npm install
npm run dev
npm run typecheck
npm run lint
npm test
npm run test:rls
npm run build
npm run e2e
```

## Deploy
Vercel (`vercel.json`) and a GitHub Pages demo build (`npm run build:demo`).

## Layout
- `.github/`: GitHub Actions (build / deploy)
- `assets/`: images, fonts and other assets
- `docs/`: documentation and notes
- `public/`: static files copied as-is
- `reports/`: reports
- `scripts/`: helper scripts
- `src/`: application source
- `supabase/`: database migrations and policies

## Project rules
### Never
- Invent facts: prices, testimonials, ingredients, domain, address, hours. Unknown => draft/sample + owner TODO.
- Claim an order is placed/accepted. Checkout only opens a prefilled WhatsApp link the customer sends.
- Put a service_role key in the client. Publish sample rows (DB CHECK `sample_never_published`).
- Buy domains, create accounts or paid services without the owner.
- Add animation/UI libraries; initial JS budget is 110 kB gz (currently ~97 kB), hero image ≤ 50 kB.

### Conventions
- Money = integer paise (`src/lib/money.ts`). Quantity valid iff min + k·step, ≤ 1000 (`quantity.ts`).
- Cart stores ids/qty/priceSeen only; `resolveCart` revalidates against the live catalogue.
- Public reads use plain `fetch` to PostgREST; supabase-js only in the lazy admin chunk.
- Admin and storage rules live in `supabase/migrations`; any policy change must come with an RLS test.
- Respect `prefers-reduced-motion`; keep CSP (`public/_headers`) clean — e2e fails on CSP errors.

### Commands
`npm run typecheck | lint | test | test:rls | build | build:demo | e2e | perf | seed:sql | images`
After changing `src/data/seed.json` run `npm run seed:sql`.

### Git
Commit as the repo owner only; no Co-Authored-By or tool-name trailers. Commit often.

### Status tracking
IDs FR-/NFR-/TC-/ADR- in docs/. Update status (Planned/Implemented/Tested/Blocked) in docs/TASKS.md with evidence.

## Owner rules (same in every one of Pankaj's repos)

### Git identity: hard rule
- Author every commit as the owner only:
  ```bash
  git config user.name "Pankaj"
  git config user.email "pankqx@gmail.com"
  ```
- Never commit with `17rhytms@gmail.com` or any other email.
- No `Co-Authored-By` lines, no "Generated with ..." lines, no AI or tool names and no session links in commit messages, PR titles or PR descriptions.
- Small commits with plain messages that say what changed. Never push a broken build to `main`.

### Safety
- Never commit secrets: `.env` files, API keys, tokens, service-role keys, passwords. Keep `.env.example` (if any) up to date with the names only.
- Do not commit `node_modules/`, build output, caches or editor junk.
- Do not add a dependency without saying what it does and why it is needed.

### Working with Pankaj
- Pankaj rebuilds and extends these projects himself with his private build guides. When he asks how something works or asks for help with a step, explain it in plain English and give a hint first. Write the full solution only when he asks for it.
- Prefer readable code over clever code. Add a short comment where the reason is not obvious.
- Update the README when setup or behaviour changes.
