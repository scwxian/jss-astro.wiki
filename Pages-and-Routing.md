
All pre-built pages, their routes, and the layout system. For SEO tag generation and structured data (`Meta.astro`, `Schema.astro`), see [[SEO and Metadata]].

The boilerplate is static-first, with `output: "static"` in `astro.config.mjs` — pages are pre-rendered at build time by default. Pages marked **Dynamic** in the table below set `prerender = false` to run on Cloudflare Workers at request time.

## Shipped pages

| Page | Route | Layout | Type | Description |
|------|-------|--------|------|-------------|
| Home | `/` | StandardLayout | Static | Landing page with Bento showcase |
| Shop (All) | `/shop/` | ShopLayout | Static | Paginated product grid, infinite scroll |
| Shop (Category) | `/shop/{category}/` | ShopLayout | Static | Category-filtered grid |
| Shop (Subcategory) | `/shop/{category}/{subcategory}/` | ShopLayout | Static | Subcategory-filtered grid |
| Product Detail | `/products/{slug}` | StandardLayout | Static | Full product page with variants, add-to-cart |
| Checkout | `/checkout` | CheckoutLayout | Static | Two-lane checkout form |
| Subscription Checkout | `/checkout/subscription` | CheckoutLayout | Static | Subscription-specific checkout |
| Checkout Success | `/checkout/success` | BlankLayout | Dynamic | Post-payment confirmation with order polling |
| Checkout Failure | `/checkout/failure` | BlankLayout | Static | Payment failure page |
| About | `/about` | StandardLayout | Static | About page |
| FAQ | `/faq` | StandardLayout | Static | JSON-driven FAQ with tabs |
| Blog Hub | `/blog/` | BlogLayout | Static | Paginated post grid, category nav |
| Blog Category | `/blog/category/{category}/` | BlogLayout | Static | Category-filtered posts |
| Blog Author | `/blog/author/{author}/` | StandardLayout | Static | Author profile + their posts |
| Blog Post | `/blog/{slug}/` | StandardLayout | Static | Full post with FAQ + related posts |
| Webhooks | `/api/webhooks/*` | N/A | Dynamic | Webhooks API Endpoints |
| Links | `/links` | BlankLayout | Static | External links hub |
| Privacy Policy | `/privacy-policy` | StandardLayout | Static | Legal |
| Terms of Use | `/terms-of-use` | StandardLayout | Static | Legal |
| Refund & Return | `/refund-return-policy` | StandardLayout | Static | Legal |
| Shipping Policy | `/shipping-policy` | StandardLayout | Static | Legal |
| 404 | `/404` | BaseLayout | Static | Custom 404 page |



## Layout hierarchy

```
BaseLayout.astro
  └── Meta.astro           # <head>: SEO tags, OG, Twitter, favicons
  └── Schema.astro         # JSON-LD structured data
  └── ClientRouter         # View transitions
  └── Fonts                # Astro font providers
      │
      ├── StandardLayout.astro
      │     └── Header.astro  (or SimpleHeader for checkout pages)
      │     └── Footer.astro
      │     └── CartButton + CartPopover
      │     └── AnnouncementBanner (if configured)
      │     └── <slot />
      │
      ├── ShopLayout.astro (extends StandardLayout)
      │     └── CollectionCategoryNav
      │     └── CollectionSubCategoryNav
      │     └── FAQ accordion
      │
      ├── BlogLayout.astro (extends StandardLayout)
      │     └── Blog banner + CollectionCategoryNav
      │     └── CollectionHubWrapper grid of BlogCard
      │
      └── BlankLayout.astro
            └── <slot />  (no header, footer, or cart)
```


| Layout | Builds on | Adds |
|--------|-----------|------|
| `BaseLayout` | (root) | `<head>` (Meta + Schema), fonts, `ClientRouter`, global CSS |
| `StandardLayout` | `BaseLayout` | Header, Footer, Cart, overlays, `<slot/>` |
| `ShopLayout` | `StandardLayout` | Category nav sidebar, subcategory nav, FAQ accordion |
| `BlogLayout` | `StandardLayout` | Blog banner, category nav, post grid, hero post |
| `BlankLayout` | `BaseLayout` | `<slot/>` only — no header (or `SimpleHeader` on checkout), footer, or cart. Used for `/checkout/*` pages *(wrapped by CheckoutLayout.astro)* and the `/links/` page. |


### Layout modules

**Directory**: `src/layouts/modules/`

| Module | Purpose |
|--------|---------|
| `Header.astro` | Main header with navigation links |
| `SimpleHeader.astro` | Clean header for specific pages (e.g., `/checkout/*` and `/links/`) |
| `Footer.astro` | Site footer with legal links, socials, copyright |
| `Meta.astro` | `<head>` tag generation (title, OG, Twitter, favicons, robots) |
| `Schema.astro` | JSON-LD `@graph` with Organization, WebSite, WebPage, BreadcrumbList |

See [[SEO and Metadata]] for full Meta + Schema documentation.


## Route details

Each route type is documented in its feature's page:

- **Product pages** (`/products/[slug]`) → [[Shop and Product UI]]
- **Shop pagination** (`/shop/[...]`) → [[Collections System]]
- **Blog routes** (`/blog/[...]`) → [[Blog System]]
- **Checkout routes** (`/checkout`) → [[Cart and Checkout]]
- **API webhooks** (`/api/webhooks/*`) → [[Payment Gateways and Post-Purchase]]

## View transitions

Enabled via `<ClientRouter />` in `BaseLayout`. SPA-like cross-fade between pages without full reloads. Falls back to standard navigation when JavaScript is disabled.

> [!CAUTION]
> I notice that Astro's View Transitions and `<ClientRouter />` can cause some client-side interactions to break or not work when navigating between pages but works after full page reloads.
>
> Same with the advice in QVM — always check your client-side interactions if they work after normal page navigation. If it doesn't work the first time, try reloading the dev server. 

---

## Key files

| File | Purpose |
|------|---------|
| `layouts/BaseLayout.astro` | Root layout |
| `layouts/StandardLayout.astro` | Full layout (most pages) |
| `layouts/ShopLayout.astro` | Collection pages layout |
| `layouts/BlogLayout.astro` | Blog hub/category layout |
| `layouts/BlankLayout.astro` | Minimal layout |
| `layouts/modules/Header.astro` | Main header |
| `layouts/modules/SimpleHeader.astro` | Checkout header |
| `layouts/modules/Footer.astro` | Site footer |
| `pages/index.astro` | Home page |
| `pages/products/[slug].astro` | Product detail |
| `pages/shop/[...page].astro` | All products |
| `pages/shop/[category]/[...page].astro` | Category page |
| `pages/shop/[category]/[subcategory]/[...page].astro` | Subcategory page |
| `pages/blog/[...page].astro` | Blog hub |
| `pages/blog/[slug].astro` | Blog post |
| `pages/blog/category/[category]/[...page].astro` | Blog category |
| `pages/blog/author/[author].astro` | Blog author |
| `pages/checkout.astro` | Checkout form |
| `pages/checkout/success.astro` | Order confirmation |
| `pages/checkout/failure.astro` | Payment failure |
| `pages/checkout/subscription.astro` | Subscription checkout |
| `pages/api/webhooks/chip-in.ts` | Chip-in webhook |
| `pages/api/webhooks/stripe.ts` | Stripe webhook |


## Next: [[SEO and Metadata]]
