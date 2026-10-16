
Setting up the boilerplate for local development is quick, only takes a few commands and you should have a demo site up and running. Setting up the Cloudflare account and resources would take around ~10 minutes.

## Prerequisites

- **Node.js 18+** — [download](https://nodejs.org/)
- **Cloudflare account** — [sign up](https://dash.cloudflare.com/sign-up) (free tier is fine)

## Installation

```bash
git clone https://github.com/scwxian/jss-astro/ my-store
cd my-store
npm install
```

This installs Astro 7, the Cloudflare adapter, nanostores, MDX support, and dev tooling (Vitest, MSW, wrangler).

## First development run

```bash
npm run dev -- --host
```

- `--host` exposes the dev server to your network — useful for testing on mobile devices over WiFi.
- The site should load at `http://localhost:4321` *(or the port Astro picks)*.
- You'll see a demo store with placeholder products and sample pages.

**What's running**: Astro dev server with Hot Module Replacement. No Cloudflare bindings active — it's running static pages only. Actions and server-side features need Cloudflare resources configured (see [[Configuration]]).

## What you'll see on first run

- **Home page** — split into "sections" to showcase different section layouts from `/styles/section-layouts/` dir
- **Shop Hub pages** — Paginated product grid with demo products (`/shop/`, `/shop/[category]/`)
- **Blog** — Sample posts at `/blog/`, browsable by category and author
- **Product pages** — Sample MDX products at `/products/{slug}`
- **Checkout** — Functional form at `/checkout` (won't complete without payment gateway keys)
- **Static pages** — About, FAQ, Privacy Policy, Terms, etc.

The demo uses placeholder content from:
- `src/content/products/*.mdx` — replace with real products
- `src/content/blog/*.mdx` — replace with real blog posts
- `src/features/faq/faq.json` — replace with real FAQs
- `src/features/shared/siteInfo.js` — replace with your store info

> [!NOTE]
> The QuickViewModal will always never work on first try on the dev server. Meaning when you first go to `/shop/` and click on a product card, you will see the modal pop up for a moment then a full page load will happen instantly. I found this as standard Astro's dev server behavior cause some files/JS are lazy-loaded, the final built server won't have this behavior.

## Build & preview with Cloudflare Workers

To test the full stack (including Actions, KV, D1):

```bash
npx astro build && npx wrangler dev
```

This builds the static site and runs it through the Cloudflare Workers runtime. Requires Cloudflare resources to be provisioned first — see [[Configuration]].

## Next steps

1. **[[Configuration]]** — Set up `siteInfo.js`, Cloudflare resources, environment variables
2. **[[Customization Checklist]]** — Step-by-step guide to make the store yours
3. **[[Product Catalog]]** — Add your products as MDX files
4. **[[Deployment]]** — Push to production
