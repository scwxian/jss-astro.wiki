
Structured logging, critical alerting, and multi-channel team notifications with two independent deduplication systems. Replaces `console.*` with a purpose-built utility. 

If things go sideways in prod, you'll hear about it — but only the same error every 5 mins.

> [!TIP]
> **NEVER use `console.log`, `console.error`, etc.** Always use the `logger` utility. The `alert` function handles CRITICAL severity events and can notify the team.

## Logger

**File**: `src/features/log-alert/logger.ts`

### Severity levels

| Level | Method | When to use |
|-------|--------|------------|
| `debug` | `logger.debug()` | Development-only details. Normally hidden. |
| `info` | `logger.info()` | Normal operations (order created, cart validated) |
| `warn` | `logger.warn()` | Recoverable issues (stale cart item, rate limit hit) |
| `error` | `logger.error()` | Operation failures (payment declined, D1 insert failed) |
| `critical` | `logger.critical()` | System-level failures — **always prints** + **stack trace** |


### Usage

```ts
import { logger } from "@log-alert/logger";

logger.info(
  { component: "Checkout" },
  "Order created",
  { orderId: "ORD-123" }
);

logger.error(
  { component: "DB" },
  "Failed to insert order",
  error
);
```

First argument is `{ component }`. Second is a message. Third (optional) — any extra data or error.

### When logs actually appear

Logger uses a tiered print policy so you don't spam the console in prod:

| Environment | Prints |
|-------------|--------|
| **Dev** (local) | All levels |
| **Prod — server** | `warn`, `error`, `critical` |
| **Prod — client** | Nothing (unless debug mode on) |

`critical` is the exception — it **always** prints, regardless of environment, and adds a stack trace via `console.trace()`. If prod is on fire, this is the level that screams.

### Debug mode

For client-side debugging in prod, enable debug mode in the browser console:

```js
localStorage.setItem("DEBUG", Date.now().toString());
// Reload page — all log levels now visible
```

Expires after 1 hour. The key is literal `"DEBUG"` (uppercase).


## Notification fan-out

**File**: `src/features/log-alert/notify-team.ts`

When `alert()` fires, `notifyTeam()` fans out to all configured channels in parallel.

### Production guard

`notifyTeam` checks `env.SITE_URL` — if it's missing (local dev), **no notifications are sent**. This prevents you from accidentally pinging your team every time you test a failure path locally. 

The test endpoint and standalone test script (see below) bypass this guard.

### Channel model

**File**: `src/features/log-alert/notify-channel.model.ts`

```ts
interface NotifyChannel {
  readonly name: string;
  send(payload: NotifyPayload): Promise<void>;
  isConfigured(): boolean; // Checks its env var
}
```

### Available channels

| Channel | Adapter | Env var |
|---------|---------|---------|
| Google Apps Script (email) | `channels/notify-gas.adapter.ts` | `GOOGLE_SCRIPT_WEBHOOK_URL` |
| Slack | `channels/notify-slack.adapter.ts` | `NOTIFY_SLACK_WEBHOOK_URL` |
| Generic webhook | `channels/notify-generic.adapter.ts` | `NOTIFY_GENERIC_WEBHOOK_URL` |

Each adapter self-checks via `isConfigured()` — if its env var isn't set, it's silently excluded from the fan-out:

```ts
const active = channels.filter((c) => c.isConfigured());
```

No config file to edit. Set the env var, deploy, the channel goes live.

### Retry logic

Each channel gets 1 retry with exponential backoff (1s → 2s, because Cloudflare Worker has limited compute time on free). If both attempts fail, the error is logged at `critical` level (but no re-notification — the dedup system handles that). Failed channels don't block other channels — `Promise.allSettled` keeps the channels independent from each other.

### Per-channel deduplication

After a channel successfully delivers a notification, it stores a dedup marker in KV to prevent spamming the same error:

1. Generate a dedup key: `notify:{channel}:{component}:{operation}:{sha256_hash}`
2. The hash covers `component:operation:errorMessage` — same error re-notified? Skipped.
3. If KV has no entry: send notification → store marker (TTL: 5 min)
4. If KV has an entry: skip this channel entirely

The TTL means the same error can fire again after 5 minutes. The logics is that if it's still failing 5 minutes later, it's worth another ping.

### NotifyPayload shape

The payload sent to every channel:

```ts
{
  severity: "critical" | "warning" | "info",
  component: string,
  operation: string,
  error: Error | string,
  context?: {
    eventType?: string,
    requestId?: string,
    userId?: string,
    orderId?: string,
    transactionId?: string,
    cartState?: unknown,
    metadata?: Record<string, unknown>,
  }
}
```

The GAS adapter uses `teamEmails` (exported from notify-team.ts, defaults to `["admin@example.com"]`) as recipients. The Slack adapter sends a compact text payload. The generic adapter sends the full JSON. 

Update according to what works and makes sense for your team.


## Two deduplication systems

There are two independent dedup systems:

| System | Used by | Mechanism | Key |
|--------|---------|-----------|-----|
| **Counter-based** | `alertWithRateLimit()` | Count occurrences in time buckets. Notify when count == threshold. This determines how much times an error has to happen before an alert() is fired. | `ratelimit:{component}:{operation}:{bucket}` |
| **Hash-based** | `notifyTeam()` per-channel | SHA-256 of error content. Skip if same error already delivered. This prevents the same error from being sent if it's fired within a specific time period *(Default 5 mins)* | `notify:{channel}:{component}:{operation}:{hash}` |


* Counter-based = "Don't tell me until it's happened N times."
* Hash-based = "Don't tell me twice about the same error."

Both share the `NOTIFY_DEDUP_KV` namespace.


## Testing

### API endpoint

**File**: `src/pages/api/test-notify.ts`

```
POST /api/test-notify
Headers: Authorization: Bearer <NOTIFY_SECRET>
```

Sends a test notification through all active channels. Useful for verifying the webhook URL is working in prod.

### Standalone test script

**File**: `src/features/log-alert/notify-team.test.js`

Run locally to bypass the prod guard and test webhook delivery:

```bash
node src/features/log-alert/notify-team.test.js
```

Loads `.env` for secrets, constructs a test payload, and fires whichever channel is configured. No dedup, no retry, no prod check — just a straight webhook call. Useful during initial setup or debugging a specific channel.


## Adding a new notification channel

1. Create an adapter class implementing `NotifyChannel` (`name`, `isConfigured`, `send`)
2. Add its env var to `astro.config.mjs` `env.schema`
3. Register it in `notify-team.ts` channels array

That's it. The self-activation pattern handles the rest — if the env var isn't set, the channel is ignored.


## Key files

| File | Purpose |
|------|---------|
| `log-alert/logger.ts` | Structured logger with tiered print policy |
| `log-alert/alert.ts` | Alert + rate-limited alert (counter dedup) |
| `log-alert/notify-team.ts` | Fan-out orchestrator with retry + hash dedup |
| `log-alert/notify-channel.model.ts` | Channel interface |
| `log-alert/channels/notify-gas.adapter.ts` | Google Apps Script email adapter |
| `log-alert/channels/notify-slack.adapter.ts` | Slack webhook adapter |
| `log-alert/channels/notify-generic.adapter.ts` | Generic webhook adapter |
| `log-alert/notify-team.test.js` | Standalone channel test (bypasses prod guard) |
| `pages/api/test-notify.ts` | API test endpoint |


## Next: [[User Sessions and PII]]
