
This page deals with everything related to payment processing and post-payment automation. 

> [!NOTE]
> This boilerplate and wiki uses "Chip-in" as the one-time checkout payment gateway provider and adapter. This is provider is specific to my region *(more localized features compared to Stripe)* hence the choice. 
>
> There's lots of payment gateway providers out there, and it's almost always recommended to use a local provider because they will offer better prices and have local payment methods that Stripe doesn't cover. 
> 
> Use the chip-in adapter as reference to create an adapter for your chosen payment gateway provider *(unless you live in Malaysia, in which case, guna je bro)*

## Factory + Adapter pattern

Payment gateways use the factory pattern, and each provider is their own adapter. This means you can have both `subs-stripe.adapter.ts` and `subs-gateway-x.adapter.ts` for subscriptions checkout, but only one may be active at a time.

Switch payment providers by changing one environment variable. Zero checkout code changes.

### Architecture

```
checkout.orchestrator.ts
        │
        ├─ checkoutType === "one_time"
        │       │
        │       ▼
        │  getOneTimeGateway()
        │       │
        │       ├─ ACTIVE_ONETIME_GATEWAY === "chip-in" → ChipInAdapter
        │       └─ ACTIVE_ONETIME_GATEWAY === "stripe"  → StripeOneTimeAdapter
        │
        └─ checkoutType === "subscription"
                │
                ▼
           getSubscriptionGateway()
                │
                ├─ ACTIVE_SUBSCRIPTION_GATEWAY === "stripe" → StripeSubscriptionAdapter
                └─ (add more providers)
```

### Adapter interface

Every gateway must implement:

```ts
interface PaymentGateway {
  createPaymentSession(params): Promise<GatewaySession>;
  verifyWebhookSignature(body: string, signature: string): boolean;
  normalizeWebhookPayload(event: unknown): NormalizedEvent;
}
```

| Method | Purpose |
|--------|---------|
| `createPaymentSession` | Creates a payment session with the provider. Returns redirect URL. |
| `verifyWebhookSignature` | Validates webhook authenticity (RSA for Chip-in, HMAC for Stripe). |
| `normalizeWebhookPayload` | Converts provider-specific event to normalized `PaymentEvent`. |

Normalization means post-purchase workflows and order updates never need to know which gateway was used.

Because the of the two-lane checkout implementation, you can equally have `ot-stripe.adapter.ts` for one-time checkout and `subs-stripe.adapter.ts` for subscriptions checkout. Completely isolated and decoupled, prevented unwanted side effects. *(and obviously you can abstract/create your own stripe.utils.ts if you'd like to share certain functions, but that's the beauty innit!)*.

---

## One-Time Payments (Adapter: Chip-in)

**Factory**: `src/features/payment-gateways/one-time/onetime.factory.ts`  
**Adapter**: `src/features/payment-gateways/one-time/onetime-chipin.adapter.ts`

### Environment variables

| Variable | Purpose |
|----------|---------|
| `ACTIVE_ONETIME_GATEWAY` | Set to `"chip-in"` |
| `CHIPIN_SECRET_KEY` | API authentication (Bearer token) |
| `CHIPIN_BRAND_ID` | Brand identifier |
| `CHIPIN_WEBHOOK_PUBLIC_KEY` | RSA public key for webhook verification |

### Flow

```
1. createPaymentSession(payload)
   → POST to Chip-in API: /purchases/
   → Returns { redirectUrl, purchaseId }

2. User completes payment on Chip-in's page

3. Chip-in sends webhook to /api/webhooks/chip-in
   → verifyWebhookSignature(body, header)
   → normalizeWebhookPayload(event)
   → updateOrder({ status: "paid", providerOrderId: purchaseId })
   → triggerPostPurchaseWorkflows(order)
```

### Webhook endpoint

**File**: `src/pages/api/webhooks/chip-in.ts`

Handles:
- `purchase.paid` → mark order as paid, trigger post-purchase
- `purchase.failed` → mark order as failed
- `purchase.refunded` → update refund status


## Subscription Payments (Adapter: Stripe)

**Factory**: `src/features/payment-gateways/subscriptions/subs.factory.ts`  
**Adapter**: `src/features/payment-gateways/subscriptions/subs-stripe.adapter.ts`

### Environment variables

| Variable | Purpose |
|----------|---------|
| `ACTIVE_SUBSCRIPTION_GATEWAY` | Set to `"stripe"` |
| `STRIPE_SECRET_KEY` | Server-side API key |
| `STRIPE_PUBLISH_KEY` | Client-side SDK key |
| `STRIPE_WEBHOOK_SECRET` | Webhook signing secret |

### Flow

```
1. createPaymentSession(payload)
   → Creates Stripe Checkout Session (mode: "subscription")
   → Returns { redirectUrl, sessionId }

2. User completes payment on Stripe's Checkout page

3. Stripe sends webhook to /api/webhooks/stripe
   → verifyWebhookSignature(body, header)
   → normalizeWebhookPayload(event)
   → updateOrder({ status: "paid", subscriptionId, providerOrderId })
   → triggerPostPurchaseWorkflows(order)
```

### Webhook endpoint

**File**: `src/pages/api/webhooks/stripe.ts`

Handles:
- `checkout.session.completed` → mark order as paid
- `invoice.paid` → recurring billing success
- `invoice.payment_failed` → payment failure
- `customer.subscription.deleted` → subscription cancelled

### Webhook idempotency

Stripe can re-deliver events. `stripe.ts` dedupes on the event id: it checks `IDEMP_CHKOUT_KV` for `wh_${eventId}` and skips if present, otherwise marks it processed (24h TTL) **before** the event switch. The adapter's normalizer also handles newer Stripe invoice shapes — `billing_reason`, and the subscription id nested under `parent.subscription_details.subscription` — so recurring `invoice.paid` events resolve their subscription correctly.

### Billing alignment

The Stripe adapter builds one of three checkout session configurations based on `cartState.subscriptionMetadata`:

| `billingAlignment` | `hasDeliverySchedule` | Stripe behavior |
|---------------------|----------------------|-----------------|
| `"anchored"` | `true` | **Manual one-time charge *(via mixed cart)* + trial_end**. Immediate full charge for first delivery. Trial period delays recurring billing until the anchor date. No proration. |
| `"anchored"` | `false` | **Native proration + billing_cycle_anchor**. Stripe prorates first period and anchors future cycles to the computed date. |
| `"rolling"` | (ignored) | **Standard recurring**. Billing date = purchase date shifted forward by interval offset (e.g., Jan 15 → Feb 15 for monthly). Snaps to last-day if target month is shorter. |

`billingAlignment` and `hasDeliverySchedule` originate from the [[subscription product type metadata|Product-Catalog#subscription-type-subscription]], resolved during cart resolution in the Calc Engine.


## Subscription Schedule

**File**: `src/features/payment-gateways/subscriptions/subscription-schedule.ts`

Resolves next billing and delivery dates. Defines four interval types with anchored/rolling scheduling.

| Code | Label | Per-interval | Billing interval | Multiplier | Anchor offset |
|------|-------|-------------|------------------|------------|---------------|
| `BIWK` | Fortnightly | 2x per Month | Month | 2× | +0 months |
| `MTH` | Monthly | Month | Month | 1× | +0 months |
| `BIMTH` | Bi-Monthly | 2 Months | 2 Months | 1× | +1 month |
| `YR` | Yearly | Year | Year | 12× | +1 year, −1 month |

- **Label** — user-facing interval description *(usually used in isolation or paired with something else, e.g. BIWK = Plan: Fortnightly)*.
- **Per-interval** — user-facing interval description *(used used by pairing with something else, e.g., BIWK = 1 Box / 2x per Month)*.
- **Billing interval** — user-facing billing cycle interval *(usually paired with the price, e.g., YR = $96 / Year)*.
- **Anchor offset** — shifts the billing date relative to the purchase month in anchored mode (date always lands on the 1st of the target month).
- **Multiplier** — applied last in the calc engine pipeline. Multiplies `subtotal` and `shipping` to cover the interval's full duration. See [[Calc Engine#Step 5 applySubscriptionMultiplier always runs]].

The `billingAlignment` option ("anchored" vs "rolling") controls how the next billing date is computed — see [Billing alignment](#billing-alignment) above.

---

## Adding a new gateway

To add a new payment provider:

1. **Create adapter** in `src/features/payment-gateways/one-time/` or `subscriptions/`:

    ```ts
    // onetime-stripe.adapter.ts (example for adding Stripe one-time)
    import type { OneTimePaymentGateway } from "../gateway.model";
    export class StripeOneTimeAdapter implements OneTimePaymentGateway {
      async createPaymentSession(payload) {
        // Create Stripe Checkout Session (mode: "payment")
      }
      
      verifyWebhookSignature(body, signature) {
        return stripe.webhooks.constructEvent(body, signature, secret);
      }
      
      normalizeWebhookPayload(event) {
        // Convert Stripe event to normalized format
      }
    }
    ```

2. **Register in factory**:

    ```ts
    // onetime.factory.ts
    export function getOneTimeGateway(): OneTimePaymentGateway {
      switch (import.meta.env.ACTIVE_ONETIME_GATEWAY) {
        case "chip-in": return new ChipInAdapter();
        case "stripe":  return new StripeOneTimeAdapter(); // ← add
        default:        throw new Error("Unknown gateway");
      }
    }
    ```

3. **Add env var** to `astro.config.mjs` `env.schema`.

---

## Post-Purchase Workflows

After a successful payment webhook, the post-purchase orchestrator takes the payload after running `updateOrder` func, then fans out to all configured channels.

**Why**:
* Often we have different systems that do different things, relying on sending the payload to a single system to run your whole PP workflow just seems risky.
* That's why this approach adopts the philosophy that the payload is sent to all systems that are setup. 
* This means you can send the same payload to a workflow that handles all notifications, another workflow that handles your fulfillment, etc. 
* This also allows you to grow your post-purchase workflow accordingly — start with only one then add more as you grow.

**File**: `src/features/post-purchase/pp.orchestrator.ts`

### Architecture

```
Webhook (payment confirmed)
  → normalize payload
  → triggerPostPurchaseWorkflows(order)

pp.orchestrator.ts:
  1. Build PostPurchasePayload (order + cart + customer data)
  2. Fan out to all active channels IN PARALLEL
     ├─ pp-make.adapter.ts     (if MAKE_WEBHOOK_URL is set)
     ├─ pp-backend.adapter.ts  (if POST_PURCHASE_BACKEND_URL is set)
     └─ pp-generic.adapter.ts  (if POST_PURCHASE_GENERIC_URL is set)
```

### Channel self-activation

Each channel checks for its env var. If not set, the channel is silently skipped. No errors, no config flags.

```ts
// pp.orchestrator.ts
const channels = [
  makeChannel,    // Checks MAKE_WEBHOOK_URL
  backendChannel, // Checks POST_PURCHASE_BACKEND_URL
  genericChannel, // Checks POST_PURCHASE_GENERIC_URL
].filter(c => c.isActive());

await Promise.all(channels.map(c => c.send(payload)));
```

### PostPurchasePayload

| Field | Source |
|-------|--------|
| Order data | D1 order row |
| Cart state | JSON from `cart_state` column |
| Customer | Email, address from session |
| Payment | Normalized gateway event |
| Products | Resolved from cart state |

### Available channels

| Channel | File | Env var | Purpose *(Examples)* |
|---------|------|---------|---------|
| Make.com | `channels/pp-make.adapter.ts` | `MAKE_WEBHOOK_URL`, `MAKE_WEBHOOK_API_KEY` | Automation (email, CRM, analytics) |
| Backend | `channels/pp-backend.adapter.ts` | `POST_PURCHASE_BACKEND_URL` | Internal backend/CRM |
| Generic | `channels/pp-generic.adapter.ts` | `POST_PURCHASE_GENERIC_URL` | Custom webhook |

### Adding a new post-purchase channel

1. Create adapter implementing `PostPurchaseChannel`:

    ```ts
    interface PostPurchaseChannel {
      isActive(): boolean;
      send(payload: PostPurchasePayload): Promise<void>;
    }
    ```

2. Add env var to `astro.config.mjs` `env.schema`
3. Add channel to `pp.orchestrator.ts` fan-out list

---

## Key files

| File | Purpose |
|------|---------|
| `payment-gateways/gateway.model.ts` | Normalized payment event schemas |
| `payment-gateways/gateway.utils.ts` | Variant description formatting |
| `payment-gateways/one-time/onetime.factory.ts` | One-time gateway factory |
| `payment-gateways/one-time/onetime-chipin.adapter.ts` | Chip-in adapter |
| `payment-gateways/subscriptions/subs.factory.ts` | Subscription gateway factory |
| `payment-gateways/subscriptions/subs-stripe.adapter.ts` | Stripe adapter |
| `payment-gateways/subscriptions/subscription-schedule.ts` | Interval resolver |
| `post-purchase/pp.orchestrator.ts` | Post-purchase fan-out |
| `post-purchase/pp.model.ts` | PostPurchasePayload + channel interface |
| `post-purchase/channels/` | Make.com, Backend, Generic adapters |
| `src/pages/api/webhooks/chip-in.ts` | Chip-in webhook handler |
| `src/pages/api/webhooks/stripe.ts` | Stripe webhook handler |


## Next: [[Collections System]]
