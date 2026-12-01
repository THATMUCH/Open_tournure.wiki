# Deployment

🇫🇷 [Version française](FR-Deployment)

Tournure is a standard Node.js application. It runs on any host that can run Node.js 22+ (a VPS, a PaaS, a container platform) behind HTTPS.

## Checklist

1. **Supabase** project created and **all migrations applied** in order (`supabase/migrations/`). Apply new migrations *before* deploying a new version.
2. **Environment variables** set (see [Configuration](Configuration)). `NEXT_PUBLIC_*` values must exist **at build time**.
3. **Supabase Auth URLs**: set *Site URL* to your public URL and add `https://<your-domain>/auth/callback` to *Redirect URLs*.
4. **HTTPS** in front of the app (reverse proxy or platform).

## Build and run

```bash
npm ci
npm run build
npm start          # listens on PORT (default 3000)
```

Use Node.js 22 or newer on the host: select it in your platform's settings, not only in `package.json`.

## Docker (example)

A minimal multi-stage image works well. Pass the `NEXT_PUBLIC_*` values as **build arguments** and the secrets as **runtime** environment variables:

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

## Reverse proxy and timeouts

Drafting an article can take more than a minute and the response is streamed. Make sure your proxy:

- does not buffer streamed responses, and
- has a read timeout comfortably above two minutes.

Batch production sends a heartbeat every 5 seconds to keep the connection open; if cuts still occur, raise the proxy read timeout.

## Run a single process

A few small in-memory caches (for example Search Console) are per process. A single Node process, or several processes where a cache miss is acceptable, is fine. The `maxDuration` export in some route files is a hint for serverless platforms and has no effect on a plain Node server.

## Updating

1. Back up your database.
2. Pull the new version, read the release notes.
3. Apply new migrations.
4. `npm ci && npm run build`, then restart.

## Stripe webhook (if you use subscriptions)

Create the endpoint `https://<your-domain>/api/stripe/webhook` and copy its signing secret to `STRIPE_WEBHOOK_SECRET`. See [Configuration](Configuration) for the events.
