# Déploiement

🇬🇧 [English version](Deployment)

Tournure est une application Node.js classique. Elle tourne sur tout hébergeur capable d'exécuter Node.js 22+ (VPS, PaaS, plateforme de conteneurs) derrière HTTPS.

## Check-list

1. Projet **Supabase** créé et **toutes les migrations appliquées** dans l'ordre (`supabase/migrations/`). Appliquez les nouvelles migrations *avant* de déployer une nouvelle version.
2. **Variables d'environnement** renseignées (voir [Configuration](FR-Configuration)). Les valeurs `NEXT_PUBLIC_*` doivent exister **au moment du build**.
3. **URLs Supabase Auth** : mettez votre URL publique en *Site URL* et ajoutez `https://<votre-domaine>/auth/callback` dans *Redirect URLs*.
4. **HTTPS** devant l'application (reverse proxy ou plateforme).

## Build et exécution

```bash
npm ci
npm run build
npm start          # écoute sur PORT (3000 par défaut)
```

Utilisez Node.js 22 ou plus sur l'hébergeur : choisissez-le dans les réglages de la plateforme, pas seulement dans `package.json`.

## Docker (exemple)

Une image multi-étapes minimale convient très bien. Passez les valeurs `NEXT_PUBLIC_*` en **arguments de build** et les secrets en variables d'environnement **d'exécution** :

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG NEXT_PUBLIC_SUPABASE_URL
ARG NEXT_PUBLIC_SUPABASE_ANON_KEY
ARG NEXT_PUBLIC_SITE_URL
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app ./
EXPOSE 3000
CMD ["npm", "start"]
```

## Reverse proxy et délais

Rédiger un article peut prendre plus d'une minute et la réponse est diffusée en streaming. Vérifiez que votre proxy :

- ne met pas en mémoire tampon les réponses en streaming, et
- a un délai de lecture bien supérieur à deux minutes.

La production en lot envoie un battement toutes les 5 secondes pour garder la connexion ouverte ; si des coupures surviennent malgré tout, allongez le délai de lecture du proxy.

## Un seul processus

Quelques petits caches en mémoire (par exemple Search Console) sont propres à chaque processus. Un seul processus Node, ou plusieurs si un échec de cache est acceptable, convient. L'export `maxDuration` de certaines routes est une indication pour les plateformes serverless et n'a aucun effet sur un serveur Node classique.

## Mise à jour

1. Sauvegardez votre base de données.
2. Récupérez la nouvelle version et lisez les notes de version.
3. Appliquez les nouvelles migrations.
4. `npm ci && npm run build`, puis redémarrez.

## Webhook Stripe (si vous utilisez les abonnements)

Créez le point de terminaison `https://<votre-domaine>/api/stripe/webhook` et copiez son secret de signature dans `STRIPE_WEBHOOK_SECRET`. Les événements sont listés dans [Configuration](FR-Configuration).
