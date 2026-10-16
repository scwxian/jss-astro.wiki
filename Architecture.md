
Design patterns, data flow, and tech stack. This page explains **how** the system works, for where files live and what they do, see [[Project Structure]]).

## Design patterns

The boilerplate uses 7 patterns consistently across the different features.

### 1. Pipeline / Modifier

Calc engine chains pure functions that transform state immutably. Each modifier is `(CartState) => CartState`.

```ts
// pipeline.ts
const pipeline = [
  applyBasePrice,
  applyPromos,
  applyShipping,
  applyTaxes,
  applySubscriptionMultiplier,
];

// Run the chain
const finalState = pipeline.reduce(
  (state, modifier) => modifier(state, config),
  initialState
);
```

**Where**: `src/features/calc-engine/pipeline.ts`, `modifiers/`  
**Why**: 
* Each stage easily testable in isolation. 
* Config-driven enable/disable per modifier.
* No side effects — same input always produces same output, exactly what is needed to calculate how much to charge users.

### 2. Factory + Adapter

Payment gateways use a factory that returns a typed adapter. Switch providers by changing one env var.

```ts
// Factory returns interface
function getOneTimeGateway(): OneTimePaymentGateway {
  switch (ACTIVE_ONETIME_GATEWAY) {
    case "chip-in": return new ChipInAdapter();
    case "stripe":  return new StripeOneTimeAdapter();
    default:        throw new Error(`Unknown gateway: ${ACTIVE_ONETIME_GATEWAY}`);
  }
}

// Adapter interface
interface OneTimePaymentGateway {
  createPaymentSession(payload): Promise<GatewaySession>;
  verifyWebhookSignature(body, signature): boolean;
  normalizeWebhookPayload(event): NormalizedEvent;
}
```

**Where**: `src/features/payment-gateways/one-time/`, `subscriptions/`  
**Why**:
* Zero checkout code changes when switching providers. 
* Add new gateway by simply implementing the interface + add case to factory. 
* The intention is to easily switch between payment gateways if one is ever down, causing issues or changes terms/pricing that pisses you off, without having to redeploy the site.

See [[Payment Gateways and Post-Purchase]].

### 3. Orchestrator

Complex multi-step operations use an orchestrator pattern. Coordinates concurrent tasks, handles errors, manages state transitions.

```ts
// checkout.orchestrator.ts
export const createCheckoutSession = defineAction({
  input: checkoutPayloadSchema,
  handler: async (payload, context) => {
    // 1. Acquire idempotency lock
    const lock = await acquireCheckoutLock(hash, context.locals.runtime.env);
    if (!lock) throw new ActionError({ code: "CONFLICT" });

    try {
      // 2. Run calc + user save concurrently
      const [cartState, user] = await Promise.all([
        resolveAndCalculate(payload),
        saveUser(payload, context),
      ]);

      // 3. Route to payment gateway
      const gateway = payload.checkoutType === "subscription"
        ? getSubscriptionGateway()
        : getOneTimeGateway();
      const session = await gateway.createPaymentSession({ cartState, user });

      // 4. Save pending order to D1
      await insertPendingOrder({ db, id, orderId, ... });
      
      return session;
    } catch (error) {
      await releaseCheckoutLock(hash, context.locals.runtime.env);
      throw error;
    }
  },
});
```

**Where**: `src/features/checkout/checkout.orchestrator.ts`, `src/features/post-purchase/pp.orchestrator.ts`  
**Why**:
* Single responsibility per step, functional and easy to see how the data moves from Step 0 -> Finish.
* Error boundaries clear, easier to diagnose where, what and why failed.
* Concurrent operations where possible, cause Cloudflare Workers have limited compute time.

### 4. Idempotency

All writes are idempotent-by-design. Four mechanisms guard against retries, replays, and double-sends:

- **Checkout Lock** (KV, SHA-256 hash) — duplicate submissions return existing URL, preventing double-charge.
- **Webhook Updates** (D1, atomic `WHERE status = 'pending'`) — silently skips duplicate events.
- **Webhook Event Dedup** (KV, `wh_${eventId}` → 24h TTL) — Stripe re-deliveries are skipped before processing.
- **Alert Deduplication** (KV, per-channel hash → 5-min TTL) — prevents notification spam.

```
Client sends checkout payload
  → SHA-256 hash of payload + client IP
  → KV.put(hash, "processing")
  → Duplicate → KV.get → return existing checkout URL
  → Success   → KV.put(hash, "completed")
  → Failure   → KV.delete(hash)  // release lock
```

**Where**: `src/features/checkout/checkout.lock.ts`, `src/db/db.utils.ts`, `src/features/log-alert/notify-team.ts`
**Why**: Foundational correctness guarantee. Charges, order state transitions, and team alerts must survive browser retries, provider webhook replays, and infrastructure double-sends without side effects.

### 5. Web Components (Vanilla JS)

All Interactive UI uses Custom Elements. Registered once. Guard pattern prevents double registration and memory leaks.

```js
// carousel.js
if (!customElements.get("product-carousel")) {
  class ProductCarousel extends HTMLElement {
    connectedCallback() { /* init */ }
  }
  customElements.define("product-carousel", ProductCarousel);
}
```

**Where**: `src/components/Carousel/`, `BentoCarousel/`, `DatePicker/`, `QuickViewModal/`, `VariantSelector/`  
**Why**: 
* No framework dependency. 
* Progressive enhancement — works without JS, enhanced when JS loads. 
* Co-located with Astro components for innerHTML compatibility.
* Separated as standalone .js file instead of stored inside the .astro file to allow for dynamic loading by the QuickViewModal (or else the interactions won't work)
* If you're confident that the component will never be used by any product pages, then you can just put the JS inside the .astro file.

### 6. Zod-First Types

Every API boundary defined by Zod schemas. Types derived via `z.infer<>`. Never hand-written interfaces for checkout payloads, cart items, products, users.

```ts
// content.config.ts — product schema
export const productSchema = z.discriminatedUnion("type", [
  baseProductSchema.extend({ type: z.literal("physical"), ... }),
  baseProductSchema.extend({ type: z.literal("subscription"), ... }),
  baseProductSchema.extend({ type: z.literal("digital"), ... }),
]);

// Type derived from schema — never manually written
export type ProductData = z.infer<typeof productSchema>;
```

**Where**: `content.config.ts`, `checkout.model.ts`, `cart.model.ts`, `user.model.ts`, `shared.model.ts`  
**Why**: 
* Single source of truth. 
* Runtime validation + TypeScript types from same definition. 
* Impossible to have type/schema drift.
* Easily know what your data structure looks like as you pass data around the app.

### 7. Discriminated Unions

Result types use a `status` or `type` field for exhaustive handling. TypeScript narrows automatically.

```ts
// checkout.model.ts
const checkoutPayload = z.discriminatedUnion("checkoutType", [
  z.object({ checkoutType: z.literal("one_time"), /* one-time fields */ }),
  z.object({ checkoutType: z.literal("subscription"), /* subscription fields */ }),
]);

// TypeScript narrows based on checkoutType
if (payload.checkoutType === "subscription") {
  // payload is typed as subscription payload
}
```

**Where**: `checkout.model.ts`, `content.config.ts` (product types), `gateway.model.ts`  
**Why**: Compile-time guarantee that all variants are handled. Impossible to send wrong payload to wrong gateway.


## Data flow

```
User Browser                          Cloudflare Workers
    │                                       │
    ├─ Cart (localStorage)                  ├─ KV: SESSION (HttpOnly PII)
    ├─ Sub-Cart (sessionStorage)            ├─ KV: IDEMP_CHKOUT_KV (locks)
    ├─ Web Components (vanilla JS)          ├─ KV: NOTIFY_DEDUP_KV (rate limit)
    │                                       ├─ D1: Orders DB
    ├─ Astro Actions ────────────────────►  ├─ R2: User Assets
    │  ├─ validateCartProducts              │
    │  ├─ calculateFinalPrice               ├─ Calc Engine Pipeline
    │  ├─ createCheckoutSession             │   basePrice → promos → shipping
    │  ├─ getOrderStatus (called by PP)     │   → taxes → subscription multiplier
    │  └─ checkLiveStock                    │
    │                                       │
    │                                       ├─ Payment Gateway Factory
    │                                       │   ├─ Chip-in Adapter
    │                                       │   └─ Stripe Adapter
    │                                       │
    └─ Webhook Endpoints  ◄─────────────────┤
       └─ /api/webhooks/*  ──────────────►  └─ Post-Purchase (Make.com etc.)
```


## Data layer

| Store | Technology | Purpose | Where used |
|-------|-----------|---------|------------|
| Cart state | nanostores `persistentMap` (localStorage) | One-time cart | Browser |
| Sub-cart state | nanostores `persistentMap` (sessionStorage) | Subscription cart | Browser |
| Orders | Cloudflare D1 (SQLite) | Order persistence | Server (checkout, webhooks) |
| Sessions | Cloudflare KV (`SESSION`) | HttpOnly PII storage | Server (Astro Sessions) |
| Locks | Cloudflare KV (`IDEMP_CHKOUT_KV`) | Checkout idempotency | Server (checkout orchestrator) |
| Alert dedup | Cloudflare KV (`NOTIFY_DEDUP_KV`) | Notification rate limiting | Server (alert system) |
| Assets | Cloudflare R2 | Content images/videos | Server + Build (getAssetUrl) |
| Content | MDX files (content collections) | Products + blog | Build-time (static generation) |


## Tech stack

| Dependency | Purpose |
|-----------|---------|
| [Astro 7](https://astro.build) | Static site + server actions |
| [@astrojs/cloudflare](https://docs.astro.build/en/guides/integrations-guide/cloudflare/) | Workers adapter (sessions, KV bindings) |
| [@astrojs/mdx](https://docs.astro.build/en/guides/markdown-content/) | MDX content |
| [@astrojs/sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/) | Auto-generated sitemap |
| [nanostores](https://github.com/nanostores/nanostores) | Reactive client state (`atom`/`computed`) |
| [@nanostores/persistent](https://github.com/nanostores/persistent) | localStorage/sessionStorage-backed stores |
| [flatpickr](https://flatpickr.js.org) | Date picker (Web Component wrapper) |
| [Vitest](https://vitest.dev) | Testing (edge-runtime) |
| [MSW](https://mswjs.io) | API mocking |
| [wrangler](https://developers.cloudflare.com/workers/wrangler/) | Cloudflare CLI |


## Feature-sliced layout

```
src/features/{domain}/
  ├── *.model.ts        # Zod schemas + interfaces + TypeScript types
  ├── *.store.ts        # Nanostores (if client state)
  ├── *.orchestrator.ts # Multi-step coordinator (if complex flow)
  ├── *.astro           # UI components
  ├── *.js              # Client-side JS
  └── *.test.ts         # Tests
```

Each feature is self-contained. Cross-feature dependencies:
- `cart` → `calc-engine` (cart items resolved via calc engine)
- `checkout` → `calc-engine` (pricing during checkout)
- `checkout` → `payment-gateways` (routing to provider)
- `payment-gateways` → `post-purchase` (webhook triggers)

## File conventions

| Extension | Role | Example |
|-----------|------|---------|
| `.ts` | Server logic, types, stores, actions | `cart.store.ts`, `checkout.orchestrator.ts` |
| `.js` | Client-side vanilla JS | `cart-init.js`, `checkout.ui.js` |
| `.astro` | Components, pages, layouts | `ProductCard.astro`, `index.astro` |
| `.mdx` | Content (products, blog) | `generic-physical.mdx` |
| `.test.ts` / `.test.js` | Tests | `checkout.lock.test.ts` |


## Next: [[Calc Engine]]
