
The complete directory tree with one-line descriptions explaining what the directory contains.

## Root

```
astro-ecom-template/
├── astro.config.mjs          # Astro config: adapter, integrations, fonts, images, env, sessions
├── package.json             
├── tsconfig.json             # TypeScript config + path aliases
├── worker-configuration.d.ts # Generated CF binding types (run `npm run generate-types`)
├── wrangler.jsonc            # Cloudflare: project name, KV/D1/R2 bindings
├── .dev.vars.example         # Template for local dev secrets
├── .env.example              # Template for production secrets
├── public/                   # Static files served as-is (favicons, manifest, pre-optimized)
├── src/                      # Application source
└── .docs/                    # AI agent documentation & external API references
```


## `src/` — Application Source

```
src/
├── actions/
│   └── index.ts             # Central Astro Actions registry (6 actions exported)
│
├── assets/
│   └── images/              # Local UI graphics (logos, structural images)
│
├── components/              # Reusable framework-agnostic UI components
│   ├── Accordion/           # Shared <accordion-list> (product info, blog FAQ)
│   ├── AlsoAvailableIcons.astro
│   ├── BentoCarousel/       # Marketing grid (feature/media/stats cards)
│   ├── Carousel/            # Carousel + FeaturedProductCarousel (vanilla Web Component)
│   ├── DatePicker/          # Flatpickr wrapped as Web Component
│   ├── Forms/               # Reusable form components (AddressForm.astro)
│   ├── InstagramFeed.astro  # Embedded Instagram grid via behold.so
│   ├── Overlays/            # Announcement banner, promo modal, cookie toast, center modal
│   ├── StepProgressBar.astro
│   ├── Tooltips/            # Tooltip component (Popover API)
│   ├── YoutubeEmbed.astro   # Inline lazy-loaded YouTube iframe
│   └── YouTubeModal/        # YouTube video in a popover modal
│
├── content/
│   ├── blog/                # MDX blog posts
│   └── products/            # MDX product catalog (Zod-validated)
│
├── content.config.ts        # Content collection schemas (products + blog)
│
├── db/
│   ├── db.utils.ts          # D1 CRUD helpers (insert, update, get order)
│   └── migrations/
│       └── 0001_create_orders_table.sql  # Orders table schema
│
├── features/                # Feature-sliced domains (each owns models, logic, scripts, stores)
│   ├── blog/                # Blog display + Schema.org (BlogCard, BlogpostCoreUI, blog-schema)
│   │
│   ├── calc-engine/         # Deterministic pricing pipeline
│   │   ├── api/             # API Resolvers (base-product, shipping, taxes, promos)
│   │   ├── modifiers/       # Pipeline stages (price, shipping, taxes, promos, subscription)
│   │   ├── calc-engine.model.ts
│   │   ├── pipeline.ts      # Pipeline builder
│   │   └── resolvers.ts     # Cart data resolution entry point
│   │
│   ├── cart/                # Shopping cart state management
│   │   ├── cart.model.ts    # Zod schemas for cart items
│   │   ├── cart.store.ts    # Main cart (localStorage, `$cart`)
│   │   ├── sub-cart.store.ts # Subscription cart (sessionStorage)
│   │   ├── validate-cart-products.ts # Astro Action
│   │   ├── cart-init.js     # Client-side validation
│   │   ├── CartButton.astro # Cart icon with count
│   │   └── CartPopover.astro # Dropdown cart preview
│   │
│   ├── checkout/                # Checkout orchestration + idempotency
│   │   ├── checkout.model.ts    # Zod schemas for checkout payload
│   │   ├── checkout.lock.ts     # KV-backed idempotency lock
│   │   ├── checkout.orchestrator.ts # Main createCheckoutSession action
│   │   ├── checkout.utils.ts    # Order ID generation
│   │   ├── get-final-price.ts   # calcFinalPrice action
│   │   ├── get-order-status.ts  # Poll order status action
│   │   ├── checkout.ui.js       # Checkout UI state
│   │   ├── checkout.action.js   # Form submission handlers
│   │   ├── onetime.logic.js     # One-time checkout flow
│   │   ├── subscription.logic.js # Subscription checkout flow
│   │   ├── shared.logic.js      # Shared checkout logic
│   │   ├── CheckoutLayout.astro
│   │   └── CheckoutFallback.astro
│   │
│   ├── collections/         # Shop navigation + pagination
│   │   ├── collection-route-helpers.js # Paginated path generation
│   │   ├── collection-schema.ts      # Schema.org CollectionPage
│   │   ├── infinite-scroller.js      # Intersection Observer scroll
│   │   ├── CollectionHubWrapper.astro
│   │   ├── CollectionCategoryNav.astro
│   │   ├── CollectionSubCategoryNav.astro
│   │   └── Breadcrumb.astro
│   │
│   ├── faq/                 # FAQ display
│   │   ├── faq.json         # FAQ content data
│   │   ├── FaqCategory.astro
│   │   └── FaqTab.astro
│   │
│   ├── log-alert/           # Structured logging + team notifications
│   │   ├── logger.ts        # Debug→critical logger (no console.*)
│   │   ├── alert.ts         # alert() + alertWithRateLimit()
│   │   ├── notify-team.ts   # Fan-out notification orchestrator
│   │   ├── notify-channel.model.ts
│   │   ├── channels/        # Google Apps Script, Slack, Generic adapters
│   │   └── notify-team.test.js
│   │
│   ├── live-stock/          # Live inventory providers (Baserow adapter + orchestrator)
│   │
│   ├── payment-gateways/    # Payment provider factory + adapters
│   │   ├── gateway.model.ts # Normalized payment event schemas
│   │   ├── gateway.utils.ts
│   │   ├── one-time/        # Chip-in adapter + factory
│   │   └── subscriptions/   # Stripe adapter + factory + schedule resolver
│   │
│   ├── post-purchase/       # Post-payment workflows
│   │   ├── pp.model.ts      # PostPurchasePayload + channel interface
│   │   ├── pp.orchestrator.ts # Fan-out to configured channels
│   │   └── channels/        # Make.com, Backend, Generic adapters
│   │
│   ├── shared/              # Site-wide config, styles, scripts
│   │   ├── siteInfo.js      # Store identity (name, address, socials, SEO)
│   │   ├── team.data.js     # Author/team registry (feeds blog author schema)
│   │   ├── shared.model.ts  # Shared Zod schemas (email, deliveryMethod)
│   │   ├── scripts/         # Utility scripts (utils.js, asset-handling/r2-linking.js)
│   │   └── styles/          # CSS (global.css → custom/ → foundation/ → layouts/ → others/)
│   │
│   ├── shop/                # Product display + purchase UI
│   │   ├── product-schema.ts    # Schema.org Product builder
│   │   ├── ProductCoreUI.astro  # Main product page component
│   │   ├── ProductCard.astro    # Grid card component
│   │   ├── RelatedProducts.astro
│   │   ├── VariantSelector/     # Variant selection UI
│   │   ├── AddToCartForm/       # Add to cart with validation
│   │   ├── PurchaseSubscriptionForm/
│   │   ├── QuickViewModal/      # Product quick view
│   │   └── shop-init.js
│   │
│   └── users/               # Session-based user management
│       ├── user.model.ts    # Address + session schemas
│       ├── save-user.ts     # Save/update/delete session
│       └── get-user.ts      # Astro Action to retrieve session
│
├── layouts/                 # Page layouts
│   ├── BaseLayout.astro     # Root: Meta, Schema, fonts, ClientRouter, view transitions
│   ├── StandardLayout.astro # Full: Header, Footer, Cart, announcements
│   ├── ShopLayout.astro     # Extends Standard: category nav, FAQ
│   ├── BlogLayout.astro     # Blog hub/author/category: banner, category nav, grid
│   ├── BlankLayout.astro    # Minimal: checkout success, failure
│   └── modules/             # Layout modules (Header, Footer, Meta, Schema)
│
└── pages/                   # Routes (file-based)
    ├── index.astro          # Home page
    ├── about.astro          # About page
    ├── blog/                # Blog hub, category, author, post (paginated)
    ├── checkout.astro       # Checkout form
    ├── checkout/            # success.astro, failure.astro, subscription.astro
    ├── faq.astro            # FAQ page
    ├── links.astro          # External links hub
    ├── products/
    │   └── [slug].astro     # Dynamic product page
    ├── shop/                # Collection hubs (paginated)
    │   ├── [...page].astro
    │   ├── [category]/
    │   │   └── [...page].astro
    │   └── [category]/
    │       └── [subcategory]/
    │           └── [...page].astro
    ├── api/
    │   ├── test-notify.ts   # Test notification endpoint
    │   └── webhooks/        # chip-in.ts, stripe.ts (payment webhooks)
    ├── 404.astro
    └── legal pages          # privacy-policy, terms-of-use, refund-return, shipping-policy
```


## Feature dependency graph

```
                    ┌──────────────┐
                    │  siteInfo.js │ (read by all)
                    └──────────────┘

  ┌──────────┐     ┌──────────┐     ┌──────────────┐
  │  CART    │────→│  CALC    │────→│   CHECKOUT   │
  │ STORES   │     │ ENGINE   │     │ orchestrator │
  │ validate │     │ pipeline │     │ lock + D1    │
  └──────────┘     └──────────┘     └──────┬───────┘
        │               ↑                  │
        │        ┌──────┴──────┐           │
        │        │  PRODUCT    │           │
        │        │  CATALOG    │           │
        │        │  (MDX)      │           │
        │        └─────────────┘           │
        │                                  ▼
        │                        ┌────────────────┐
        └────────────────────────│    PAYMENT     │
                                 │   GATEWAYS     │
                                 │ factory+adapter│
                                 └───────┬────────┘
                                         │
                                         ▼
                                 ┌────────────────┐
                                 │ POST-PURCHASE  │
                                 │ fan-out        │
                                 └────────────────┘
```

**Key dependencies**:
- `cart` → `calc-engine`: Cart items are resolved against product catalog, sending only bare necessary information like sku, avoiding all client-side numbers and attributes
- `calc-engine` → `checkout`: Final `CartState` passed to checkout action
- `checkout` → `payment-gateways`: Routes to respective payment gateway based on checkout type
- `payment-gateways` → `post-purchase`: Webhooks trigger post-purchase fan-out

*Gaddamn, who needs mermaid when you got this*


## Import aliases

Defined in `tsconfig.json` to use the shortest alias available:

| Alias | Path | Usage |
|-------|------|-------|
| `@layouts/*` | `src/layouts/*` | Layout imports |
| `@modules/*` | `src/layouts/modules/*` | Header, Footer, Meta, Schema |
| `@components/*` | `src/components/*` | UI components |
| `@scripts/*` | `src/features/shared/scripts/*` | Utility scripts |
| `@assets/*` | `src/assets/*` | Local images |
| `@styles/*` | `src/features/shared/styles/*` | CSS files |
| `@cart/*` | `src/features/cart/*` | Cart feature |
| `@collections/*` | `src/features/collections/*` | Collections feature |
| `@features/*` | `src/features/*` | Any feature |
| `@log-alert/*` | `src/features/log-alert/*` | Logging feature |
| `@shared/*` | `src/features/shared/*` | Shared config/scripts |
| `@shop/*` | `src/features/shop/*` | Shop feature |
| `@blog/*` | `src/features/blog/*` | Blog feature |
| `@live-stock/*` | `src/features/live-stock/*` | Live-stock providers |
| `@users/*` | `src/features/users/*` | Users feature |
| `@calc-engine/*` | `src/features/calc-engine/*` | Calc engine |
| `@checkout/*` | `src/features/checkout/*` | Checkout feature |
| `@payment-gateways/*` | `src/features/payment-gateways/*` | Payment gateways |
| `@pp/*` | `src/features/post-purchase/*` | Post-purchase |
| `@db/*` | `src/db/*` | Database utils |
| `@contentconfig` | `src/content.config.ts` | Content config |


## Next: [[Architecture]]
