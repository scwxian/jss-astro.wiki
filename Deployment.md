
The boilerplate works with the `@astro/cloudflare` adapter by default, meaning that it's tied to a serverless infra. 

I'm not sure how swappable are Astro's Adapters *(ex: Cloudflare -> Netlify)*, so if anyone knows, feel free to let me know how that procees looks like and I'll update this page accordingly.

> [!NOTE] 
> **Note on serverless -> server**
> If you want to convert this boilerplate to build only then pair with a standard VPS (separated FE + BE stack): 
> 1. Finding the Cloudflare-specific or Astro Actions code:
>     * Server funcs in `src/actions/index.ts`
>     * Files importing `env` from `cloudflare:workers` — these access D1, KV, and `waitUntil`
>     * Files with `prerender = false` (webhooks + success page)
> 2. Replace the Cloudflare bindings with standard infra:
>     * `env.DB` (D1) → PostgreSQL / MySQL
>     * `env.IDEMP_CHKOUT_KV`, `env.NOTIFY_DEDUP_KV` → Redis/PostgresQL
>     * KV-backed sessions → cookie-based session store
>     * `cfContext.waitUntil()` → `await`
>     * Swap `@astrojs/cloudflare` for `@astrojs/node`, remove `wrangler.jsonc` + `worker-configuration.d.ts`
> 3. Cleanup and update the code:
>     * Update `astro.config.mjs` (e.g., remove adapter options, remove sanitizeName func, etc)
>     * Update `package.json` to remove redundant packages and commands
>     * Migrate client-side `actions.xxx()` calls in `.js` files to standard `fetch()` calls to your new API
>
> Other client-side scripts can probably stay the same. It's not a comprehensive step-by-step but it should give a good overview on what to do.

The rest of the page assumes that you're good to use Cloudflare adapter for deployment.

## Prerequisites

All Cloudflare resources must be provisioned before deployment:

- [ ] 3 KV namespaces (SESSION, IDEMP_CHKOUT_KV, NOTIFY_DEDUP_KV) — IDs in `wrangler.jsonc`
- [ ] 1 D1 database (DB) — ID in `wrangler.jsonc`, migrations run
- [ ] (Optional) 1 R2 bucket (ASSETS) — name in `wrangler.jsonc`
- [ ] Environment variables set in production (Cloudflare Dashboard or wrangler CLI)
- [ ] `npm run generate-types` completed

See [[Configuration]] §2-3 for setup.

## Deployment options

### Option 1: Cloudflare Dashboard
***(recommended if you don't want to bother with DevOps stuff)***

1. Push repo to GitHub
2. Go to **Cloudflare Dashboard → Compute → Workers & Pages → Create**
3. Connect GitHub repo
4. Configure build settings:
   - **Build command**: `npx astro build`
   - **Deploy command**: `npx wrangler deploy`
   - **Root Dir**: `/`
   - **Framework preset**: Astro (or custom)
5. Add environment variables in **Settings → Variables & Secrets**
6. Deploy — auto-deploys on every push to the configured branch

> [!NOTE]
> You'll need to also decide and configure how you'd like to split the dev/prod deployment *(e.g., Separate workers or same worker but with "Build for non-production branches" enabled)*


### Option 2: Wrangler CLI

1. Log in: `npx wrangler login`
2. Set env vars: `wrangler secret put`.
3. Build: `npx astro build`
4. Deploy: `npx wrangler deploy`

```bash
npx astro build && npx wrangler deploy
```

Preview before deploying:
```bash
npx astro build && npx wrangler dev
```

### Option 3: GitHub Actions (or CD equivalent)

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 18
      - run: npm ci
      - run: npm run build
      - uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CF_API_TOKEN }}
```

---

## Key files

| File | Purpose |
|------|---------|
| `wrangler.jsonc` | Cloudflare project + bindings config |
| `astro.config.mjs` | Build settings, env schema, adapter config |
| `package.json` | Build + deploy scripts |


## Next: [[Testing]]
