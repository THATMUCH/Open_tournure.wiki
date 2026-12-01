# Configuration

🇬🇧 [English version](Configuration)

Toute la configuration passe par des variables d'environnement. Copiez `.env.example` vers `.env.local` en développement, ou renseignez-les dans votre hébergeur. **Ne commitez jamais de vraies valeurs.**

> Les variables `NEXT_PUBLIC_*` sont intégrées au code du navigateur **au moment du build**. Définissez-les avant `npm run build`.

## Obligatoires

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | URL du projet Supabase (`https://<projet>.supabase.co`). |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Clé publique `anon` de Supabase (sans danger côté navigateur, protégée par la sécurité au niveau des lignes). |
| `ANTHROPIC_API_KEY` | Clé API Anthropic pour les plans, rédactions, réécritures et analyses. Serveur uniquement. |
| `ANTHROPIC_MODEL` | Modèle Claude utilisé pour les plans et la rédaction. Valeur par défaut dans `.env.example`. |
| `ENCRYPTION_KEY` | 32 octets aléatoires en base64 (`openssl rand -base64 32`). Chiffre les identifiants CMS avant stockage. La perdre rend les connexions enregistrées illisibles. |
| `NEXT_PUBLIC_SITE_URL` | URL publique de l'application (e-mails de connexion et redirections). `http://localhost:3000` en développement. |

## Fonctionnalités optionnelles

| Variable | Fonctionnalité | Remarques |
|---|---|---|
| `GOOGLE_AI_API_KEY`, `GOOGLE_IMAGE_MODEL` | Images de couverture et dans le texte | Sans la clé, la génération d'images échoue avec une erreur ; le reste fonctionne. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Opportunités Google Search Console | Client OAuth ; ajoutez `<site>/api/gsc/callback` comme URI de redirection autorisée. |
| `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM` | E-mails d'invitation d'équipe | Par défaut le SMTP Gmail/Google Workspace avec un mot de passe d'application ; tout serveur SMTP convient. |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_ESSENTIEL`, `STRIPE_PRICE_COMPLET` | Abonnements | Créez deux prix mensuels récurrents dans Stripe et un webhook `<site>/api/stripe/webhook` avec les événements `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`. |
| `SUPABASE_SERVICE_ROLE_KEY` | Webhook Stripe (pas de session utilisateur) | **Secret serveur.** Jamais dans `NEXT_PUBLIC_*`, jamais dans le dépôt. |

## Rotation de clé

Pour changer `ENCRYPTION_KEY` sans perdre les identifiants stockés :

1. Mettez la nouvelle clé dans `ENCRYPTION_KEY` et l'ancienne dans `ENCRYPTION_KEY_OLD` (séparées par des virgules s'il y en a plusieurs).
2. Dans votre propre terminal (jamais sur l'application déployée), définissez `SUPABASE_SERVICE_ROLE_KEY` et lancez `npm run rotate-key`.
3. Retirez `ENCRYPTION_KEY_OLD` et `SUPABASE_SERVICE_ROLE_KEY` de cet environnement.

## Notes de sécurité

- Gardez les clés de service côté serveur. Si une clé fuite (même dans un commit supprimé ensuite), **révoquez-la** : l'effacer du code ne suffit pas.
- Les requêtes sortantes vers des adresses fournies par l'utilisateur (sites CMS, pages à lire) passent par une protection qui bloque les plages réseau internes.
- Le dépôt utilise le secret scanning de GitHub avec push protection, et la CI lance gitleaks à chaque pull request.
