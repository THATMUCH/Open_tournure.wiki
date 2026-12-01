# FAQ

🇬🇧 [English version](FAQ)

**Sous quelle licence est Tournure ?**
MIT. Vous pouvez l'utiliser, le modifier et le redistribuer, y compris commercialement, en conservant la mention de copyright.

**Quel modèle d'IA est utilisé ?**
Anthropic Claude, avec votre propre `ANTHROPIC_API_KEY`. Le modèle se règle avec `ANTHROPIC_MODEL`.

**Ai-je besoin de Stripe ?**
Non pour une instance personnelle ou interne, pour ce qui est du parcours principal ; la facturation est optionnelle et ne sert que si vous voulez faire payer des utilisateurs. Voir [Configuration](FR-Configuration) pour ce que chaque service active.

**Quels services sont obligatoires ?**
Supabase (base de données et connexion), une clé API Anthropic et une clé de chiffrement. Tout le reste est optionnel.

**Sur quels CMS puis-je publier ?**
WordPress (mot de passe d'application) et Sanity. Vous pouvez aussi exporter en Markdown, HTML et Word.

**Quelles langues sont prises en charge ?**
Interface et articles : français et anglais. Espagnol, allemand, portugais du Brésil et italien sont prévus ([Feuille de route](FR-Roadmap)).

**Puis-je écrire des articles en anglais avec une interface en français ?**
Oui. La langue de l'interface et celle des articles sont deux réglages indépendants.

**Où sont stockées mes données ?**
Dans votre propre projet Supabase. Les identifiants CMS sont chiffrés en AES-256-GCM avant stockage.

**J'ai changé `NEXT_PUBLIC_*` et rien ne change.**
Ces variables sont figées au build. Refaites le build.

**J'ai trouvé une faille de sécurité.**
N'ouvrez pas de ticket public. Utilisez le bouton *Report a vulnerability* du dépôt (onglet Security).

**Comment contribuer une traduction ?**
Voir [Contribuer et i18n](FR-Contributing-and-i18n).
