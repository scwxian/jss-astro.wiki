
## Checkout Issues

### Checkout fails with "Unknown gateway" error

**Cause(s)**: 
* `ACTIVE_ONETIME_GATEWAY` or `ACTIVE_SUBSCRIPTION_GATEWAY` env var is not set or has an invalid value.
* Missing or invalid API keys.

**Fix**:
- Check `.dev.vars` (local) or Cloudflare Dashboard (production)
- Check if keys are set in .env
- See [[Configuration]] §3 for full env var reference

### Order status stays "pending" after payment

**Cause**: Webhook not received or signature verification failed.

**Fix**:
- Verify webhook endpoint URL is correct in the payment provider's dashboard
- Verify webhook secret keys: `CHIPIN_WEBHOOK_PUBLIC_KEY` or `STRIPE_WEBHOOK_SECRET`
- Check Cloudflare Worker logs for webhook errors
- Test webhook manually using provider's test mode
- See [[Payment Gateways and Post-Purchase]] webhook section

### "Duplicate submission" error (409 CONFLICT)

**Cause**: Idempotency lock detected a duplicate checkout. User may have refreshed or used the back button.

**Fix**:
- This is expected behavior — the lock prevents double charges
- User should wait for the success page to load
- If stuck, clear KV lock manually or wait for TTL expiry (5 minutes)
- See [[Cart and Checkout]] idempotency lock section

## Product Issues

### Products not showing on shop pages

**Cause**: Category schema enum doesn't match product categories, or products have `draft` status.

**Fix**:
- Check `categorySchema` enum in `content.config.ts` — values must match product frontmatter `category` field
- Check product `status` field — `draft` products are hidden from collections
- Run `npm run dev` and check the terminal for collection errors
- See [[Product Catalog]]

### Product prices showing wrong values

**Cause**: Variant prices are in cents, display divides by 100. Possible mismatch.

**Fix**:
- All prices in MDX frontmatter must be in integer cents (`$45.00` = `4500`)
- Check `basePrice` and variant `price` fields are integers
- Verify `formatPrice` utility in `shared/scripts/utils.js`
- See [[Calc Engine]] and [[Product Catalog]]

### Variant selector not showing all options

**Cause**: Variant group or choice names are empty, or SKU suffix conflicts.

**Fix**:
- Check `priceVariantGroups` array structure in product MDX
- Each variant group must have a `name` and at least one variant with `name` and `skuSuffix`
- SKU suffixes must be unique within a product
- See [[Product Catalog]] variant system

### Images not loading

**Cause**: Images referenced in MDX don't exist in R2 bucket, or `remotePatterns` is missing.

**Fix**:
- Verify image files exist in R2: `products/{slug}/{filename}`
- Check `remotePatterns` in `astro.config.mjs` includes `assets.{domain}`
- Use `getAssetUrl()` not hardcoded URLs
- See [[Assets and Images]]

### Live stock always shows "Out of stock" / "Unavailable"

**Cause**: a `stockCheckRequired` product with no provider configured, or a missing `BASEROW_TABLE_ID` / token.

**Fix**:
- Set `BASEROW_TABLE_ID` in `providers/baserow.adapter.ts` and `BASEROW_API_TOKEN` in `.env` / `.dev.vars`
- Confirm `ACTIVE_STOCK_PROVIDER` matches a registered provider
- The action fails closed, so any provider error surfaces as `unavailable`
- See [[Shop and Product UI#live-stock]]

## Blog Issues

### Blog post component doesn't render

**Cause**: An MDX component isn't in the `/blog/` auto-import scope.

**Fix**:
- Blog MDX auto-imports `BlogpostImage`, `BlogpostVideo`, and `BlogProductList` — use them without `import` lines
- New shared component? Add its path to the `/blog/` scope in `astro.config.mjs`, before `mdx()`
- See [[Blog System]]

## Database Issues

### D1 errors: "no such table: orders"

**Cause**: Migrations not run.

**Fix**:
```bash
npx wrangler d1 execute DB --file=src/db/migrations/0001_create_orders_table.sql
```
- Verify D1 database exists in Cloudflare Dashboard
- Check `wrangler.jsonc` has correct `database_id`
- See [[Configuration]] §2

### Type errors with D1 bindings

**Cause**: `worker-configuration.d.ts` is outdated.

**Fix**:
```bash
npm run generate-types
```
- Run after any schema change or after initial setup
- See [[Cart and Checkout]] D1 section


## Build Issues

### Build fails with "import.meta.env" errors

**Cause**: Environment variable schema validation failed.

**Fix**:
- Check `astro.config.mjs` `env.schema` — all required secrets must be set
- For local dev, ensure `.dev.vars` exists with all required values
- Optional vars won't cause failures if marked `optional: true`
- See [[Configuration]] §3

## Quick View Issues

### Quick view modal shows blank content

**Cause**: innerHTML injection failed, or the fetched page HTML doesn't contain expected selectors.

**Fix**:
- `QuickViewModal` fetches `/products/{slug}` and extracts content via selector
- Verify the product page exists and renders correctly when accessed directly
- Web Components injected via innerHTML must self-initialize (customElements.define pattern)
- See [[Shop and Product UI]] QuickViewModal section

## Diagnostic Commands

```bash
# Reinstall dependencies
rm -rf node_modules && npm install

# Run TypeScript type check
npx astro check

# Generate Cloudflare binding types
npm run generate-types

# Run D1 migration
npx wrangler d1 execute DB --file=src/db/migrations/0001_create_orders_table.sql

# Build check (without deploying)
npx astro build

# Test single run
npm run test:run

# Test with coverage
npm run test:coverage

# List wrangler deployments
npx wrangler deployments list

# View wrangler logs (production)
npx wrangler tail
```


## Still stuck?

1. Check the relevant wiki page for detailed documentation
2. Search existing issues on the repo
3. Open a new issue with:
   - Error message (full text)
   - Steps to reproduce
   - Environment (Node.js version, OS, browser)
   - Relevant sample of code 
