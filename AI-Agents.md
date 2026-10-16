
If you use AI coding tools (Cursor, Copilot, OpenCode, etc.) with this boilerplate — this page explains what's available by default. 

The boilerplate ships with two things that help with AI/LLM assisted-coding: `AGENTS.md` at the repo root and a `.docs/` knowledge base. Together they give the agent project-specific constraints, patterns, and local third-party API/library references.

Because I don't practice a "lord-take-the-wheel"-approach when it comes to using LLMs, the approach below focuses more on short, bite-sized implementations, rather than full feature-wide development. Whether this is helpful or not, you can decide based on your workflow and use accordingly.

`AGENTS.md` or the `.docs/` are purely references, you can delete them and nothing is impacted in the boilerplate.

## AGENTS.md

**File**: `AGENTS.md` (repo root)

Self-explanatory if you're used to using LLMs. By default, the file contains essential boilerplate-related constraints and key details.

> [!NOTE]
> It's helpful for you give this a quick read to make sure that it's aligned with how you want the LLM to behave and understand what constraints the agent is operating under.

## .docs/ — Agent Knowledge Base

**Directory**: `.docs/`

1. `.docs/ref/`: Covers documentation for third-party APIs or libraries, you can get the LLM to `webfetch` or use `ctx7` then create the file in here so you have the docs in the project for easy reference. These files are in the boilerplate by default *(note: last fetched on Apr 2026, might be stale if you're reading this far off in the future)*:
    * 13 files on `Astro`
    * 14 files on `Cloudflare`
    * 10 files on `Stripe`
2. `.docs/standards/`: Covers project specific standards and rules, you can add these as you go if you want the LLM to follow specific conventions when working on your project. Currently there are these files in the boilerplate by default:
    * `astro-components-rules.md`:  Web Component co-location, CSS scoping, innerHTML compatibility for QVM 
    * `assets-handling-rules.md`: Three-tier asset strategy, R2 vs public vs src/assets 
    * `backend-tests.md`:  Vitest patterns, integer cents enforcement, AAA, MSW mocking 
    * `mdx-content-rules.md`: Build-time MDX component auto-import (scopes, no-import authoring) 
    * `brand-voice.md`: Customer-facing copy skeleton + AI-filler ban 
    * `blog-copy-conventions.md`: Blog/editorial copy conventions 
    * `blogpost-voice-calibration-log.md`: Empty voice-calibration template 
3. `.docs/product-seo-tool/` and `.docs/blogpost-generation-engine/`: Zero-dependency Node tooling for product SEO and blog post generation *(DataForSEO-backed, market config is env-driven via `DF_LOCATION_*`)*.
4. `.docs/.manifest.json`: Registry of every doc file. The `when_to_use` field is most important one — it tells the agent which docs to load based on the current task. You can pass this to the agent so they don't explore the whole `.docs/` dir to find what they need. Each entry looks like this:

```json
{
  "filename": "standards/astro-components-rules.md",
  "source": "Local Project",
  "library": "standards",
  "topic": "Astro Components & Web Components Rules",
  "when_to_use": "Building interactive Astro components with Web Components for QVM injection..."
}
```

---

## Key files

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent instruction file — read first on repo open |
| `.docs/.manifest.json` | Doc registry — agent discovers relevant docs via `when_to_use` |
| `.docs/standards/astro-components-rules.md` | Web Component & innerHTML rules |
| `.docs/standards/backend-tests.md` | Backend testing standards |
| `.docs/standards/assets-handling-rules.md` | Asset strategy rules |
| `.docs/standards/mdx-content-rules.md` | MDX auto-import + content authoring rules |
| `.docs/standards/brand-voice.md` | Copy skeleton + AI-filler word ban |
| `.docs/product-seo-tool/` | Product SEO keyword research tool (DataForSEO) |
| `.docs/blogpost-generation-engine/` | Blog post research → draft pipeline |
| `.docs/ref/astro/` | Astro API references (13 files) |
| `.docs/ref/cloudflare/` | Cloudflare API references (14 files) |
| `.docs/ref/stripe/` | Stripe API references (10 files) |


## Next: [[Testing]]
