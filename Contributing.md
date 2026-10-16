
Contributions are welcome. Bug fixes, new payment gateways, notification channels — if it improves the boilerplate, great! 

I'm shit at tests, so the boilerplate lacks backend unit/integration and E2E tests, if you'd like to contribute there, more than welcome.

The bar is honestly quite low at the moment:
1. Make sure the Astro build passes
2. For new components and features, it has to be generic and widely-applicable *(not for a specific or niche use-case)* along with one example for reference

If you're unsure whether something belongs, just open an issue or discussion!

## Ways to contribute

| Contribution | What it means |
|-------------|---------------|
| **Bug fixes** | Found something broken? Open an issue + PR |
| **New payment gateways** | Implement the adapter interface for a new provider |
| **New notification channels** | Add Telegram, Discord, or any `NotifyChannel` adapter |
| **New post-purchase channels** | Add Make.com alternative, CRM integration, etc. |
| **Documentation** | Improve wiki pages, fix errors, add clarity |
| **Feature requests** | Open an issue to discuss |


## Extension points

The boilerplate is designed to be extended without modifying core logic. Each integration point has the same pattern: implement an interface, register it, add env vars.

| Task | Steps | See |
|------|-------|-----|
| **New payment gateway** | 1. Implement `OneTimePaymentGateway` or `SubscriptionGateway` interface<br>2. Register in `onetime.factory.ts` or `subs.factory.ts`<br>3. Add env vars to `astro.config.mjs`<br>4. Add webhook handler in `src/pages/api/webhooks/` | [[Payment Gateways and Post-Purchase]] |
| **New notification channel** | 1. Implement `NotifyChannel` interface<br>2. Add env var to `astro.config.mjs`<br>3. Add to `notify-team.ts` fan-out list | [[Logging Alerts and Notifications]] |
| **New post-purchase channel** | 1. Implement `PostPurchaseChannel` interface<br>2. Add env var to `astro.config.mjs`<br>3. Add to `pp.orchestrator.ts` fan-out list | [[Payment Gateways and Post-Purchase]] |
| **New stock provider** | 1. Implement `LiveStockProvider` interface<br>2. Register it in `ls.orchestrator.ts`<br>3. Set `ACTIVE_STOCK_PROVIDER` | [[Shop and Product UI#live-stock]] |


> [!TIP]
> All extensions follow the **Factory + Adapter** pattern. See [[Architecture]] for the pattern reference.


## Next: [[Troubleshooting and FAQ]]
