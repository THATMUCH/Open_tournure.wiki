# Démarrage

🇬🇧 [English version](Getting-started)

Cette page lance Tournure sur votre ordinateur en une dizaine de minutes.

## Prérequis

- **Node.js 22 ou plus récent** (voir `.nvmrc`) et npm.
- Un projet **Supabase** (l'offre gratuite suffit) : https://supabase.com
- Une **clé API Anthropic** : https://console.anthropic.com

Les services optionnels (Stripe, Google OAuth, SMTP, Google AI pour les images) sont décrits dans [Configuration](FR-Configuration).

## 1. Récupérer le code

```bash
git clone https://github.com/THATMUCH/Open_tournure.git
cd Open_tournure
npm ci
```

Aucun jeton d'accès ni registre privé n'est nécessaire.

## 2. Créer le projet Supabase

1. Créez un projet dans Supabase.
2. Ouvrez **SQL Editor** et exécutez tous les fichiers de `supabase/migrations/`, dans l'ordre des noms (`0001_init.sql`, `0002_...`, etc.). Certains numéros apparaissent deux fois (par exemple `0007_*`) : gardez l'ordre alphabétique.
3. **Authentication > URL Configuration** : mettez `http://localhost:3000` en *Site URL* et ajoutez `http://localhost:3000/auth/callback` dans *Redirect URLs*.
4. **Project Settings > API** : copiez l'URL du projet et la clé `anon`.

## 3. Configurer l'environnement

```bash
cp .env.example .env.local
openssl rand -base64 32   # à coller dans ENCRYPTION_KEY
```

Renseignez au minimum `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `ANTHROPIC_API_KEY`, `ENCRYPTION_KEY` et `NEXT_PUBLIC_SITE_URL`. Ne commitez jamais `.env.local`.

## 4. Lancer

```bash
npm run dev      # http://localhost:3000
```

Ouvrez l'application, saisissez votre e-mail, cliquez sur le lien magique reçu, créez votre premier site à partir de son adresse web, puis rédigez votre premier article.

## Scripts utiles

| Commande | Rôle |
|---|---|
| `npm run dev` | Serveur de développement |
| `npm run build` / `npm start` | Build et serveur de production |
| `npm run lint` | ESLint |
| `npm run typecheck` | Vérification TypeScript |
| `npm test` | Tests unitaires (Vitest) |
| `npm run rotate-key` | Rechiffre les secrets stockés avec une nouvelle `ENCRYPTION_KEY` (voir [Configuration](FR-Configuration)) |

## Dépannage

- *Le lien magique redirige vers la mauvaise adresse* : vérifiez *Site URL* et *Redirect URLs* dans Supabase, ainsi que `NEXT_PUBLIC_SITE_URL`.
- *Un changement de `NEXT_PUBLIC_*` n'a aucun effet* : ces valeurs sont figées au build ; relancez `npm run dev` ou refaites le build.
- *La génération d'images renvoie une erreur* : elle demande `GOOGLE_AI_API_KEY` ; le reste fonctionne sans.
