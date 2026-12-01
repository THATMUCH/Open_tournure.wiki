# Architecture

🇬🇧 [English version](Architecture)

## Pile technique

- **Next.js 15** (App Router) et **React 19**, TypeScript.
- **Supabase** : Postgres, Auth (lien magique), sécurité au niveau des lignes (RLS).
- **SDK Anthropic** (Claude) pour les plans, la rédaction en streaming, les réécritures et les analyses.
- Éditeur riche **Tiptap**, **marked** et **docx** / **pdf-lib** pour les exports.
- **Stripe** (Checkout, portail client, webhook) pour les abonnements optionnels.
- **next-intl** pour les langues de l'interface (voir [Contribuer et i18n](FR-Contributing-and-i18n)).
- **Vitest** pour les tests ; ESLint et `tsc` en CI.

## Organisation du dépôt

```
app/
  (app)/                 écrans connectés : tableau de bord, sites, articles, contenu, opportunités,
                         connexions, équipe, compte, abonnement
  api/                   routes serveur : articles (plan, rédaction, réécriture, export, publication),
                         profils, stratégie, opportunités, connexions, équipe, gsc, stripe, compte
  connexion/, auth/      page de connexion et retour du lien magique
components/              composants d'interface (atomes, molécules, organismes, coque, panneau SEO)
lib/
  prompts.ts             contexte de marque injecté dans chaque génération
  seo.ts                 score SEO et détection des passages génériques
  ai.ts                  client de modèle et aides au streaming
  credits.ts, plans.ts   quotas (articles, images, analyses) et limites des forfaits
  crypto.ts              chiffrement AES-256-GCM des identifiants CMS
  safe-fetch.ts, net-guard.ts   protection SSRF des requêtes sortantes
  wordpress.ts, sanity.ts       connecteurs CMS
  supabase/              clients navigateur, serveur et admin
  stores/                état côté client (zustand)
supabase/migrations/     schéma, fonctions de quotas, sécurité par lignes
tests/                   tests unitaires
scripts/                 scripts de maintenance (rotation de clé)
middleware.ts            rafraîchissement de session et redirection de connexion
```

## Parcours d'une requête

1. `middleware.ts` rafraîchit la session Supabase (jetons vérifiés localement) et redirige les anonymes vers la page de connexion. Les routes d'API répondent avec leurs propres codes.
2. Les pages sont des composants serveur qui lisent via le client serveur Supabase ; la RLS limite les données au compte et à l'équipe de l'utilisateur connecté.
3. Les routes d'API valident l'entrée avec Zod, vérifient le quota **avant** le travail et le consomment **après** le succès, uniquement côté serveur.
4. Les longues rédactions sont diffusées en streaming ; la production en lot envoie un battement pour éviter la coupure par les proxys.

## Modèle de données (aperçu)

Comptes (forfait, statut d'abonnement, quotas mensuels), profils de marque (sites), articles avec statuts (`brouillon`, `brouillon_cms`, `planifie`, `publie`), images, textes pour les réseaux sociaux, connexions CMS (identifiants chiffrés), membres et invitations d'équipe, opportunités de contenu, sujets de stratégie. Le schéma fait foi : lisez `supabase/migrations/`.

## Sécurité

- Les secrets restent côté serveur ; le navigateur ne voit que `NEXT_PUBLIC_*`.
- Les identifiants CMS sont chiffrés en AES-256-GCM avant stockage, avec une rotation de clé documentée.
- Le HTTP sortant passe par `safeFetch` ; les redirections après connexion passent par une vérification dédiée.
- Les quotas et limites de forfait sont appliqués par des fonctions SQL, pas seulement par l'interface.

## Langues

Deux notions de langue sont indépendantes :

- **Langue de l'interface** (textes, e-mails) : catalogues `messages/<locale>.json`.
- **Langue du contenu** (articles générés) : réglage par site qui choisit les prompts, la formule de lisibilité et les règles SEO.

Voir les tickets i18n de la [feuille de route](FR-Roadmap) pour l'avancement.
