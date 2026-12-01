# Contributing and i18n

🇫🇷 [Version française](FR-Contributing-and-i18n)

Thank you for helping! The full rules are in `CONTRIBUTING.md` in the repository. This page is the short version, plus the translation guide.

## Contribution flow

1. Open or pick an issue (labels `good first issue` and `help wanted` are a good start). Issues, pull requests and commit messages are written in **English**.
2. Fork, create a branch, make your change.
3. Run `npm run lint`, `npm run typecheck`, `npm test` and `npm run build`.
4. Open a pull request. It needs a green CI and a review; it is merged with **squash**.
5. Never commit secrets. Use `.env.example` for placeholders. Report vulnerabilities privately (Security tab).

## How interface translation works

- Interface text lives in **message catalogs**: `messages/en.json` (reference), `messages/fr.json`, and one file per extra language.
- Keys are grouped by feature (`common`, `auth`, `dashboard`, `sites`, `articles`, `connections`, `team`, `account`, `billing`, `errors`).
- Values use ICU message syntax for plurals and variables (for example `{count, plural, one {# article} other {# articles}}`). Keep placeholders identical in every language.
- Never hard-code user-visible text in components; use the translation hooks.
- An automated test checks that every locale has exactly the same keys and the same placeholders as `en.json`, and that the English file contains no French.

## Add a language

1. Copy `messages/en.json` to `messages/<code>.json` (for example `es`, `de`, `pt-BR`, `it`) and translate every value. Keep the keys.
2. Register the code in the locale list (`i18n` configuration) and give it a display name.
3. Add the **content-language** pieces so articles can be written in that language: a prompt module, a readability function and a stop-word list (see the language-aware issue for the extension point).
4. Run `npm test`. Fix any key or placeholder mismatch the i18n test reports.
5. Open a pull request titled `i18n: add <language>` and ask a native speaker to review.

Planned languages: Spanish (es), German (de), Brazilian Portuguese (pt-BR), Italian (it). See the [Roadmap](Roadmap).

## UI language vs. article language

They are independent. The UI language is a user preference. The article language is a setting of each site (brand profile). Changing one never changes the other, and never rewrites existing articles.

## Documentation and wiki

Docs are in English first, with French versions. A docs change in one language should come with the other, or with a note in the pull request.
