# FAQ

🇫🇷 [Version française](FR-FAQ)

**What licence is Tournure under?**
MIT. You can use, modify and redistribute it, including commercially, keeping the copyright notice.

**Which AI model does it use?**
Anthropic Claude, through your own `ANTHROPIC_API_KEY`. The model is configurable with `ANTHROPIC_MODEL`.

**Do I need Stripe?**
No for a personal or internal instance, as far as the core flow goes; billing is optional and only matters if you want to charge users. See [Configuration](Configuration) for what each service enables.

**Which services are mandatory?**
Supabase (database and sign-in), an Anthropic API key and an encryption key. Everything else is optional.

**Which CMS can I publish to?**
WordPress (application password) and Sanity. You can also export Markdown, HTML and Word files.

**Which languages are supported?**
Interface and articles: French and English. Spanish, German, Brazilian Portuguese and Italian are planned ([Roadmap](Roadmap)).

**Can I write English articles with a French interface?**
Yes. The interface language and the article language are independent settings.

**Where is my data stored?**
In your own Supabase project. CMS credentials are encrypted with AES-256-GCM before storage.

**I changed `NEXT_PUBLIC_*` and nothing happens.**
Those variables are fixed at build time. Rebuild.

**I found a security problem.**
Please do not open a public issue. Use the repository's *Report a vulnerability* button (Security tab).

**How do I contribute a translation?**
See [Contributing and i18n](Contributing-and-i18n).
