# Architecture

🇫🇷 [Version française](FR-Architecture)

## Stack

- **Next.js 15** (App Router) and **React 19**, TypeScript.
- **Supabase**: Postgres, Auth (magic link), row-level security.
- **Anthropic SDK** (Claude) for outlines, streamed drafting, rewriting, analyses.
- **Tiptap** rich-text editor, **marked** and **docx** / **pdf-lib** for exports.
- **Stripe** (Checkout, customer portal, webhook) for optional subscriptions.
- **next-intl** for the interface languages (see [Contributing and i18n](Contributing-and-i18n)).
- **Vitest** for tests; ESLint and `tsc` in CI.

## Repository layout

```
app/
  (app)/                 signed-in screens: dashboard, sites, articles, content, opportunities,
                         connections, team, account, subscription
  api/                   server routes: articles (plan, draft, rewrite, export, publish),
                         profiles, strategy, opportunities, connections, team, gsc, stripe, account
  connexion/, auth/      sign-in page and magic-link callback
components/              UI components (atoms, molecules, organisms, app shell, SEO panel)
lib/
  prompts.ts             brand context injected into every generation
  seo.ts                 SEO score and generic-passage detection
  ai.ts                  model client and streaming helpers
  credits.ts, plans.ts   quotas (articles, images, analyses) and plan limits
  crypto.ts              AES-256-GCM encryption of CMS credentials
  safe-fetch.ts, net-guard.ts   SSRF protection for outgoing requests
  wordpress.ts, sanity.ts       CMS connectors
  supabase/              browser, server and admin clients
  stores/                client state (zustand)
supabase/migrations/     database schema, quota functions, row-level security
tests/                   unit tests
scripts/                 maintenance scripts (key rotation)
middleware.ts            session refresh and auth redirect
```

## Request flow

1. `middleware.ts` refreshes the Supabase session (claims verified locally) and redirects anonymous users to the sign-in page. API routes answer with their own status codes.
2. Pages are server components that read through the Supabase server client; row-level security restricts data to the signed-in user's account and team.
3. API routes validate input with Zod, check quota **before** the work, and consume quota **after** success, only on the server.
4. Long generations stream the response; batch production sends a heartbeat so proxies do not cut the connection.

## Data model (overview)

Accounts (plan, subscription status, monthly quotas), brand profiles (sites), articles with statuses (`brouillon`, `brouillon_cms`, `planifie`, `publie`), article images, social posts, CMS connections (encrypted credentials), team members and invitations, content opportunities, strategy topics. The schema is the source of truth: read `supabase/migrations/`.

## Security design

- Secrets stay server-side; browser code only sees `NEXT_PUBLIC_*`.
- CMS credentials are encrypted with AES-256-GCM before storage, with a documented key rotation.
- Outgoing HTTP goes through `safeFetch`; redirects after sign-in go through a safe-redirect check.
- Quotas and plan limits are enforced by SQL functions, not only by the UI.

## Language model

Two independent notions of language exist:

- **UI language** (interface text, e-mails): message catalogs in `messages/<locale>.json`.
- **Content language** (generated articles): a per-site setting that selects prompts, readability formula and SEO rules.

See the i18n issues in the [Roadmap](Roadmap) for the current status.
