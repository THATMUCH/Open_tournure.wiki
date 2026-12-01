# Tournure

**Tournure** writes SEO articles that sound like your brand. It is a Next.js + Supabase web app that learns your brand profile (tone, audience, offers, constraints), proposes an outline, drafts the article with Claude while scoring it live for SEO, and publishes it to your CMS.

Tournure is open source under the [MIT licence](https://github.com/THATMUCH/Open_tournure/blob/main/LICENSE).

🇫🇷 [Version française](FR-Home)

## What it does

- Passwordless sign-in (magic link, Supabase Auth).
- **Sites** (brand profiles): guided onboarding from your website address, then editing by tab (identity, business, SEO constraints, sources of truth, author, reference articles).
- **Article generation** in three steps: keyword, length and intent; an editable outline; streamed drafting with a live SEO score (length, density, readability, headings, meta tags) and "too generic" passage alerts.
- **Rewrite** a passage in your brand voice.
- **Library** of articles with Markdown, HTML and Word (.docx) export.
- **Publishing** to WordPress (application password, encrypted at rest with AES-256-GCM) and Sanity, as draft or live.
- Optional: Google Search Console opportunities, social post texts (LinkedIn, Instagram, Facebook, X), cover and inline images, team invitations, Stripe subscriptions with monthly quotas.

## Where to start

| I want to... | Go to |
|---|---|
| Run Tournure on my machine | [Getting started](Getting-started) |
| Know every environment variable | [Configuration](Configuration) |
| Understand how the code is organised | [Architecture](Architecture) |
| Put it online | [Deployment](Deployment) |
| Contribute or add a language | [Contributing and i18n](Contributing-and-i18n) |
| See what is planned | [Roadmap](Roadmap) |
| Find a quick answer | [FAQ](FAQ) |

## Links

- Repository: https://github.com/THATMUCH/Open_tournure
- Issues: https://github.com/THATMUCH/Open_tournure/issues
- Security reports: use the repository's private vulnerability reporting (Security tab), never a public issue.
