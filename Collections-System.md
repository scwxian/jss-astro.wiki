
The content-agnostic browsing layer for navigating any Astro content collection. Pagination, infinite scroll, category navigation, breadcrumbs. It's the shell — you can slot in product cards, blog post cards, or whatever item component makes sense for your collection.

> [!NOTE]
> This system doesn't know about products, variants, or pricing. It deals with arrays of items, URLs, and pagination state. The same code could paginate `/blog/` posts by swapping `"products"` to `"blog"` in the route helpers — just pass in a different content collection.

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

Three pagination functions, all sharing the same pattern:

```js
export async function getPaginatedCollectionPaths(collectionName, paginate, pageSize = 12) {
  const allItems = await getCollection(collectionName);
  const publishedItems = allItems.filter((item) => item.data.status !== "draft");
  const sortedItems = sortProductsByPriority(publishedItems);
  return paginate(sortedItems, { pageSize });
}

export async function getPaginatedCategoryPaths(collectionName, paginate, pageSize = 12) { ... }

export async function getPaginatedSubCategoryPaths(collectionName, paginate, pageSize = 12) { ... }
```

Each takes a `collectionName` — making it content-agnostic by design. `getPaginatedCategoryPaths` groups items by `item.data.category`, `getPaginatedSubCategoryPaths` groups by `category + subCategory` pairs. Both filter `draft` items out.

**Products per page**: Defaults to 12 (passed as the third argument, configurable per route).

**Sorting**: `sortProductsByPriority` sorts items by status: `Best Seller` → `Active` → `Pre-Order` → `Out of Stock`. If you're using this for blog posts, you'd swap this out for date-based sorting or something else.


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

Categories are derived from the `categorySchema` enum in `content.config.ts`, while Subcategories are derived dynamically from the subcategories in the Product `.mdx` files. The breadcrumb component is also used on product detail pages to show the category hierarchy.

See [[Configuration]] §4 for setting up categories, and [[Shop and Product UI]] for how Breadcrumb is used on product pages.

## Collection SEO

**File**: `src/features/collections/collection-schema.ts`

Generates Schema.org `CollectionPage` + `ItemList` structured data for each collection hub. Takes the `page.data` array (whatever content items you've paginated) and wraps them:

```ts
export function buildCollectionSchema(page) {
  return {
    "@type": "CollectionPage",
    mainEntity: {
      "@type": "ItemList",
      itemListElement: page.data.map((item, index) => ({
        "@type": "ListItem",
        position: index + 1,
        name: item.data.name,
        url: new URL(`/products/${item.id}/`, siteInfo.url).href,
      })),
      numberOfItems: page.data.length,
    },
  };
}
```

> [!NOTE]
> Currently this function assumes item URLs use `/products/{id}/` and items have `data.name` + `data.images`. If you're using this for blog posts, you'd need to update this func to be more agnostic, either a URL resolver or plain simple field mapping/arg. The `CollectionPage`/`ItemList` wrapper itself is generic — only the item mapping is product-specific.

Collection pages also get:
- Custom `<title>` from `shopHubSEO[slug].title`
- `<meta name="description">` from `shopHubSEO[slug].description`
- Hidden `<h1>` from `shopHubSEO[slug].hiddenH1` (visible to search engines, visually hidden)
- FAQ structured data from `shopHubSEO[slug].moreInfo`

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
