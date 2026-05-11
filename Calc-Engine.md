
Deterministic pricing pipeline. Pure functions, integer-cent math, config-driven. Every price calculation is reproducible and testable in isolation.

## Philosophy & Overview

- **Integer cents only** — `$45.00` = `4500`. Never floats and no rounding errors, this works for almost all payment gateway providers.
- **Pure functions** — same input always produces same output. No side effects.
- **Config-driven** — enable/disable modifiers without code changes.
- **Immutable** — each modifier returns a new `CartState`, never mutates.
- **No Client Side Data** — Only takes the sku and slug of the products from cart, this prevents client-side tampering.
- **Resolvers vs Modifiers*
    - **Resolvers** are for external API calls to third-party platforms, things like your fulfillment provider in `api/shipping.ts` (ex: ShipStation) or where your promo codes are stored (in KV or some external DB) via `api/promos.ts`. This will get the raw expected price.
    - **Resolvers** run concurrently via `Promise.all`, the assumption is that each API is independant from each other.
    - **Modifiers** are where you apply your business logic, like Free Shipping threshold for specific countries in `modifiers/shipping.ts` or applying the actual discount in `modifiers/promos.ts`.
    - **Modifiers** apply in sequence via `pipeline.ts`, more specific details below.
    
Savvy? OK, let's dive into it.

## CartState model

**File**: `src/features/calc-engine/calc-engine.model.ts`

`CartState` is the single immutable object passed through every resolver and modifier. It starts empty, gets populated with resolved product data, then each modifier adds a pricing line (`subtotal` → `shipping` → `tax` → `discount` → `grandTotal`).

```ts
interface CartState {
  items: ResolvedCartItem[];
  location?: LocationEstimate;    // postalCode, country for shipping/tax
  totalWeightInGrams: number;
  subtotal: number;               // Sum of lineTotals, cents
  shippingCost: number;           // Raw shipping, cents
  promoDiscount: number;          // Raw promo, cents
  discount: number;               // After modifier logic, cents
  shipping: number;               // After modifier logic, cents
  tax: number;                    // After modifier logic, cents
  grandTotal: number;             // Final total, floored ≥ 0, cents
  errors: string[];
  isValid: boolean;
  subscriptionMetadata?: SubscriptionMetadata;
  // … promoDefinition, taxDefinition, shippingError, taxError, promoError
}

interface ResolvedCartItem {
  masterSku: string;
  fullSku: string;
  slug: string;
  quantity: number;
  priceVariants: ResolvedPriceVariant[];    // Variant overrides with price delta
  nonPriceVariants: ResolvedNonPriceVariant[];
  productName: string;
  productType: "physical" | "digital" | "subscription";
  basePrice: number;                        // Cents
  variantPriceAdjustment: number;           // Sum of price variant deltas, cents
  lineTotal: number;                        // (basePrice + variantPriceAdjustment) × quantity, cents
  maxQuantity: number;
  inStock: boolean;
}
```

## Cart Resolution

Before the pipeline runs, cart data must be resolved against the product catalog to fetch the prices and variant data from the backend `.mdx` product files.

**File**: `src/features/calc-engine/resolvers.ts`

```ts
export async function resolveCartData(
  input: QuotePayload,
  config: CartEngineConfig = DEFAULT_ENGINE_CONFIG,
): Promise<CartState> {
  const state = createInitialCartState();

  // 1. Fetch products from content collections
  const products = await getProducts(input.items);

  // 2. Resolve base products (always runs — no config toggle)
  const { items, errors } = resolveBaseProducts(input.items, products);
  if (errors.length > 0) return state; // fail-fast

  state.items = items;
  state.location = input.location;

  // 3. API fetches — gated by CartEngineConfig (same flags as modifiers)
  const promoFetch = config.enablePromos && input.promoCode
    ? resolvePromo(input.promoCode) : Promise.resolve(null);
  const shippingFetch = config.enableShipping && input.location && input.deliveryMethod === "ship"
    ? resolveShipping(state) : Promise.resolve(null);
  const taxFetch = config.enableTaxes && input.location
    ? resolveTax(input.location) : Promise.resolve(null);

  const [promoResult, shippingResult, taxResult] = await Promise.all([
    promoFetch, shippingFetch, taxFetch,
  ]);

  // 4. Populate state with API results
  if (promoResult) { state.promoDefinition = promoResult.promoDefinition; /* ... */ }
  if (shippingResult) { state.shippingCost = shippingResult.shippingCost; /* ... */ }
  if (taxResult) { state.taxDefinition = taxResult.taxDefinition; /* ... */ }

  return state;
}
```


### API Resolvers

| Resolver | File | What it does |
|----------|------|-------------|
| `resolveBasePrices` | `api/base-product.ts` | Maps cart items to content collection products, resolves variants |
| `resolveShipping` | `api/shipping.ts` | Looks up shipping rates by destination + weight |
| `resolveTaxes` | `api/taxes.ts` | Looks up tax rates by location |
| `resolvePromos` | `api/promos.ts` | Validates and resolves promo code discounts |

---

## Pipeline architecture

```
Cart items → resolveCartData() → Pipeline → Final CartState
                                     │             ▲
      ┌──────────────────────────────┘             └────┐
      ▼                                                 │
    basePrice ──▶ promos  ──▶ shipping ──▶ taxes  ──▶ subscription
    modifier      modifier    modifier     modifier   multiplier
```

Each modifier is a pure function `(state: CartState) => CartState`. Config flags gate which modifiers run — never passed into modifiers themselves.

**File**: `src/features/calc-engine/pipeline.ts`

```ts
export function buildConfiguredPipeline(
  config: CartEngineConfig = DEFAULT_ENGINE_CONFIG,
): Modifier[] {
  const pipeline: Modifier[] = [applyBasePrices];          // always runs

  if (config.enablePromos) pipeline.push(applyPromos);
  if (config.enableShipping) pipeline.push(applyShipping);
  if (config.enableTaxes) pipeline.push(applyTaxes);
  pipeline.push(applySubscriptionMultiplier);               // always runs
  return pipeline;
}
```

```ts
export interface CartEngineConfig {
  enablePromos?: boolean;
  enableShipping?: boolean;
  enableTaxes?: boolean;
}

export const DEFAULT_ENGINE_CONFIG: CartEngineConfig = {
  enablePromos: false,
  enableShipping: true,
  enableTaxes: false,
};
```

> [!IMPORTANT]
> **Config coupling**: `CartEngineConfig` gates BOTH the API fetch AND the modifier for each feature. If `enableShipping` is `false`, the shipping API is never called AND the shipping modifier never runs. No stale API data leaks into state.

- `basePrice` and `subscriptionMultiplier` **always run** cause they are foundational, it's never skipped.
- Disable a feature by setting its `enable*` to `false` — skips both the API call AND the modifier. This is useful for creating custom pipelines for specific scenarios or products, such as:
  - Digital products (no shipping)
  - Tax-exempt customers
  - Testing individual stages


## Full Pipeline Walkthrough

Below is a complete end-to-end trace of how the modifier chain currently works by default using a fictional subscription product. Every `CartState` snapshot shows the real state at that point — without omitting any fields to give an illustration of how the `/modifiers/` work in the pipeline.

> [!TIP]
> Remember that all of this is coded in `modifiers/*` files, you can always change it to how suit how you want the calculator to work for your industry/company/business logic.

### Example scenario

A customer orders **1 × "Snack Box"** (subscription) with two price variant groups:

| Group | Selected variant | Price in cents |
|-------|-----------------|----------------|
| Size | Large | +1000 ($10.00) |
| Flavor | Premium | +500 ($5.00) |

Schedule non-price variant: **BIWK** (bi-weekly — one charge covers two deliveries, multiplier = 2×).

| External input | Value |
|---------------|-------|
| Promo code `SAVE10` | 10% off |
| Shipping API rate | 599 ($5.99) |
| Tax rate | 8%, shipping taxable |

**Config**: `{ enablePromos: true, enableShipping: true, enableTaxes: true }`


### Pre-pipeline: Resolver output (`resolveCartData`)

API calls have completed. Results are in state. All monetary fields are zero — modifiers haven't run yet.

```ts
const state: CartState = {
  items: [
    {
      masterSku: "SNACK-001",
      fullSku: "SNACK-001-LRG-PRM-BIWK",
      slug: "snack-box",
      quantity: 1,
      productName: "Snack Box",
      productType: "subscription",
      basePrice: 2500,                // $25.00 from product catalog
      variantPriceAdjustment: 0,       // modifier hasn't run yet
      lineTotal: 0,                    // modifier hasn't run yet
      maxQuantity: 10,
      inStock: true,
      heroImage: "/images/snack-box.webp",
      priceVariants: [
        { groupName: "Size",    variant: { skuSuffix: "LRG", name: "Large",    price: 1000, weightInGrams: 200 } },
        { groupName: "Flavor",  variant: { skuSuffix: "PRM", name: "Premium",  price: 500,  weightInGrams: 0 } },
      ],
      nonPriceVariants: [
        { groupName: "Schedule", choice: { skuSuffix: "BIWK", name: "Bi-Weekly", description: "Every 2 weeks" } },
      ],
    },
  ],
  location: { country: "US", postalCode: "90210", city: "Beverly Hills", state: "CA" },
  totalWeightInGrams: 200,             // 200g from Large variant (resolver computed)
  shippingCost: 599,                   // raw API rate — not applied yet
  promoDefinition: { code: "SAVE10", type: "percentage", value: 10 },
  taxDefinition: { name: "CA Tax", rate: 8, isShippingTaxable: true },
  subscriptionMetadata: {              // resolver populates for subscription items
    billingAlignment: "calendar",
    hasDeliverySchedule: true,
    planName: "Large / every 2 weeks",
    interval: "every 2 weeks",
    billingInterval: "BIWK",
  },

  // --- monetary totals (all zero before pipeline) ---
  subtotal: 0,
  discount: 0,
  promoDiscount: 0,
  shipping: 0,
  tax: 0,
  grandTotal: 0,

  errors: [],
  isValid: true,
};
```


### Step 1: `applyBasePrices` (always runs)

Reads each item's `basePrice` + `priceVariants[].variant.price`. Computes `lineTotal`. Sums into `subtotal`. Sets initial `grandTotal`.

```ts
// For item[0]:
//   variantPriceAdjustment = 1000 (Large) + 500 (Premium) = 1500
//   unitPrice = 2500 + 1500 = 4000
//   lineTotal = 4000 × 1 = 4000
// subtotal = 4000
// grandTotal = 4000
```

**State after basePrice:**

```ts
const state: CartState = {
  items: [
    {
      // ... all fields unchanged except:
      variantPriceAdjustment: 1500,     // ← was 0
      lineTotal: 4000,                  // ← was 0  [(2500+1500) × 1]
    },
  ],
  // ... all non-monetary fields unchanged
  shippingCost: 599,                    // still raw, unused
  promoDefinition: { code: "SAVE10", type: "percentage", value: 10 },
  taxDefinition: { name: "CA Tax", rate: 8, isShippingTaxable: true },

  subtotal: 4000,                       // ← was 0
  discount: 0,
  promoDiscount: 0,
  shipping: 0,
  tax: 0,
  grandTotal: 4000,                     // ← was 0 (subtotal - 0 + 0)

  errors: [],
  isValid: true,
};
```

> [!IMPORTANT]
> `subtotal` now holds the true pre-discount line-item total. All downstream modifiers reference this.


### Step 2: `applyPromos` (gated by `enablePromos`)

Reads `state.promoDefinition` (already resolved by API). Computes discount from `subtotal`. **Does NOT change `subtotal` or `items[].lineTotal`.**

```ts
// discount = floor(4000 × 10/100) = 400
// promoDiscount = 400
// grandTotal = max(0, 4000 - 400) = 3600
```

**State after promo:**

```ts
const state: CartState = {
  items: [
    {
      variantPriceAdjustment: 1500,
      lineTotal: 4000,                  // UNCHANGED — promo never touches items
      // ... all item fields unchanged
    },
  ],
  shippingCost: 599,
  promoDefinition: { code: "SAVE10", type: "percentage", value: 10 },
  taxDefinition: { name: "CA Tax", rate: 8, isShippingTaxable: true },

  subtotal: 4000,                       // UNCHANGED — promo does NOT reduce this
  discount: 400,                        // ← was 0
  promoDiscount: 400,                   // ← was 0
  shipping: 0,
  tax: 0,
  grandTotal: 3600,                     // ← was 4000  (4000 - 400 + 0)

  errors: [],
  isValid: true,
};
```

> [!IMPORTANT]
> **Critical**: Promo modifies `discount` and `grandTotal` only. `subtotal` stays at 4000. Downstream free-shipping thresholds check `subtotal` — the customer still qualifies for free shipping at $50 even if a promo drops `grandTotal` below $50.


### Step 3: `applyShipping` (gated by `enableShipping`)

Reads `state.shippingCost` (raw API rate). Applies business rules (free thresholds, subscription exemptions). Writes final `shipping` cost. Updates `grandTotal`.

```ts
// No subscription-free country match (hardcoded list)
// No threshold match (subtotal 4000 < threshold, which is typically 5000+)
// → calculatedShipping = shippingCost = 599
// grandTotal = max(0, 4000 - 400 + 599) = 4199
```

**State after shipping:**

```ts
const state: CartState = {
  items: [
    {
      variantPriceAdjustment: 1500,
      lineTotal: 4000,                  // UNCHANGED
    },
  ],
  shippingCost: 599,                    // raw API value, unchanged
  promoDefinition: { code: "SAVE10", type: "percentage", value: 10 },
  taxDefinition: { name: "CA Tax", rate: 8, isShippingTaxable: true },

  subtotal: 4000,                       // UNCHANGED
  discount: 400,                        // UNCHANGED
  promoDiscount: 400,                   // UNCHANGED
  shipping: 599,                        // ← was 0 (the APPLIED shipping cost)
  tax: 0,
  grandTotal: 4199,                     // ← was 3600  (4000 - 400 + 599)

  errors: [],
  isValid: true,
};
```

> [!IMPORTANT]
> `shippingCost` (599) is the raw API result — never modified. `shipping` (also 599 here) is the actual applied cost after business rules. They differ when free shipping rules trigger.


### Step 4: `applyTaxes` (gated by `enableTaxes`)

Reads `state.taxDefinition`. Computes tax on **post-discount** amount. Optionally includes shipping. Updates `grandTotal`.

```ts
// taxableAmount = subtotal - discount = 4000 - 400 = 3600
// isShippingTaxable = true → taxableAmount += shipping = 3600 + 599 = 4199
// tax = floor(4199 × 8/100) = floor(335.92) = 335
// grandTotal = max(0, 4000 - 400 + 599 + 335) = 4534
```

**State after tax:**

```ts
const state: CartState = {
  items: [
    {
      variantPriceAdjustment: 1500,
      lineTotal: 4000,                  // UNCHANGED
    },
  ],
  shippingCost: 599,
  promoDefinition: { code: "SAVE10", type: "percentage", value: 10 },
  taxDefinition: { name: "CA Tax", rate: 8, isShippingTaxable: true },

  subtotal: 4000,                       // UNCHANGED
  discount: 400,                        // UNCHANGED
  promoDiscount: 400,                   // UNCHANGED
  shipping: 599,                        // UNCHANGED
  tax: 335,                             // ← was 0
  grandTotal: 4534,                     // ← was 4199  (4000 - 400 + 599 + 335)

  errors: [],
  isValid: true,
};
```


### Step 5: `applySubscriptionMultiplier` (always runs)

BIWK billing interval → multiplier = 2. Remultiplies `subtotal` and `shipping`. **Does NOT remultiply `discount` or `tax`** — those are final absolute values.

```ts
// multiplier = 2 (BIWK: one charge covers two deliveries)
// items[0].lineTotal = 4000 × 2 = 8000
// subtotal = 8000
// shipping = 599 × 2 = 1198
// discount stays at 400 (NOT multiplied)
// tax stays at 335 (NOT multiplied)
// grandTotal = max(0, 8000 - 400 + 1198 + 335) = 9133
```

**Final CartState:**

```ts
const state: CartState = {
  items: [
    {
      masterSku: "SNACK-001",
      fullSku: "SNACK-001-LRG-PRM-BIWK",
      slug: "snack-box",
      quantity: 1,
      productName: "Snack Box",
      productType: "subscription",
      basePrice: 2500,
      variantPriceAdjustment: 1500,     // 1000 (Large) + 500 (Premium)
      lineTotal: 8000,                  // ← was 4000, now 8000 (×2 BIWK)
      maxQuantity: 10,
      inStock: true,
      heroImage: "/images/snack-box.webp",
      priceVariants: [
        { groupName: "Size",    variant: { skuSuffix: "LRG", name: "Large",    price: 1000, weightInGrams: 200 } },
        { groupName: "Flavor",  variant: { skuSuffix: "PRM", name: "Premium",  price: 500,  weightInGrams: 0 } },
      ],
      nonPriceVariants: [
        { groupName: "Schedule", choice: { skuSuffix: "BIWK", name: "Bi-Weekly", description: "Every 2 weeks" } },
      ],
    },
  ],
  location: { country: "US", postalCode: "90210", city: "Beverly Hills", state: "CA" },
  totalWeightInGrams: 200,
  shippingCost: 599,                    // raw API — never changed
  promoDefinition: { code: "SAVE10", type: "percentage", value: 10 },
  taxDefinition: { name: "CA Tax", rate: 8, isShippingTaxable: true },
  subscriptionMetadata: {
    billingAlignment: "calendar",
    hasDeliverySchedule: true,
    planName: "Large / every 2 weeks",
    interval: "every 2 weeks",
    billingInterval: "BIWK",
  },

  subtotal: 8000,                       // ← was 4000  (multiplied)
  discount: 400,                        // UNCHANGED (NOT multiplied)
  promoDiscount: 400,                   // UNCHANGED (NOT multiplied)
  shipping: 1198,                       // ← was 599  (multiplied)
  tax: 335,                             // UNCHANGED (NOT multiplied)
  grandTotal: 9133,                     // ← was 4534  (8000 - 400 + 1198 + 335)

  errors: [],
  isValid: true,
};
```

> Final charge for BIWK plan: **$91.33** covers 2 deliveries. Per-delivery effective cost: ~$45.67.


### Grand total formula

Every modifier computes `grandTotal` the same way:

```
grandTotal = max(0, subtotal - discount + shipping + tax)
```

No modifier adds or omits terms. Only the values change. The `max(0, ...)` floor prevents negative totals from over-discounting.

### Critical interaction rules

| Rule | Detail |
|------|--------|
| **Promo never touches `subtotal`** | `subtotal` = sum of `items[].lineTotal`. Promo only sets `discount`. Free shipping thresholds, tax calculations — they all read the original `subtotal`. |
| **Tax on post-discount** | `taxableAmount = subtotal - discount`. The promo discount reduces taxable base. |
| **Shipping optionally taxable** | Controlled by `TaxDefinition.isShippingTaxable`. Included in taxable base when true. |
| **Multiplier is selective** | Subscriptions remultiply `subtotal` and `shipping` only. `discount` and `tax` stay at original absolute cents — they were already finalized. |
| **`shippingCost` vs `shipping`** | `shippingCost` = raw API rate (never modified). `shipping` = applied cost after business rules (may be 0 when free). |
| **Config couples API + modifier** | Setting `enableShipping: false` skips both the API call AND the modifier. Same for promos and taxes. |


## Integration points

**1️⃣  Used by checkout to get the final cartState for payment gateways**
```ts
// checkout.orchestrator.ts
const cartState = await resolveAndCalculate(payload.items);
// cartState.total → charge amount
// cartState.items → order line items
```

**2️⃣ Used by cart validation to make sure there's no stale items**
```ts
// validate-cart-products.ts
// Compares cart items against resolved products
// Detects stale items (price changes, out of stock)
```

**3️⃣ Used by checkout & subscription pages (final price display)**
```ts
// get-final-price.ts
// The single Astro Action that orchestrates the full calculation flow.
// Called by shared.logic.js to get the final cost before the customer commits. 

export const calculateFinalPrice = defineAction({
  accept: "json",
  input: quotePayloadSchema,
  handler: async (input) => {
    const state = await resolveCartData(input, DEFAULT_ENGINE_CONFIG);
    const pipeline = buildConfiguredPipeline(DEFAULT_ENGINE_CONFIG);
    const finalState = runCartPipeline(state, pipeline);
    return finalState; // full CartState
  },
});
```

`shared.logic.js` is imported by both checkout page logic files:

| Checkout page logic | Imports from | What it uses |
|---------------------|-------------|--------------|
| `onetime.logic.js` | `shared.logic.js` | `calculateFinalPrice`, `updatePriceDisplay` |
| `subscription.logic.js` | `shared.logic.js` | `calculateFinalPrice`, `updatePriceDisplay` |

The result is fed to `updatePriceDisplay(cartState)` in `checkout.ui.js` which renders:

```ts
DOM.subtotal.textContent = formatPrice(cartState.subtotal);
DOM.total.textContent    = formatPrice(cartState.grandTotal);
DOM.discount.textContent = `-${formatPrice(cartState.discount)}`;
DOM.shipping.innerHTML   = cartState.shipping === 0 ? "Free" : formatPrice(cartState.shipping);
```

---

## Key files

| File | Purpose |
|------|---------|
| `calc-engine.model.ts` | CartState, Modifier, Resolver types |
| `pipeline.ts` | Pipeline builder + config |
| `resolvers.ts` | Cart data resolution entry |
| `api/base-product.ts` | Product/variant resolution |
| `api/shipping.ts` | Shipping rate resolution |
| `api/taxes.ts` | Tax rate resolution |
| `api/promos.ts` | Promo code resolution |
| `modifiers/base-price.ts` | Apply variant prices |
| `modifiers/shipping.ts` | Apply shipping costs |
| `modifiers/taxes.ts` | Apply tax calculations |
| `modifiers/promos.ts` | Apply promo discounts |
| `modifiers/subscription-multiplier.ts` | Apply subscription adjustments |


## Next: [[Cart and Checkout]]
