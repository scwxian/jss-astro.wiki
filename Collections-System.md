
The content-agnostic browsing layer for navigating any Astro content collection. Pagination, infinite scroll, category navigation, breadcrumbs. It's the shell — you can slot in product cards, blog post cards, or whatever item component makes sense for your collection.

> [!NOTE]
> This system doesn't know about products, variants, or pricing. It deals with arrays of items, URLs, and pagination state. Products and blog posts both ride on it — each passes its own content collection and sort/filter config into the same route helpers.

## Routing structure

Three levels of collection browsing, each with built-in pagination:

```
/shop/                                        → All items (paginated)
/shop/{category}/                             → Category-filtered (paginated)
/shop/{category}/{subcategory}/               → Subcategory-filtered (paginated)
```

**Files**:
- `src/pages/shop/[...page].astro` — all items
- `src/pages/shop/[category]/[...page].astro` — category pages
- `src/pages/shop/[category]/[subcategory]/[...page].astro` — subcategory pages

**Each uses rest parameters (`[...page]`)**:
- Page 1 omits the segment (`/shop/` not `/shop/1/`)
- Page 2+ appends it (`/shop/2/`)

This keeps URLs clean and works for Google's SEO/Web Crawler Bot.

## CollectionHubWrapper

**File**: `src/features/collections/CollectionHubWrapper.astro`

The grid wrapper that every collection page uses. It just renders a `<ul>` grid and a pagination `<nav>`:

```astro
<ul data-collection-grid class="grid-layout collection-grid">
  <slot />
</ul>
{page.url.next && (
  <nav class="pagination-nav">
    <a href={page.url.next} data-infinite-scroll-trigger class="button load-more-button">
      Load More
    </a>
  </nav>
)}
```

The `<slot />` is where item cards go. On product pages, that's `<ProductCard>` components. On blog pages it'd be blog post cards. The wrapper doesn't care what it renders — it just provides the grid container and pagination trigger.

The `data-infinite-scroll-trigger` attribute is the sentinel element that infinite scroll watches. Without JS, it's a standard pagination link.

Grid uses CSS variables for column count: `--mobile-cols` (default 2) and `--desktop-cols` (default 4).

## Pagination

**File**: `src/features/collections/collection-route-helpers.js`

A generic core plus two configs (products, blog). The core takes `{ pageSize, published, sort }` options:

```js
// Generic core — collection-agnostic
export async function getPaginatedPaths(collectionName, paginate, { pageSize, published, sort }) { ... }
export async function getPaginatedCategoryPaths(collectionName, paginate, { pageSize, published, sort }) { ... }
```

Product config wraps the core with `productPublished`, `sortProductsByPriority`, and `SHOP_PAGE_SIZE = 12`:

```js
export function getPaginatedProductPaths(paginate, pageSize = SHOP_PAGE_SIZE)
export function getPaginatedProductCategoryPaths(paginate, pageSize = SHOP_PAGE_SIZE)
export async function getPaginatedSubCategoryPaths(paginate, pageSize = SHOP_PAGE_SIZE)
```

Blog config wraps it with `blogPublished` (`SHOW_DRAFTS || !draft`, where `SHOW_DRAFTS = import.meta.env.DEV`), a newest-first sort, and `BLOG_PAGE_SIZE = 9`:

```js
export function getPaginatedBlogPaths(paginate, pageSize = BLOG_PAGE_SIZE)
export function getPaginatedBlogCategoryPaths(paginate, pageSize = BLOG_PAGE_SIZE)
```

Category routes group items by `item.data.category`; subcategory routes group by `category + subCategory` pairs.

**Sorting**: `sortProductsByPriority` ranks products `Featured` → `New` → `Active` → `Pre-Order` → `Out of Stock`, ties broken by ascending `basePrice`. Blog posts sort newest-first by `pubDate`.


## Infinite scroll

**File**: `src/features/collections/infinite-scroller.js`

Intersection Observer that watches the "Load More" button. When it scrolls into view, fetches the next page and appends items to the grid:

```js
observer = new IntersectionObserver(
  (entries) => {
    if (entries[0].isIntersecting) loadNextPage();
  },
  { root: null, rootMargin: "400px", threshold: 0 }
);
```

**How it works**:
1. Fetches the next page URL from the trigger's `href`
2. Parses the response HTML with `DOMParser`
3. Extracts `[data-collection-grid]` children and appends them to the current grid
4. Extracts the next `[data-infinite-scroll-trigger]` and updates the current trigger's `href`
5. Updates the URL via History API (`replaceState`)

* **Fallback**: If JS is disabled, the "Load More" link is a plain `<a>` pointing to the next page. Standard pagination, no breakage.
* **Error handling**: If a fetch fails, the button text changes to "Load More (Retry)" and re-enables. No items lost — the user can retry.

## Category navigation

Three navigation components for browsing collection categories:

| Component | File | Purpose |
|-----------|------|---------|
| `CollectionCategoryNav` | `CollectionCategoryNav.astro` | Sidebar with category links |
| `CollectionSubCategoryNav` | `CollectionSubCategoryNav.astro` | Subcategory links within a category |
| `Breadcrumb` | `Breadcrumb.astro` | Breadcrumb trail (`Home > Shop > Category > Subcategory`) |

Categories are derived from the `categorySchema` enum in `content.config.ts` (products) or dynamically from post frontmatter (blog); subcategories are derived from the product `.mdx` files. `CollectionCategoryNav` takes optional `categoryPath` / `published` props so the same component serves both hubs. The breadcrumb component is also used on product detail pages to show the category hierarchy.

See [[Configuration]] §4 for setting up categories, and [[Shop and Product UI]] for how Breadcrumb is used on product pages.

## Collection SEO

**File**: `src/features/collections/collection-schema.ts`

Generates Schema.org `CollectionPage` + `ItemList` structured data for each collection hub. A private `buildCollectionSchema(page, buildListItem)` core is wrapped by two exported builders, each supplying its own item mapper:

```ts
export function buildProductCollectionSchema(page)  // url /products/{id}/, first image
export function buildBlogCollectionSchema(page)     // url /blog/{id}/, datePublished
```

Collection pages also get:
- Custom `<title>` and `<meta name="description">` from `shopHubSEO` / `blogHubSEO`
- A visible `<h1>` from `pageTitle` (or a promoted section title) — there is no hidden `<h1>`
- FAQ structured data from the shop entry's `moreInfo`

See [[SEO and Metadata]] for full structured data documentation.


## Key files

| File | Purpose |
|------|---------|
| `src/features/collections/CollectionHubWrapper.astro` | Grid wrapper + pagination trigger |
| `src/features/collections/collection-route-helpers.js` | Paginated path generation (3 levels) |
| `src/features/collections/infinite-scroller.js` | Intersection Observer infinite scroll |
| `src/features/collections/CollectionCategoryNav.astro` | Category sidebar navigation |
| `src/features/collections/CollectionSubCategoryNav.astro` | Subcategory sidebar navigation |
| `src/features/collections/Breadcrumb.astro` | Breadcrumb trail component |
| `src/features/collections/collection-schema.ts` | Schema.org CollectionPage + ItemList |

### Pages using this system

| File | Route pattern |
|------|--------------|
| `src/pages/shop/[...page].astro` | `/shop/`, `/shop/2/`, `/shop/3/`... |
| `src/pages/shop/[category]/[...page].astro` | `/shop/{category}/`, `/shop/{category}/2/`... |
| `src/pages/shop/[category]/[subcategory]/[...page].astro` | `/shop/{category}/{subcategory}/`, `/shop/{category}/{subcategory}/2/`... |
| `src/pages/products/[slug].astro` | `/products/{slug}/` (uses Breadcrumb only) |


## Next: [[Shop and Product UI]]
