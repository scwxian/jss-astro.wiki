
MDX-based product catalog with Zod-validated content collections. Products are `.mdx` files — edit your product details via code, all version controlled in git.

## Overview

Products live in `src/content/products/`. The schema is defined in `src/content.config.ts` using Zod via `astro/zod`. Astro's content collections API provides type-safe access at build time.

```
src/content/products/
├── generic-physical.mdx        
├── generic-digital.mdx        
├── generic-subscription-rolling.mdx 
├── generic-subscription-recurring.mdx
└── generic-membership.mdx      
```

**Quick explainer for the existing templates**:
- **One-time Charge Products**:
    - `generic-physical.mdx` — physical goods with weight & inventory
    - `generic-digital.mdx` — digital goods *(e.g., downloads, product licenses, event tix, etc)*
- **Subscription Products**:
    - `generic-subscription-rolling.mdx` — rolling subscription product example *(standard subscription we're all familiar with)*
    - `generic-subscription-recurring.mdx` — anchored subscription with delivery<br>*(full one-time charge first with trial period until next specified anchor date, then normal full charge on set interval basis from next anchored date onwards)*
    - `generic-membership.mdx` — anchored subscription product example<br>*(prorated charge first to anchor date, then normal full charge on set interval basis from next anchored date onwards)*

## Content collection setup

**File**: `src/content.config.ts`

```ts
import { defineCollection, reference } from "astro:content";
import { glob } from "astro/loaders";
import { z } from "astro/zod";

const products = defineCollection({
  loader: glob({ pattern: "**/*.{md,mdx}", base: "./src/content/products" }),
  schema: productSchema,  // Zod schema
});

export const collections = { products, blog };
```


## Product schema

### Shared base schema (`baseProductSchema`)

All product types share these fields:

| Field | Type | Required | Purpose |
|-------|------|----------|---------|
| `type` | `"physical" \| "digital" \| "subscription"` | Yes | Discriminated union key |
| `masterSku` | `string` | Yes | Base SKU (variant suffixes appended) |
| `status` | `"active" \| "draft" \| "out-of-stock" \| "pre-order"` | Yes | Controls visibility + availability |
| `isFeatured` | `boolean` | No | Featured product flag |
| `isNew` | `boolean` | No | "New" badge + higher sort tier |
| `brand` | `string` | No | Product brand (omit to fall back to org `@id`) |
| `createdAt` | `date` | Yes | Product creation date |
| `updatedAt` | `date` | No | Last update |
| `name` | `string` | Yes | Product display name |
| `category` | `Category` (enum) | Yes | Must match `categorySchema` enum |
| `subCategory` | `string` | No | Optional subcategory slug |
| `tags` | `string[]` | No | Filter/sort tags |
| `images` | `string[]` | Yes | Image filenames (resolved via R2) |
| `video` | `VideoMedia` | No | YouTube or self-hosted video |
| `basePrice` | `number` | Yes | Base price in **cents** ($45.00 = 4500) |
| `options` | `NonPriceAlteringOption[]` | No | Non-price variant choices (e.g., color) |
| `variantSortOrder` | `string[]` | No | Force variant group display order by name |
| `showQuantitySelector` | `boolean` | Yes | Show quantity input (default: `true`) |
| `hideCartFAB` | `boolean` | Yes | Hide the cart FAB on this page (default: `false`) |
| `maxQuantity` | `number` | Yes | Max per order (default: `10`) |
| `stockCheckRequired` | `boolean` | Yes | Query the live stock provider for this product (default: `false`) |
| `stockFallbackStatus` | `"out-of-stock" \| "pre-order"` | Yes | Status when live stock is zero (default: `"out-of-stock"`) |
| `shortDescription` | `string` | Yes | Used in cards, meta, schema |
| `relatedProductIds` | `reference("products")[]` | No | Cross-reference to other products |
| `additionalInfo` | `AdditionalInfo[]` | No | Accordion sections, rendered by the shared `Accordion` |
| `externalLinks` | `ExternalLink[]` | No | Links to Amazon, eBay, etc. |
| `seo` | `{ title?, description? }` | No | Per-product SEO overrides |
| `body` | MDX content | No | Full product description (rendered as HTML) |

### Discriminated unions

The `type` field determines which additional fields are required:

#### Physical (`type: "physical"`)
```ts
{
  type: "physical",
  trackVariantInventory: boolean,    // Track stock per variant?
  globalQuantity: number,            // Global stock (if not per-variant)
  priceVariantGroups: [{
    name: string,                    // e.g., "Size"
    tooltip?: string,
    variants: [{
      name: string,                  // e.g., "Small"
      skuSuffix: string,            // e.g., "S" → SKU = "masterSku-S"
      price: number,                // Price adjustment in cents (can be 0)
      compareAtPrice?: number,      // Original price for "was $X"
      weightInGrams: number,        // Per-variant weight
      quantity?: number,            // Per-variant stock
      inStock: boolean,             // Is this variant available?
    }],
  }],
}
```

#### Digital (`type: "digital"`)
```ts
{
  type: "digital",
  priceVariantGroups: [{
    name: string,                    // e.g., "License"
    tooltip?: string,
    variants: [{
      name: string,                  // e.g., "Personal"
      skuSuffix: string,            // e.g., "PERS"
      price: number,                // Price adjustment in cents
      compareAtPrice?: number,
    }],
  }],
  // No weight/inventory fields — digital products have no shipping
}
```

#### Subscription (`type: "subscription"`)
```ts
{
  type: "subscription",
  billingAlignment: "anchored" | "rolling", // Billing cycle type
  hasDeliverySchedule: boolean,             // Physical delivery scheduling?
  priceVariantGroups: [{
    name: string,                    // e.g., "Plan"
    tooltip?: string,
    variants: [{
      name: string,                  // e.g., "Weekly"
      skuSuffix: string,
      price: number,
      compareAtPrice?: number,
      weightInGrams?: number,        // Optional (digital subs have no weight)
    }],
  }],
}
```


## Variant system

### Price variants

Each `priceVariantGroups` entry defines a selectable option that affects price. Multiple groups multiply the total variant count.

Example: A product with "Size" (3 variants) and "Color" (2 variants) = 6 unique SKU combinations.

```mdx
---
priceVariantGroups:
  - name: Size
    variants:
      - name: Small
        skuSuffix: S
        price: 0
        weightInGrams: 200
        inStock: true
      - name: Large
        skuSuffix: L
        price: 500       # +$5.00
        weightInGrams: 400
        inStock: true
  - name: Color
    variants:
      - name: Red
        skuSuffix: RED
        price: 0
        weightInGrams: 0
        inStock: true
      - name: Blue
        skuSuffix: BLU
        price: 0
        weightInGrams: 0
        inStock: false
---
```
### Non-price options

`options` field defines choices that don't affect price but create unique SKUs.

```mdx
---
options:
  - name: Gift Wrap
    choices:
      - name: None
        skuSuffix: NOGIFT
      - name: Birthday
        skuSuffix: BDAY
      - name: Holiday
        skuSuffix: HOL
  - name: Engraving
    choices:
      - name: None
        skuSuffix: NOENG
      - name: Custom Text
        skuSuffix: CUSTOM
---
```

`options` render as selectors in UI. No price impact. Each choice's `skuSuffix` contributes to `finalSku`.

### Multi-select options

Set `multiSelect: true` to render an option as checkboxes instead of a single select. `pickCount` (integer ≥ 2) fixes how many choices must be picked; omit it to allow any number.

```mdx
options:
  - name: Toppings
    multiSelect: true
    pickCount: 2
    choices:
      - { name: Nuts, skuSuffix: NUT }
      - { name: Berries, skuSuffix: BERRY }
      - { name: Chocolate, skuSuffix: CHOC }
```

Each pick adds its own hyphen-prefixed suffix — `PROD-NUT-BERRY` — unlike single-select options, which concatenate without separators. The add-to-cart button stays disabled until the selection matches `pickCount` (or is non-empty when `pickCount` is omitted). The calc engine validates the same rule server-side. `variantSortOrder` also accepts option-group names.

Choices and price variants share optional display fields: `moreInfo` (tooltip details), `iconSource` (`"emoji" | "r2Asset" | "http"`) + `icon`, and `showLabel` (default `true`).

### SKU concatenation

Formula: `masterSku + price-suffix + nonprice-suffix`

**Price suffix** — each selected variant gets own `-` prefix, joined by `-`:
- `Size=S` → `-S`
- `Size=S, Color=RED` → `-S-RED`

**Non-price suffix** — all selected options share single `-` prefix, joined with **no** separator:
- `Gift Wrap=HOL` → `-HOL`
- `Gift Wrap=HOL, Engraving=CUSTOM` → `-HOLCUSTOM`

**Examples** (master SKU = `PROD`):

| Price | Non-price | finalSku |
|-------|-----------|----------|
| `S, RED` | `HOL` | `PROD-S-RED-HOL` |
| `L, BLU` | `HOL, CUSTOM` | `PROD-L-BLU-HOLCUSTOM` |
| `S` | (none) | `PROD-S` |
| (none) | `BDAY` | `PROD-BDAY` |

Final prices (price variants example above):
- Small Red: `basePrice + 0 + 0`
- Large Red: `basePrice + 500 + 0`
- Small Blue: `basePrice + 0 + 0` (but `inStock: false`)
- Large Blue: `basePrice + 500 + 0` (but `inStock: false`)


> [!IMPORTANT]
> **`includeSkuGroups` Feature**
> This is a data attr on `<variant-selector>`, which can be passed from either the `AddToCart.astro` or `PurchaseSubscription.astro` into `ProductFormWrapper.astro` *(e.g., `PurchaseSubscription.astro` has example)*.
>
> This allows explicit setting of which non-price groups appear in `finalSku`, comma-separated by group names. If unset, all groups included. Excluded groups still render in UI.

> [!CAUTION]
> `finalSku` will be stored and maintained the same in `cartState` and be part of the `cart_state` object in D1 Database. Zod schema validates this via regex so only valid SKUs pass, so the security risk is low.
>
> However, this is still a potential data integrity issue, as users could potentially edit this into arbitrary SKU and it will be passed all the way to the DB. `calc-engine` doesn't use fullSku to calculate prices, so there's no risk for financial exploit. There's currently no checks in the `calc-engine` feature to verify that this `fullSku` is valid. Keep that in mind if you decide to use fullSku for your business operations.


## Product statuses

| Status | Visible? | Purchasable? | Schema availability |
|--------|----------|-------------|---------------------|
| `active` | Yes | Yes | `InStock` or resolved from variant inventory |
| `draft` | No (404) | No | Not exposed to collections |
| `out-of-stock` | Yes | No | `OutOfStock` |
| `pre-order` | Yes | Yes (with notice) | `PreOrder` |

Draft products are hidden from `getCollection("products")` — they won't appear in shop pages or search.


## Inventory tracking

Stock is tracked at the product level. It doesn't increase or decrease with each purchase *(it's a static file)*, you will have to update this manually via code and re-deploy as you manage your stock. But the logic is there such that if you decide to extend this in the future with a CMS, you just need to have the fields/column, add the logic to update the stock quantity, then you should be good to go.

Two modes for physical products:

### Global inventory (`trackVariantInventory: false`)

```mdx
---
type: physical
trackVariantInventory: false
globalQuantity: 50   # 50 units total
---
```


### Per-variant inventory (`trackVariantInventory: true`)

```mdx
---
type: physical
trackVariantInventory: true
priceVariantGroups:
  - name: Size
    variants:
      - name: Small
        quantity: 20   # 20 small units
        inStock: true
      - name: Large
        quantity: 5    # 5 large units
        inStock: true
---
```

Each variant tracks its own stock. The `AddToCartForm` validates stock before dispatch.

## Blog collection

**File**: `src/content/blog/`

The blog is a full content collection with its own schema, routes, and SEO — see [[Blog System]]. Post frontmatter is validated against `blogPostSchema` (`title`, `seo`, `subtitle`, `summary`, `faq`, `pubDate`/`updatedAt`, `author`, `heroImage*`, `category`, `keywords`, `citations`, `draft`, `readTime`), and `author` is constrained to the keys of `blogAuthors` in `src/features/shared/team.data.js`.


## Category setup

**File**: `src/content.config.ts`

```ts
export const categorySchema = z.enum([
  "products",      // /shop/products/
  "digital",       // /shop/digital/
  "subscriptions", // /shop/subscriptions/
  "memberships",   // /shop/memberships/
]);
```

This must match `shopHubSEO` keys in `features/shop/shopHubSEO.js`, for SEO. Add/remove values to match your catalog. See [[Configuration]] §4.


## Creating a new product

1. Create `src/content/products/{slug}.mdx`
2. Add frontmatter following the schema for your product type
3. Add MDX body content (full product description)
4. Upload images to R2 bucket (`products/{slug}/`)
5. Link images in frontmatter `images: ["hero.webp", "detail-1.webp"]`

Template: copy `generic-physical.mdx` *(or the appropriate template)* and edit.

---

## Key files

| File | Purpose |
|------|---------|
| `content.config.ts` | Product + blog schemas, type exports |
| `src/content/products/*.mdx` | Product content files |
| `src/features/shop/ProductCoreUI.astro` | Product page renderer |
| `src/features/shop/ProductCard.astro` | Collection grid card |


## Next: [[Blog System]]
