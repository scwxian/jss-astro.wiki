
Shop, product browsing and purchasing UI. Covers product display components, variant selection, add-to-cart flow, quick view modal, subscription purchase forms, and product-level SEO.

This layer is ecommerce-specific — every component here assumes product data shapes (`basePrice`, `masterSku`, `priceVariantGroups`, `status`, etc.). It's tightly coupled to the product content collection schema. For how products are browsed at scale (pagination, navigation, infinite scroll), see [[Collections System]].


## ShopLayout

**File**: `src/layouts/ShopLayout.astro`

The layout wrapper for all shop collection pages — `[...page].astro`, `[category]/[...page].astro`, and `[category]/[subcategory]/[...page].astro`. Provides the visual envelope for browsing product grids. Individual product detail pages (`[slug].astro`) use `StandardLayout` instead.

**What it renders**:

| Section | Detail |
|---------|--------|
| Banner | Placeholder banner image + `pageTitle`/`pageSubtitle` (renders a visible `<h1>`) — replace with your own custom banner or design |
| Category sidebar | `CollectionCategoryNav` + `CollectionSubCategoryNav` for filtering |
| Grid wrapper | `<slot />` with CSS variables `--mobile-cols` / `--desktop-cols` |
| QuickViewModal | `<QuickViewModal />` rendered here so it's always available |
| FAQ accordion | `moreInfo` Q&A section from `shopHubSEO` |

**Props**:

```ts
interface Props {
  title: string;
  description: string;
  pageTitle: string;
  pageSubtitle?: string;
  moreInfo?: Array<{ q: string; a: string }>;
  currentCategory: string;
  currentSubCategory?: string;
  mobileCols?: number;   // default 2
  desktopCols?: number;  // default 3
  cartFabMode?: "auto";  // hide cart FAB while the cart is empty
  schemaItem?: Record<string, any>;
}
```

`mobileCols` and `desktopCols` control the grid column count — injected as CSS custom properties on the grid wrapper and consumed by `CollectionHubWrapper`'s grid layout.

**Client-side JS**: scroll preservation during Astro view transitions between `/shop/` pages. Saves `scrollY` + category nav horizontal scroll before navigation, restores after swap. Also initialises accordion animations for the FAQ section.

**View transitions**: named transitions on `shop-heading`, `shop-intro`, `shop-nav-wrapper`, `shop-grid` — headings animate, sidebars persist, grids crossfade during category navigation.


## ProductCard

**File**: `src/features/shop/ProductCard.astro`

Compact card for collection grids. Shows:
- First product image (with `Image` component, eager loading for first 4)
- Status badges (New, Best Seller, Pre-Order, Out of Stock) — stacked badges are suppressed on pre-order cards
- Product tags (first 3, joined with `//`)
- Product name + short description
- Price (formatted from `basePrice`)
- Quick view trigger (hover overlay on desktop)

Used inside `CollectionHubWrapper` on shop listing pages. Renders as `<li>` since it lives inside the `<ul data-collection-grid>`. The card wraps everything in an `<a>` pointing to the product page — it's a linked card, not a button. The card is `container-type: inline-size` and reflows via `@container` queries.

**Quick view**: The `data-quick-view-trigger` attribute on the link enables quick view. When clicked, `quick-view-modal.js` intercepts, fetches the product page, and injects `ProductCoreUI` into a `<dialog>`.

**Responsive images**: Uses Astro's `Image` with `inferSize`, multiple widths (200-800), and sizes attribute for responsive grid layouts.

## QuickViewModal

**Files**: `src/features/shop/QuickViewModal/QuickViewModal.astro`, `quick-view-modal.js`

Opens a product preview in a `<dialog>` element without navigating away from the collection page. Saves users from bouncing back and forth between grid and product pages.

**How it works**:
1. User clicks "Quick View" on a `ProductCard` (or presses a link with `data-quick-view-trigger`)
2. JS fetches the product page HTML (`/products/{slug}`)
3. Extracts the `ProductCoreUI` section from the response
4. Injects it into a `<dialog>` element
5. ProductCoreUI reuses the same components (variants, add-to-cart) — no duplicate rendering

The modal is rendered by `ShopLayout.astro` (always present on collection pages) and pre-registered in `shop-init.js` so it's ready before any card is clicked.

> [!IMPORTANT]
> Components injected via `innerHTML` must be Web Components or plain HTML. This is why all interactive UI uses vanilla Web Components — see [[Architecture]] §5 for the component rules. If you decide to use a JS Framework like React or Vue, hydration would break on injected content.

> [!CAUTION]
> You wouldn't believe the amount of bugs and edge cases on UI/Client-side interactions that implementing this feature has caused for this project. I kinda regret implementing this as a core feature but at the same time quite proud that I pulled it off with Vanilla JS — making a MPA feel like a SPA.
> 
> Anyway, main reason why I'm bringing this up — for every component or client-side interaction that you create, as long as it lives inside `ProductCoreUI.astro` or inside any product `.mdx` file's Content body, always check if it works with the QVM as well *(open `/shop/` and click on the product card, then interact with the modal if it works)*. If it doesn't work the first time, try reloading the dev server, that sometimes puts things in order. Make sure there's no memory leaks or orphaned eventListeners that's not cleaned up.
>
> Safari's styles/webkit also sometimes doesn't play nice with the QVM implementation. So view the QVM with an iPhone as well just to make sure *(if you can)*. Safari on desktop doesn't catch all the edge cases, unless you connect your iPhone to Mac via USB and emulate the device on your Desktop's Safari.
>
> And finally, also check the final build. Sometimes it works on dev but doesn't on the final build. Don't ask me why. I kinda just powered through and fixed the bugs as they came each time.


## ProductCoreUI

**File**: `src/features/shop/ProductCoreUI.astro`

The main product page component. Renders a complete product detail view — it's what you see when you visit `/products/{slug}/`:

```
┌──────────────────────────────────────┐
│  Product Gallery (images/video)      │
├──────────────────────────────────────┤
│  Product Name                        │
│  Short Description                   │
│  Price (with variant resolution)     │
│                                      │
│  [Variant Selectors]                 │
│  [Quantity Selector]                 │
│                                      │
│  [Add to Cart] OR [Subscribe Now]    │
│                                      │
│  Accordion (More Info)               │
│  Related Products (carousel)         │
└──────────────────────────────────────┘
```

It takes a single prop — the product from `getCollection("products")`. From there it delegates:
- **Gallery** → `ProductCarousel` (images + optional video, click-to-open lightbox)
- **Purchase** → `AddToCartForm` for one-time products, `PurchaseSubscriptionForm` for subscriptions
- **Content** → rendered MDX body + shared `Accordion` + `RelatedProducts` carousel

Used by `src/pages/products/[slug].astro` and reused by `QuickViewModal` (via fetch + innerHTML extraction). Product detail pages use `StandardLayout`, not `ShopLayout` — this component renders a single product, not a collection grid.

## VariantSelector

**Files**: `src/features/shop/VariantSelector/VariantSelector.astro`, `variant-selector.js`

The main file that handles the variants in the product schema and builds the product SKUs. Handles two types of product options:

### Price variants (affect price)

Each variant group renders as a `<select>`. Selecting a variant updates:
- **Displayed price** — `basePrice + sum of variant prices`
- **SKU suffix** — concatenated: `masterSku-S-RED`
- **Cart item key** — unique per SKU combination

```html
<variant-selector>
  <select data-group="Size">
    <option value="S" data-price="0">Small</option>
    <option value="L" data-price="500">Large (+$5.00)</option>
  </select>
  <select data-group="Color">
    <option value="RED" data-price="0">Red</option>
    <option value="BLU" data-price="0">Blue</option>
  </select>
</variant-selector>
```

### Non-price options (don't affect price)

Optional selections like gift wrap, engraving, etc. Render as separate selectors. They only modify the SKU suffix, not the price.

```html
<select data-group="Gift Wrap" data-type="non-price">
  <option value="NOGIFT" data-price="0">None</option>
  <option value="BDAY" data-price="0">Birthday</option>
</select>
```

A non-price group with `multiSelect: true` renders as checkboxes instead. The customer must pick exactly `pickCount` (or any number when `pickCount` is omitted), and each pick appends a hyphen-separated suffix (`-NUT-BERRY`) rather than concatenating. `variantSortOrder` forces group display order and throws at build time on an unknown group name. See [[Product Catalog#multi-select-options]].

For more info on how variants and SKUs work, see [[Product Catalog#sku-concatenation]]. For how prices are resolved, see [[Calc Engine#pipeline-architecture]].


## AddToCartForm

**Files**: `src/features/shop/AddToCartForm/AddToCartForm.astro`, `add-to-cart-form.js`

Handles the complete add-to-cart flow for one-time products:

1. **Variant resolution** — reads selected variants from `VariantSelector`
2. **Quantity validation** — checks against `maxQuantity`
3. **Stock validation** — checks the resolved stock state (static inventory, or a live provider when `stockCheckRequired`) before dispatching to the cart store.
4. **Cart dispatch** — calls `addToCart()` on the `$cart` nanostore
5. **UI feedback** — shows success/error state on the button

```js
form.addEventListener("submit", async (e) => {
  e.preventDefault();
  
  const skuKey = buildSkuKey(masterSku, selectedVariants);
  const quantity = parseInt(quantityInput.value);
  
  if (quantity > availableStock) {
    showError("Not enough stock");
    return;
  }
  
  addToCart({
    skuKey, productId: slug, name: productName,
    price: resolvedPrice, quantity, variantSku: skuKey,
  });
  
  showSuccess("Added to cart");
});
```

The cart store itself uses nanostores `persistentMap` — see [[Cart and Checkout]] for the full cart system.

## Live stock

Products with `stockCheckRequired: true` query an external inventory provider at page load instead of trusting the static `.mdx` numbers.

**Files**: `src/features/live-stock/**`

- `check-live-stock.ts` — Astro Action gated on `type === "physical" && stockCheckRequired && status === "active"`. Clamps to `maxQuantity ?? 10` and fails closed (`unavailable`) on any error.
- `ls.orchestrator.ts` — picks the provider from `ACTIVE_STOCK_PROVIDER` (default `baserow`).
- `providers/baserow.adapter.ts` — Baserow adapter. `BASEROW_TABLE_ID` ships as an empty placeholder — set it per site or the action throws.
- `live-stock.js` — client wrapper with in-flight dedup and a 5-minute sessionStorage cache (`invalidateStockCache()` busts it).

The UI reflects state via `data-stock-badge` / `data-preorder-callout` and `applyStockState()` in `add-to-cart-form.js`. Quantity-limit copy lives in `qty-limit.copy.ts` (`getQtyLimitCopy()` / `isQtyLimitVisible()`). See [[Configuration]] §3 for the env vars.

## PurchaseSubscriptionForm

**Files**: `src/features/shop/PurchaseSubscriptionForm/PurchaseSubscriptionForm.astro`, `purchase-subscription.js`

Variant of the add-to-cart form, but for subscription products. Adds subscription-specific fields on top of the standard variant selector:

- **First-payment date preview** — computed from interval + billing alignment
- **Subscription-specific UI** - outputs custom UI/text that explains how the subscriptions work and sets expectations on when the customer's card is charged.
- **Sub-cart dispatch** — adds to `$subscriptionCart` (sessionStorage) instead of `$cart`

The subscription cart only holds a single item by default — see [[Cart and Checkout]] for the dual cart system and how to modify it.

## RelatedProducts

**File**: `src/features/shop/RelatedProducts.astro`

Renders a carousel of related products based on `relatedProductIds` in the product MDX frontmatter. Uses `ProductCard` components inside a `ProductCarousel` to match the style of the `/shop/` hub page.

```mdx
---
relatedProductIds:
  - generic-physical
  - generic-digital
---
```

Uses Astro's content collection references. See [[Product Catalog#Related products]] for the schema.

## Accordion

**Files**: `src/components/Accordion/Accordion.astro`, `accordion.js`

Shared `<accordion-list>` component used for product details and, with `faq`, blog post FAQs. Takes `items` (`{ summary, content }[]`), an optional `heading`, and `id`. Renders the product's `additionalInfo` array:

```mdx
additionalInfo:
  - summary: "Ingredients"
    content: "Organic arabica beans, sourced from..."
  - summary: "Storage"
    content: "Keep in a cool, dry place. Best consumed within 2 weeks of opening."
```

Each entry becomes an expandable `<details>`, animated via `initAccordionAnimations(...)` from `utils.js`.


## Product SEO

**File**: `src/features/shop/product-schema.ts`

Generates Schema.org `Product` + `AggregateOffer` for each product page. Includes:

- **Price range** — `lowPrice`/`highPrice` computed from all variant combinations
- **Offer count** — total variant combinations (multiplied across all groups)
- **Availability** — `InStock`/`OutOfStock`/`PreOrder` based on status + per-variant inventory
- **Shipping details** — `DefinedRegion` per destination country from `siteInfo.shippingDestinations`
- **Brand** — per-product `brand` field, falling back to the organization `@id`
- **Category** — formatted from category/subcategory slug
- **Seller** — references the organization `@id`

```ts
export function buildProductSchema(product, pageUrl) {
  // Computes lowPrice/highPrice by iterating all variant combinations
  // offerCount = product of all variant group lengths
  // availability determined by status + trackVariantInventory
  return { "@type": "Product", name: data.name, /* ... */ offers: { /* ... */ } };
}
```

The product page (`[slug].astro`) also sets OG availability separately for social media: `instock`, `oos`, or `preorder`. See [[SEO and Metadata]] for full structured data documentation.

## Shop initialisation

**File**: `src/features/shop/shop-init.js`

Imports and registers all Web Components needed for shop pages:

```js
import "@components/Carousel/base-carousel.js";
import "@components/DatePicker/date-picker.js";
import "@components/Accordion/accordion.js";
import "@components/YouTubeModal/youtube-modal.js";
import "./VariantSelector/variant-selector.js";
import "./AddToCartForm/add-to-cart-form.js";
import "./PurchaseSubscriptionForm/purchase-subscription.js";
import "@components/BentoCarousel/bento-carousel.js";
```

Imported by `ProductCoreUI.astro` for individual product pages and `ShopLayout.astro` for the QVM — runs once when a product page loads. Each component guards against double registration:

```js
if (!customElements.get("variant-selector")) {
  customElements.define("variant-selector", VariantSelector);
}
```

---

## Key files

| File | Purpose |
|------|---------|
| `src/layouts/ShopLayout.astro` | Collection page layout wrapper (banner, nav, grid, FAQ) |
| `src/features/shop/ProductCoreUI.astro` | Main product page renderer |
| `src/features/shop/ProductCard.astro` | Grid card for collection pages |
| `src/features/shop/VariantSelector/` | Variant selection UI + JS logic |
| `src/features/shop/AddToCartForm/` | Add to cart with validation + stock check |
| `src/features/shop/QuickViewModal/` | Dialog-based product preview via fetch |
| `src/features/shop/PurchaseSubscriptionForm/` | Subscription purchase form with schedule |
| `src/features/shop/RelatedProducts.astro` | Related products carousel |
| `src/components/Accordion/` | Shared accordion (product info + blog FAQ) |
| `src/features/shop/product-schema.ts` | Schema.org Product + AggregateOffer builder |
| `src/features/shop/shop-init.js` | Web Component registration |

### Pages using this feature

| File | Route |
|------|-------|
| `src/pages/shop/[...page].astro` | `/shop/`, `/shop/2/`, `/shop/3/`... |
| `src/pages/shop/[category]/[...page].astro` | `/shop/{category}/`, `/shop/{category}/2/`... |
| `src/pages/shop/[category]/[subcategory]/[...page].astro` | `/shop/{category}/{subcategory}/`, `/shop/{category}/{subcategory}/2/`... |
| `src/pages/products/[slug].astro` | `/products/{slug}/` |


## Next: [[Logging Alerts and Notifications]]
