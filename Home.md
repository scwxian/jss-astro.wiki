# JSS Astro E-commerce Boilerplate Wiki

> [!TIP]
> The whole architecture is built feature-sliced to be modular and easily customizable.
> The goal of the wiki aims to explain how the specific feature works and the logic behind the decision.
> Feel free to open a discussion if you have any questions.

## 🏠 Overview

- [[Getting Started]]: First setup. Prerequisites, installation, first dev run, next steps.
- [[Configuration]]: Complete reference: site info, Cloudflare resources, env vars, categories, fonts, images, session.
- [[Customization Checklist]]: Step-by-step guide to turn the boilerplate into your own.

## 🏗️ Architecture

- [[Project Structure]]: Complete directory tree with one-line descriptions.
- [[Architecture]]: Design patterns, data flow, tech stack, how the system works.

## 🧩 Core Systems

- [[Calc Engine]]: Shows how the deterministic pricing pipeline hows — pure functions, integer-cent math, config-driven modifiers.
- [[Cart and Checkout]]: Explains the dual cart system, two-lane checkout orchestrator, idempotency lock, D1 orders, Astro Actions.
- [[Product Catalog]]: The MDX product catalog with Zod-validated content collections. Variants, inventory, categories.
- [[Blog System]]: MDX blog with hub/category/author/post routes, draft preview, and Schema.org enrichment.
- [[Payment Gateways and Post-Purchase]]: Explains the Factory+Adapter pattern for payment providers, webhook handling and post-purchase workflows.
- [[Collections System]]: The content-agnostic browsing layer — pagination, infinite scroll, category navigation, breadcrumbs. Works with any Astro content collection.
- [[Shop and Product UI]]: Product display and purchasing UI. Variant selectors, add-to-cart flow, QuickView modal, subscription forms, product-level SEO.
- [[Logging Alerts and Notifications]]: The lightweight logger util replacing console.* calls, includes critical alerting with KV-backed rate limiting.
- [[User Sessions and PII]]: How save/get/delete user data is handled via HttpOnly session storage, no PII in localStorage.

## 🎨 Frontend

- [[UI Components and Overlays]]: A list of all pre-built UI components — carousels, bento carousel, forms, embeds, tooltips, overlays management system.
- [[Pages and Routing]]: A list of all pre-built pages, routes, layouts with explainer on layout composition hierarchy.
- [[SEO and Metadata]]: All about SEO, such as Schema.org JSON-LD, Open Graph/Twitter meta, product structured data, robots directives.
- [[Styles and Theming]]: Vanilla CSS with central theming via `theme.css`. You can keep or replace with Tailwind/Panda.
- [[Assets and Images]]: Three-tier asset strategy: R2 content, public/ system, src/assets/ UI graphics.

## 🛠️ Development

- [[AI Agents]]: AGENTS.md and .docs/ knowledge base for AI coding tools with a LLM-friendly design.
- [[Testing]]: Vitest + edge-runtime + MSW. Commands, test patterns, coverage targets.
- [[Contributing]]: Ways to contribute to the project *(if you'd like)*.
- [[Deployment]]: Deployment methods with Cloudflare Workers *(and alternatives)*.

## 📚 Reference

- [[Troubleshooting and FAQ]]: Common issues and diagnostic steps.


## Why JSS?

- **Static-first, no JS frameworks**: Pages render from static HTML. JavaScript only enhances (cart, checkout, carousels). No React, Vue, Svelte, or Tailwind overhead.
- **Copy-paste feature slicing**: Every `src/features/` folder is self-contained. Pull just the cart, checkout, or catalog into any existing Astro project.
- **No platform lock-in**: Own all code under MIT. Deploy to any Cloudflare account. Switch payment gateways with one env var. No vendor SaaS dependency.
- **Code-first product management**: Products as `.mdx` files in your repo. Git-tracked, PR-reviewable. 
- **Edge-native, serverless stack**: Astro 7 on Cloudflare Workers. D1 (SQLite), KV, R2 for storage. No VPS, no Docker, no database server.

## License

MIT: commercial use allowed. Copyright notice required in source copies.
