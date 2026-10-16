
Complete purchase flow — from adding items to cart through payment confirmation. Covers dual cart system, two-lane checkout orchestrator, idempotency lock, D1 order persistence, and all Astro Actions.

I'll do my best explain how you can tweak it to your own use case if desired.

## Overview

```
 Add to Cart → Cart Store (nanostores) → Validate → Calc Engine → Checkout Orchestrator
                                                                        │
                                                    ┌───────────────────┤
                                                    ▼                   ▼
                                            One-Time Gateway    Subscription Gateway
                                                    │                   │
                                                    ▼                   ▼
                                               D1: pending      D1: pending
                                                    │                   │
                                                    ▼                   ▼
                                              Webhook → paid     Webhook → paid
                                                    │                   │
                                                    ▼                   ▼
                                              Post-Purchase      Post-Purchase
```


## Dual Cart System

Two separate carts with independent storage, validation, and checkout paths.

| Cart | Storage | Store | Product types | Checkout lane |
|------|---------|-------|--------------|---------------|
| **Main cart** | `localStorage` | `$cart` (`cart.store.ts`) | One-time (physical, digital) | `/checkout` |
| **Sub-cart** | `sessionStorage` | `$subscriptionCart` (`sub-cart.store.ts`) | Subscriptions | `/checkout/subscription` |

### Why two carts?

Mixing one-time purchases and subscriptions in the same cart creates complexity and a lot of (if-else) conditions:
- Different checkout flows (one-time redirect vs subscription session)
- Different payment gateways (allow for different payment gateways, using providers that are most suited to the use case)
- Different persistence lifetimes (localStorage survives tab close, sessionStorage doesn't)
- Different post-purchase handling, customer service lifecycle and fulfillment

Separation keeps each flow simple and predictable. Right now the implementation works such that:
- One-time Cart allows for adding multiple items before checking out (each item is its own key in localStorage)
- Subscription Cart only allows for a single item, new subscription items replace the existing item in sessionStorage.

I know this might not be desirable for everyone, so that's why both systems are designed to almost mirror each other, just subscriptions cart item schema contains more data, see `cart.model.ts.`. This means you can: 
* Easily modify `sub-cart.store.ts` to store multiple items then handle checkout differently
* Or easily modify `cart.store.ts` to accept subscription items, change `purchase-subscription.js` to send to the main cart instead of the sub-cart. From here, you can start handling mixed cart checkouts for payment gateways providers that can accept those payloads.

### Cart store API

Both carts share the same nanostores `persistentMap` pattern. Essentially identical, just different keys and storage lifecycle:

```ts
// cart.store.ts
export const $cart = persistentMap<Record<string, CartItem>>("cart:", {}, {
  encode: JSON.stringify,
  decode: JSON.parse,
});

// Computed values
export const $cartCount = computed($cart, (items) => Object.keys(items).length);
export const $cartSubtotal = computed($cart, (items) =>
  Object.values(items).reduce((sum, item) => sum + item.price * item.quantity, 0)
);

// Operations
export function addToCart(item: CartItem): void { ... }
export function removeFromCart(skuKey: string): void { ... }
export function updateQuantity(skuKey: string, quantity: number): void { ... }
```

### Cart Popover & Validation

Cart Popover exists on every page using `StandardLayout.astro`, triggered by the cart-button FAB. Visibility is driven by `hideCartFAB` (per product) or `cartFabMode="auto"` (hide while the cart is empty), synced by `syncCartFabVisibility()` in `cart-init.js`.

It shows all one-time cart items, and easily allows updating quantities and removing items from cart. The subtotal is calculated via nanostores compute — simple displayPrice * quantity. It doesn't touch or involve the calc engine.

```ts
// validate-cart-products.ts
export const validateCartProducts = defineAction({
  input: z.object({ items: z.array(cartItemSchema) }),
  handler: async ({ items }) => {
    const products = await getCollection("products");
    // Returns items that no longer exist or have changed price/stock
    return { invalidItems: /* ... */ };
  },
});
```

**Stale/Broken Items Guard**: `cart-init.js` triggers `validation-cart-products.ts` on popover open and displays warnings for stale items. The goal was to prevent stale cart items from existing in the cases where you update and redeploy your site with updated products.

## Two-Lane Checkout

The checkout form uses a **Zod discriminated union** on `checkoutType`. The orchestrator routes to the correct payment gateway automatically.

TypeScript narrows the type based on `checkoutType`, so it's impossible to send subscription fields to the one-time gateway, or vice versa.

```ts
// checkout.model.ts
const checkoutPayload = z.discriminatedUnion("checkoutType", [
  z.object({
    checkoutType: z.literal("one_time"),
    items: z.array(oneTimeItemSchema),
    // one-time-specific fields
  }),
  z.object({
    checkoutType: z.literal("subscription"),
    items: z.array(subscriptionItemSchema),
    subscriptionSchedule: subscriptionScheduleSchema,
    // subscription-specific fields
  }),
]);
```


## Checkout Orchestrator

`createCheckoutSession` is the main action for all checkouts. This is the be-all-end-all of the checkout feature, the end goal is to generate the hosted checkout link to redirect the user to the active payment gateway and the hosted checkout session on the providers infra/domain.

**File**: `src/features/checkout/checkout.orchestrator.ts`

### Step-by-step flow

```
1. Validate input (Zod)
   ↓
2. Generate payload hash (SHA-256)
   ↓
3. Acquire idempotency lock (KV)
   ├─ Lock exists? → 409 CONFLICT (duplicate submission)
   └─ Lock acquired? → continue
   ↓
4. Run cart calculation + user save CONCURRENTLY
   ├─ resolveAndCalculate(payload)   → CartState
   └─ saveUser(payload, context)     → user data in session
   ↓
5. Route to payment gateway
   ├─ checkoutType === "one_time"     → getOneTimeGateway()
   └─ checkoutType === "subscription" → getSubscriptionGateway()
   ↓
6. Create payment session with gateway
   ↓
7. Save pending order to D1
   └─ insertPendingOrder({ db, id, orderId, email, type, totalAmount, ... })
   ↓
8. Return redirect URL to client
   ↓
   ON ERROR: release idempotency lock
```

### Key design decisions

-  **Handles both one-time and subscription checkout** - this is so both checkout lanes behave exactly the same, only using/calling different adapters, this allows for consistency in behavior and business logic
- **Step 4 runs concurrently** — `Promise.all([calc, saveUser])`, since both are not dependant an each other.
- **D1 insert is blocking** — throws if insert fails, preventing ghost orders (user charged but no order record).
- **Lock released on error** — user can retry without hitting 409.
- **No Hosted Checkout on Site** - The boilerplate intentionally doesn't handle the hosted checkout forms/sessions — pass the problem of security to those that spend millions maintaining it.

**If you want to host the checkout form on the site, instead of redirecting the user**:
* You will have to check how that implementation would work for the respective payment gateway. Stripe is the most common and easiest to implement.
* Should you want to do this, it's as simple as just changing the respective adapter and the api endpoint.
* This would also require a new checkout flow from the client side, as right now it's `checkout.astro` -> Redirect to Payment Gateway Domain. 
* You would have to decide which page to host the provider's form and how you want the client-side to work (fill in their details first, then payment? Or all at once?), then update the `checkout.astro` page or a new page with the hosted form accordingly.
* For the love of god, please think triple or quadruple times before you create your own custom form (like our Address Form) to collect PII and CC details — security risk is real so do yourself and your customers a favor and just be careful.


## Idempotency Lock

Prevents duplicate charges when the user refreshes the page or hits the back button after payment redirect.

**File**: `src/features/checkout/checkout.lock.ts`

### Lock lifecycle

```
acquireCheckoutLock(hash, KV)
  → KV.put(hash, "locked", { expirationTtl: 300 })
  → Returns true if key didn't exist (lock acquired)
  → Returns false if key already exists (duplicate)

processCheckout(...)
  → Checkout logic runs

completeCheckoutLock(hash, KV)
  → KV.put(hash, "completed")
  → Lock now permanent — any retry = 409

releaseCheckoutLock(hash, KV)
  → KV.delete(hash)
  → Called on error — allows retry
```

### Hash generation

```ts
const hash = await sha256(
  JSON.stringify(payload) + clientIP
);
```

SHA-256 of the checkout payload concatenated with the client's IP address. Ensures uniqueness per user per payload.

### KV binding

Uses the `IDEMP_CHKOUT_KV` namespace. Configured in `wrangler.jsonc`. See [[Configuration]] §2.


## Order Persistence (D1)

Orders are stored in Cloudflare D1 (SQLite). The `src/db/` module provides type-safe CRUD operations.

### Schema

**File**: `src/db/migrations/0001_create_orders_table.sql`

| Column | Type | Purpose |
|--------|------|---------|
| `id` | TEXT PK | Transaction ID (UUIDv4) — used for client lookups |
| `order_id` | TEXT | Human-readable order ID (e.g., `ORD-2026-XXXX`) |
| `customer_email` | TEXT | Customer email |
| `status` | TEXT | `pending`, `paid`, `failed`, `cancelled`, `refunded` |
| `fulfillment_status` | TEXT | `null`, `processing`, `shipped`, `delivered` |
| `type` | TEXT | `one_time` or `subscription` |
| `total_amount` | INTEGER | Total in cents |
| `checkout_payload` | TEXT | JSON string of the full checkout payload |
| `cart_state` | TEXT | JSON string of the resolved CartState |
| `subscription_id` | TEXT | Stripe subscription ID (for subscriptions) |
| `subscription_status` | TEXT | Stripe subscription status |
| `provider_order_id` | TEXT | Gateway's order ID (Chip-in purchase ID or Stripe session ID) |
| `expires_at` | INTEGER | Unix timestamp — pending orders expire |
| `order_tracking_id` | TEXT | External/Fulfillment tracking number |
| `user_tracking_id` | TEXT | External user tracking ID |
| `created_at` | INTEGER | Unix timestamp |
| `updated_at` | INTEGER | Unix timestamp |

### CRUD operations

**File**: `src/db/db.utils.ts`

#### `insertPendingOrder(params)` — CREATE

Called by the checkout orchestrator after payment session creation. **Blocking** — throws if insert fails to prevent ghost orders.

```ts
await insertPendingOrder({
  db: context.locals.runtime.env.DB,
  id: transactionId,         // UUIDv4
  orderId: "ORD-2026-XXXX",  // Human-readable
  email: "customer@email.com",
  type: "one_time",
  totalAmount: 4500,         // Integer cents ($45.00)
  payloadJson: JSON.stringify(payload),
  stateJson: JSON.stringify(cartState),
  providerOrderId: "chip-in-purchase-id",
  expiresInHours: 24,
});
```

#### `updateOrder(params)` — UPDATE

Called by webhook handlers when payment status changes. Supports atomic locks:

- `requirePendingStatus` — only updates if status is `pending` (prevents race conditions)
- `requireNonCancelledSubscription` — only updates active subscriptions
- Uses `RETURNING *` to get the full updated row

```ts
const order = await updateOrder({
  db,
  orderId: "ORD-2026-XXXX",
  status: "paid",
  fulfillmentStatus: "processing",
  subscriptionId: "sub_xxx",    // from Stripe webhook
  providerOrderId: "ch_xxx",    // from Chip-in webhook
  requirePendingStatus: true,   // atomic lock
});
```

#### `getOrderById(id)` — READ

Called by `getOrderStatus` action. Used by the checkout success page to poll for payment confirmation.

```ts
const order = await getOrderById(db, transactionId);
// Returns OrderRow or null
```

### Type generation

After any schema change, regenerate Cloudflare binding types:

```bash
npm run generate-types
```

This updates `worker-configuration.d.ts` with type-safe D1 bindings.


## Astro Actions Reference

Five of the six actions registered in `src/actions/index.ts` belong to cart & checkout. (`checkLiveStock` lives in [[Shop and Product UI#live-stock]].)

| Action | Input | Output | Used by |
|--------|-------|--------|---------|
| `getUser` | (none — reads session) | User session data | Checkout form (pre-fill) |
| `validateCartProducts` | `{ items: CartItem[] }` | `{ invalidItems }` | Cart popover (stale item check) |
| `calculateFinalPrice` | `{ items, deliveryMethod, promoCode? }` | `CartState` (pricing breakdown) | Checkout form (price preview) |
| `createCheckoutSession` | `CheckoutPayload` (discriminated) | `{ redirectUrl, sessionId }` | Checkout form (submit) |
| `getOrderStatus` | `{ transactionId }` | `OrderRow` or `null` | Success page (polling) |
| `checkLiveStock` | `{ slug }` | `LiveStockResult` | Product pages (live inventory) |


## Order Lifecycle

```
User submits checkout
  → createCheckoutSession
  → D1: status = "pending"
  → Redirect to payment gateway

Payment completed
  → Webhook received
  → Verify signature
  → updateOrder: status = "paid"
  → Trigger post-purchase workflows

Checkout success page
  → Poll getOrderStatus every 2s
  → status === "paid" → show confirmation
  → status === "failed" → redirect to failure page
  → Timeout after 5 min → show pending message
```


## Key files

| File | Purpose |
|------|---------|
| `src/features/cart/cart.store.ts` | Main cart (localStorage) |
| `src/features/cart/sub-cart.store.ts` | Subscription cart (sessionStorage) |
| `src/features/cart/cart.model.ts` | Cart item Zod schemas |
| `src/features/cart/validate-cart-products.ts` | Cart validation action |
| `src/features/cart/cart-init.js` | Client-side cart init |
| `src/features/cart/CartButton.astro` | Cart icon with count |
| `src/features/cart/CartPopover.astro` | Cart dropdown |
| `src/features/checkout/checkout.orchestrator.ts` | Main checkout action |
| `src/features/checkout/checkout.lock.ts` | Idempotency lock |
| `src/features/checkout/checkout.model.ts` | Checkout payload schemas |
| `src/features/checkout/checkout.utils.ts` | Order ID generation |
| `src/features/checkout/get-final-price.ts` | Price calculation action |
| `src/features/checkout/get-order-status.ts` | Order polling action |
| `src/features/checkout/checkout.ui.js` | Checkout form UI |
| `src/db/db.utils.ts` | D1 CRUD operations |
| `src/db/migrations/0001_create_orders_table.sql` | Orders table schema |
| `src/actions/index.ts` | Action registry |


## Next: [[Product Catalog]]
