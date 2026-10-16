
This page contains information on Schema.org structured data, Open Graph / Twitter meta tags, and the site configuration that feeds all SEO generators.

Two universal components (`Meta.astro`, `Schema.astro`) live in `BaseLayout` — every page gets them. Feature-specific schema builders (Product, Collection, Blog) plug into `Schema.astro` via its `item` / `additionalItems` props. All of them read from `siteInfo.js` (hub SEO comes from `shopHubSEO.js` / `blogHubSEO.js`).

## Meta.astro — HTML Head Tags

**File**: `src/layouts/modules/Meta.astro`

Generates all `<head>` tags. Included by `BaseLayout` — affects every page.

| Prop | Type | Default | Purpose |
|------|------|---------|---------|
| `title` | `string` | Required | `<title>` tag |
| `description` | `string` | Required | `<meta name="description">` |
| `href` | `string` | Required | Canonical URL |
| `image` | `string` | `siteInfo.socialShareImage` | OG/Twitter image |
| `type` | `string` | `"website"` | OG type (`website`, `product`, `article`) |
| `noindex` | `boolean` | `false` | Block indexing |
| `nofollow` | `boolean` | `false` | Block link following |
| `price` | `string` | — | Product price (OG product meta) |
| `currency` | `string` | — | Price currency (OG product meta) |
| `availability` | `string` | — | Product availability (OG product meta) |
| `condition` | `string` | — | Product condition (OG product meta) |

**Generated tags**:
- **Basic**: `<meta charset>`, `<meta viewport>` (with `viewport-fit=cover` for iOS), `<meta robots>` (`index|noindex` + `follow|nofollow`), `<link canonical>`
- **Favicons** (from `public/meta-assets/`): `favicon-96x96.png`, `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `site.webmanifest`
- **Open Graph**: `og:type`, `og:url`, `og:site_name`, `og:title`, `og:description`, `og:image`
- **Twitter**: `twitter:title`, `twitter:description`, `twitter:image`, `twitter:card` (`summary_large_image`), `twitter:url`
- **Product** (only when `price` is passed): `product:price:amount`, `product:price:currency`, `product:availability`, `product:condition`
- **Theme color**: `#ffffff` (light), `#000000` (dark)

Robots carry only `index|noindex` + `follow|nofollow`. AI-scraper directives live in `public/robots.txt` instead (retrieval/citation bots are allowed, training is disallowed). Use `noindex={true}` per page to block search indexing entirely.


## Schema.astro — JSON-LD Structured Data

**File**: `src/layouts/modules/Schema.astro`

Generates a `@graph` array of schema nodes, injected as `<script type="application/ld+json">` in `<head>`. Included by `BaseLayout` — affects every page.

| Prop | Type | Required | Purpose |
|------|------|----------|---------|
| `title` | `string` | Yes | Page title → `WebPage.name` |
| `description` | `string` | Yes | Page description |
| `url` | `string` | Yes | Canonical page URL |
| `item` | `Record<string, any>` | No | Main entity to inject (Product, CollectionPage, FAQ) |
| `additionalItems` | `Record<string, any>[]` | No | Extra standalone JSON-LD nodes (e.g. an author `ProfilePage`) |
| `breadcrumbs` | `{ name, url }[]` | No | Breadcrumb trail → `BreadcrumbList` |


**Always-generated nodes** (every page):

| Node | Source |
|------|--------|
| `Organization` (`LocalBusiness`) | `siteInfo`: businessName, legalName, slogan, foundingDate, email, `knowsAbout`, logo, phone, `contactPoint`, `currenciesAccepted`, address, `areaServed` (via `countryCodeMap`), `sameAs`, priceRange. Also emits `companyRegistration` (from `legalBusinessRegNo`) and a Wikidata `identifier` when configured. |
| `WebSite` | `siteInfo.name` + `SearchAction` URL template |
| `WebPage` | `title`, `description`, `url` props |


**Conditionally added**:
- `BreadcrumbList` — when `breadcrumbs` prop is passed (URLs resolved to absolute)
- `mainEntity` injection — when `item` prop is passed:
- Standalone `additionalItems` nodes — appended when the prop is passed (useful on blog posts where a page needs more than one schema node)


| If `item["@type"]` | Behavior |
|---|---|
| Ends with `"Page"` (e.g., `CollectionPage`) | Merges with `WebPage` node — one node covers both |
| Doesn't end with `"Page"` (e.g., `Product`, `FAQ`) | Creates separate entity node, `WebPage.mainEntity` references it via `@id` |


## Product, Collection & Blog schemas

Two feature-specific builders plug into `Schema.astro` via its `item` prop. They generate structured data unique to their page type.

- **Product schema** (`product-schema.ts`) — `Product` + `AggregateOffer`. Computes price range across all variant combinations, resolves availability from stock status, includes shipping destinations, and sets `brand` (per-product field, else the org `@id`) + `seller`. Used only by `/products/[slug].astro`. See [[Shop and Product UI#product-seo]].
- **Collection schema** (`collection-schema.ts`) — `CollectionPage` + `ItemList` via `buildProductCollectionSchema` / `buildBlogCollectionSchema`, mapping paginated items to `ListItem` nodes. Used by the `/shop/` and `/blog/` hubs. See [[Collections System#collection-seo]].
- **Blog schema** (`blog-schema.ts`) — `BlogPosting`, `FAQPage`, and `ProfilePage` nodes for blog posts and author pages. See [[Blog System]].


## Site SEO configuration

**File**: `src/features/shared/siteInfo.js`

Shared config file with core business and site details, imported by `Meta.astro`, `Schema.astro`, `product-schema.ts`, `collection-schema.ts`, and every page.

### siteInfo

Business and site metadata object:

| Field | Used by |
|-------|---------|
| `name`, `url`, `domain`, `description` | Page titles, meta descriptions, Schema `WebSite` |
| `businessName` | Schema `Organization` name |
| `companyProfiles` (linkedin, googleBusiness, wikidata) | Org `sameAs` + Wikidata `identifier` |
| `foundingDate`, `slogan`, `knowsAbout` | Schema `Organization` fields |
| `logo`, `socialShareImage` | Schema logo, OG/Twitter default image |
| `address`, `phone`, `email`, `whatsapp` | Schema `PostalAddress`, legal pages, contact links |
| `socials` (instagram, facebook, twitter, tiktok) | Schema `sameAs`, Header, Links page |
| `defaultCurrency` | Schema `AggregateOffer.priceCurrency`, `currenciesAccepted` |
| `shippingDestinations` | Schema `DefinedRegion` array |
| `keywords` | Not used by code (for reference) |
| `legalBusinessName`, `legalBusinessRegNo`, `legalBusinessAddress` | Schema `legalName` + company registration, privacy policy page |

`siteInfo.js` also exports `orgSameAs` — the deduped list of social + company-profile URLs used for the org `sameAs`.


### shopHubSEO & blogHubSEO

Per-hub SEO metadata, split out of `siteInfo.js` into `features/shop/shopHubSEO.js` and `features/blog/blogHubSEO.js`. Keys match the hub (`all`) plus each category/subcategory slug (`categorySchema` enum for shop, post frontmatter for blog).

Each entry has:

| Field | Where rendered |
|-------|---------------|
| `title` | `<title>` tag |
| `pageTitle` / `pageSubtitle` | Visible `<h1>` + subheading (`pageTitle` on blog; shop uses `pageSubtitle` only) |
| `description` | `<meta name="description">` |
| `moreInfo` | FAQ structured data on shop collection pages |


**countryCodeMap**: Maps country codes to full names for `Schema.astro`'s `areaServed`. (e.g., `US` → `"United States"`, `CA` → `"Canada"`, `MY` → `"Malaysia"`, `SG` → `"Singapore"`)

### public/meta-assets/

Static assets referenced by `Meta.astro` for favicons and OG images:

| File | Purpose |
|------|---------|
| `favicon-96x96.png` | Standard favicon |
| `favicon.svg` | Vector favicon |
| `favicon.ico` | Legacy favicon |
| `apple-touch-icon.png` (180×180) | iOS home screen icon |
| `site.webmanifest` | PWA manifest |
| `logo.png` | Schema.org `Organization.logo` |
| `social-share-image.webp` | Default OG/Twitter share image |

---

## Key files

| File | Purpose |
|------|---------|
| `layouts/modules/Schema.astro` | JSON-LD structured data generator |
| `layouts/modules/Meta.astro` | Head meta tags (OG, Twitter, favicons) |
| `features/shop/product-schema.ts` | Schema.org Product builder |
| `features/collections/collection-schema.ts` | Schema.org CollectionPage builder |
| `features/blog/blog-schema.ts` | Schema.org BlogPosting / FAQ / Profile builder |
| `features/shared/siteInfo.js` | Site metadata + `orgSameAs` |
| `features/shop/shopHubSEO.js` / `features/blog/blogHubSEO.js` | Hub + category SEO |


## Next: [[Styles and Theming]]
