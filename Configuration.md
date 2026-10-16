
The complete configuration reference, covers every file you need to edit and every environment variable to set.

## Overview

Configuration is spread across 4 files + Cloudflare dashboard:

| File | What it controls |
|------|-----------------|
| `src/features/shared/siteInfo.js` | Store identity, business info, shipping, SEO |
| `wrangler.jsonc` | Cloudflare project name, KV/D1/R2 bindings |
| `astro.config.mjs` | Build settings, fonts, images, sessions, env schema |
| `.dev.vars` / `.env` | Secret keys for payment gateways, webhooks, notifications. Should mirror each other. |


## 1. Site Info (`siteInfo.js`)

**File**: `src/features/shared/siteInfo.js`

This is the single source of truth for your store/project's identity. Every page, schema, and notification reads from here.
The idea is that this allows you to edit your business details at one place, and it should update everywhere, making life easy as you add more content.

```js
export const siteInfo = {
  name: "Your Store Name",          // Display name across site
  url: "https://yoursite.com/",     // Production URL with trailing slash
  domain: "yoursite.com",           // Domain for R2 asset URLs
  description: "...",               // Meta description fallback
  logo: "https://yoursite.com/meta-assets/logo.png",
  image: "https://yoursite.com/meta-assets/cover-image.png",
  socialShareImage: "https://yoursite.com/meta-assets/social-share-image.webp",
  businessName: "Your Store Name",  // Legal/business name for schema
  address: {                        // Used in Schema.org, legal pages
    streetAddress: "123 Example Street, Suite 100",
    locality: "Springfield",
    postalCode: "12345",
    region: "Illinois",
    country: "US",
  },
  email: "hello@yoursite.com",
  phone: "+1-555-123-4567",
  whatsapp: "15551234567",
  socials: {
    instagram: "https://www.instagram.com/yourstore",
    facebook: "https://www.facebook.com/yourstore",
    twitter: "https://twitter.com/yourstore",
    tiktok: "https://www.tiktok.com/@yourstore",
  },
  defaultCurrency: "USD",           // ISO 4217 currency code
  shippingDestinations: ["US", "CA"], // ISO 3166 country codes
  companyProfiles: {                 // → Schema.org sameAs + Wikidata identifier
    linkedin: "https://www.linkedin.com/company/yourstore/",
    googleBusiness: "https://maps.app.goo.gl/...",
    wikidata: "https://www.wikidata.org/wiki/Q000000",
  },
  foundingDate: "2025",
  slogan: "Quality products, fair prices",
  knowsAbout: ["Online Retail", "E-commerce"],
  keywords: "online store, ...",    // Meta keywords
  legalBusinessName: "YOUR STORE NAME LLC",
  legalBusinessAddress: "...",
  legalBusinessRegNo: "123456789",  // → company registration in org schema
};

// Maps ISO country codes to full names for Schema.org
export const countryCodeMap = {
  US: "United States",
  CA: "Canada",
  MY: "Malaysia",
  SG: "Singapore",
};

// Deduped social + company-profile URLs for Schema.org sameAs
export const orgSameAs = [...Object.values(siteInfo.socials), ...Object.values(siteInfo.companyProfiles)].filter(Boolean);
```

**About the hub SEO files**: shop and blog hub SEO live outside `siteInfo.js` now:
* `src/features/shop/shopHubSEO.js` — `/shop/`, `/shop/[category]/`, `/shop/[category]/[subcategory]` metadata (`pageSubtitle` + `moreInfo`).
* `src/features/blog/blogHubSEO.js` — `/blog/` and `/blog/category/*` metadata (`pageTitle` + `pageSubtitle`).

**Why**: keeping hub SEO in one place makes it easy to see the keywords you're targeting and adjust them in one spot. **Matching keys** must match the slug (`all`) plus each category/subcategory — values from the `categorySchema` enum in `content.config.ts` (shop) or post frontmatter (blog). See [[Product Catalog]] for category setup.


## 2. Cloudflare Resources

Create these in **Cloudflare Dashboard → Workers & Pages → KV / D1 / R2**:

| Resource | Type | Binding name | Purpose |
|----------|------|-------------|---------|
| Namespace 1 | KV | `SESSION` | HttpOnly session data (user PII) |
| Namespace 2 | KV | `IDEMP_CHKOUT_KV` | Checkout idempotency locks |
| Namespace 3 | KV | `NOTIFY_DEDUP_KV` | Alert notification rate limiting |
| Database | D1 | `DB` | Orders persistence |
| Bucket (optional) | R2 | `ASSETS` | User-uploaded content assets |


> The Cloudflare Worker that serves your site is provisioned **automatically** on first deploy. No manual Worker creation needed.

Copy the IDs into `wrangler.jsonc`:

```jsonc
{
  "name": "my-store",
  "kv_namespaces": [
    { "binding": "SESSION",         "id": "<your-kv-id-1>" },
    { "binding": "IDEMP_CHKOUT_KV", "id": "<your-kv-id-2>" },
    { "binding": "NOTIFY_DEDUP_KV", "id": "<your-kv-id-3>" }
  ],
  "d1_databases": [
    { "binding": "DB", "database_name": "my-store-db", "database_id": "<your-d1-id>" }
  ],
  "r2_buckets": [
    { "binding": "ASSETS", "bucket_name": "my-store-assets" }
  ]
}
```

Run migrations + generate TypeScript types:

```bash
npx wrangler d1 execute DB --file=src/db/migrations/0001_create_orders_table.sql
npm run generate-types
```

This creates the `orders` table and updates `worker-configuration.d.ts` with type-safe bindings.


## 3. Environment Variables

### Setup

```bash
cp .dev.vars.example .dev.vars
cp .env.example .env
```

- `.dev.vars` — local development secrets (gitignored)
- `.env` — production secrets (gitignored)

### Complete reference

> [!NOTE]
> I used Chip-in as the one-time payment gateway provider because their cheaper for me in my country/region. Stripe is still king for subscriptions (no cron jobs, yay~). Obviously, you can leave it alone until you've decided on your payment gateway, then update the env accordingly.


| Variable | Required | Controls | Breaks if missing |
|----------|----------|----------|-------------------|
| `ACTIVE_ONETIME_GATEWAY` | Yes | One-time payment provider (`chip-in`) | Checkout fails for one-time purchases |
| `CHIPIN_SECRET_KEY` | Yes (if Chip-in) | Chip-in API authentication | Chip-in checkout fails |
| `CHIPIN_BRAND_ID` | Yes (if Chip-in) | Chip-in brand identifier | Chip-in checkout fails |
| `CHIPIN_WEBHOOK_PUBLIC_KEY` | Yes (if Chip-in) | Webhook RSA signature verification | Order status not updated after payment |
| `ACTIVE_SUBSCRIPTION_GATEWAY` | Yes | Subscription provider (`stripe`) | Subscription checkout fails |
| `STRIPE_SECRET_KEY` | Yes (if Stripe) | Stripe API authentication | Stripe checkout fails |
| `STRIPE_PUBLISH_KEY` | Yes (if Stripe) | Stripe client-side SDK | Stripe Elements fail to load |
| `STRIPE_WEBHOOK_SECRET` | Yes (if Stripe) | Webhook signature verification | Order status not updated |
| `SITE_URL` | No | Production URL override (defaults to `siteInfo.url`) | Uses local/default URL |
| `MAKE_WEBHOOK_URL` | No | Post-purchase automation (Make.com) | Post-purchase workflows skipped |
| `MAKE_WEBHOOK_API_KEY` | No | Make.com API auth | Post-purchase workflows skipped |
| `POST_PURCHASE_GENERIC_URL` | No | Generic post-purchase webhook | Generic channel skipped |
| `POST_PURCHASE_BACKEND_URL` | No | Backend/CRM integration | Backend channel skipped |
| `GOOGLE_SCRIPT_WEBHOOK_URL` | No | Email notifications via Google Apps Script | Email notifications disabled |
| `NOTIFY_SECRET` | No | Alert notification auth | Alerts log but don't notify |
| `NOTIFY_SLACK_WEBHOOK_URL` | No | Slack alert notifications | Slack channel skipped |
| `NOTIFY_GENERIC_WEBHOOK_URL` | No | Generic alert webhook | Generic channel skipped |
| `ACTIVE_STOCK_PROVIDER` | No | Live-stock provider (`baserow`) | Live stock checks skipped |
| `BASEROW_API_TOKEN` | No (if Baserow) | Baserow API authentication | Live stock checks fail closed |

### Env var architecture

The template uses a **3-tier env var system** defined in `astro.config.mjs`:

| Tier | Location | Purpose | Access |
|------|----------|---------|--------|
| Build-time | `wrangler.jsonc` `vars` | Non-secret config | `import.meta.env` |
| Secrets | `astro.config.mjs` `env.schema` | Type-safe, validated secrets | `astro:env/server` |
| Local dev | `.dev.vars` | Local secret overrides | Read by wrangler |

All payment/webhook secrets go in tier 2 (Astro `envField`). The schema is defined in `astro.config.mjs` and provides type-safe access via `import { ACTIVE_ONETIME_GATEWAY } from "astro:env/server"`.


## 4. Product Categories

**File**: `src/content.config.ts`

Update the `categorySchema` enum to match your catalog:

```ts
export const categorySchema = z.enum([
  "products",      // Physical goods
  "digital",       // Digital downloads
  "subscriptions", // Recurring products
  "memberships",   // Membership plans
]);
```

Add or remove values as needed. These map to URL segments (`/shop/products/`, `/shop/digital/`, etc.) and must match `shopHubSEO` keys in `features/shop/shopHubSEO.js`.

See [[Product Catalog]] for full category + product setup.


## 5. Content

### Products

`.mdx` files in `src/content/products/`. Follow the existing templates:
- One-time Charge Products:
    - `generic-physical.mdx` — physical goods 
    - `generic-digital.mdx` — digital goods
- Subscription Products:
    - `generic-subscription-rolling.mdx` — rolling subscription 
    - `generic-subscription-recurring.mdx` — anchored subscription with no proration
    - `generic-membership.mdx` — anchored subscription product with proration

See [[Product Catalog]] for more details.

### FAQ

`src/features/faq/faq.json` — JSON array of categories, each with questions and answers:

```json
[
  {
    "category": "Shipping",
    "questions": [
      { "q": "How long does shipping take?", "a": "..." }
    ]
  }
]
```

### Blog

`.mdx` files in `src/content/blog/` with a full schema — title, SEO, summary, FAQ, dates, author, hero image, category, keywords, citations, draft flag, and read time. Authors come from `src/features/shared/team.data.js`. See [[Blog System]].


## 6. Styles

**File**: `src/features/shared/styles/custom/theme.css`

Site theme (colors, spacing, fonts, border-radius, shadows):

```css
:root {
  --color-primary: #your-color;
  --spacing-unit: 1rem;
  --border-radius: 8px;
  --serif-font: "Your Serif Font", serif;
  --sans-font: "Your Sans Font", sans-serif;
}
```

You can also do global overrides via `custom/custom-styles.css`, it loads last.

Or replace the entire style system — see [[Styles and Theming]].


## 7. Fonts

**File**: `astro.config.mjs`

Fonts are configured via Astro's font providers:

```js
fonts: [
  {
    provider: fontProviders.fontsource(),
    name: "Playfair Display",
    cssVariable: "--serif-font",
    weights: [400, 700],
    styles: ["normal"],
    fallbacks: ["Avenir Next", "Avenir", ...],
  },
  {
    provider: fontProviders.fontsource(),
    name: "Source Sans 3",
    cssVariable: "--sans-font",
    weights: [400, 700],
    ...
  },
],
```


## 8. Images and Remote Patterns

**File**: `astro.config.mjs`

```js
image: {
  remotePatterns: [
    { protocol: "https", hostname: `assets.${siteInfo.domain}` },
    { protocol: "https", hostname: "images.unsplash.com" },
    { protocol: "https", hostname: "placehold.co" },
  ],
},
```

Add any external image hosts your products use (CDN, Unsplash, etc.). Without this, Astro's `<Image>` component rejects remote URLs at build time.

See [[Assets and Images]] for full asset handling guide.


## 9. Session Cookie

**File**: `astro.config.mjs`

```js
session: {
  cookie: {
    name: "yoursite-session",  // Change to your store name
    secure: true,
    httpOnly: true,
    sameSite: "lax",
  },
  ttl: 15552000, // 180 days in seconds
},
```

Rename the cookie to match your site, I recommend keeping `httpOnly: true` and `secure: true` for PII security.

## Next: [[Customization Checklist]]
