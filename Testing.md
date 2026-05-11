
TBH I'm shit at tests, so the boilerplate ships with barely any — just enough to cover the two most dangerous corners: duplicate charges and date math. 

> [!TIP]
> `.docs/standards/backend-tests.md` has agent-readable test standards if you use AI coding tools (Cursor, Copilot, etc.) to generate tests. See [[AI Agents]] for how the `.docs/` knowledge base works.

## Commands

```bash
npm test                  # Watch mode (re-run on file changes)
npm run test:run          # Single run (CI-friendly)
npm run test:coverage     # Single run + coverage report
npm run test:ui           # Vitest UI dashboard
```

## Test tooling

Defined in `package.json` — all set up to work after `npm install`:

| Tool | Purpose |
|------|---------|
| [Vitest](https://vitest.dev) | Test runner (no config needed, auto-discovers `.test.ts` files) |
| [MSW](https://mswjs.io) | Mock external HTTP APIs (Stripe, Chip-in) |
| `@vitest/coverage-v8` | Coverage reports |
| `edge-runtime` | Simulate Cloudflare Workers runtime in tests |


No `vitest.config.ts` exists. Vitest picks up `.test.ts` / `.test.js` files with default settings. Add one when you need path aliases or custom environments.

## What's tested

Only two modules have tests, cause they might cost users real money if it's wrong:

| Test file | What it covers | Why |
|-----------|---------------|-----|
| `checkout/checkout.lock.test.ts` | KV idempotency lock — acquire, complete, release, duplicate detection | Prevents double-charging |
| `payment-gateways/subscriptions/subscription-schedule.test.ts` | Billing date math — anchored/rolling schedules, month-end overflow, leap years | Determines Stripe charge amounts and dates |


## How to add tests

- **Create a `.test.ts` file** next to the module — no separate `__tests__/` directory.
- **Import from `vitest`**: `describe`, `it`, `expect`, `vi`.
- **Mock dependencies** with `vi.fn()` for KV/D1 bindings. Use MSW for external HTTP calls.
- **Existing test files to reference**:
  - `features/checkout/checkout.lock.test.ts` — KV mocking with `vi.fn()`, AAA pattern
  - `features/payment-gateways/subscriptions/subscription-schedule.test.ts` — date mocking, factory pattern
  - `.docs/standards/backend-tests.md` — agent-readable standards (useful for AI-assisted test generation)


## Next: [[Contributing]]
