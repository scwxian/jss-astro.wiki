
Blog is a first-class content collection — MDX posts with categories, authors, draft preview, and Schema.org enrichment. It rides on the same [[Collections System]] as the shop, so pagination, infinite scroll, and category nav come for free.

## Routing

| Route | File | Layout | Description |
|-------|------|--------|-------------|
| `/blog/` | `pages/blog/[...page].astro` | `BlogLayout` | Paginated hub with a hero post + grid |
| `/blog/category/{category}/` | `pages/blog/category/[category]/[...page].astro` | `BlogLayout` | Category-filtered, paginated |
| `/blog/author/{author}/` | `pages/blog/author/[author].astro` | `StandardLayout` | Author profile + their posts |
| `/blog/{slug}/` | `pages/blog/[slug].astro` | `StandardLayout` | Full post |

`BlogLayout` is a thin wrapper over `StandardLayout` (cart FAB in `auto` mode): it renders the category sidebar, an optional hero post, and a `CollectionHubWrapper` grid of `BlogCard`s.

## Content schema

**File**: `src/content.config.ts` (`blogPostSchema`)

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `title` | `string` | Yes | |
| `seo` | `{ title?, description? }` | Yes | Overrides Meta tags |
| `subtitle` | `string` | No | |
| `summary` | `string` (HTML) | No | Intro / card excerpt |
| `faq` | `{ summary, content }[]` | No | Rendered by the shared `Accordion` + `FAQPage` schema |
| `pubDate` | `date` | Yes | |
| `updatedAt` | `date` | No | → `dateModified` |
| `author` | `blogAuthorSchema` | Yes | Must be a key in `blogAuthors` |
| `heroImage` / `heroImageAlt` / `heroImageCaption` | `string` | No | |
| `category` | `string` | Yes | Drives `/blog/category/{category}/` |
| `keywords` | `string[]` | No | |
| `citations` | `string[]` | No | URLs → `BlogPosting.citation` |
| `draft` | `boolean` | No | Hidden in prod |
| `readTime` | `number` | No | Else computed from body |

### Authors

**File**: `src/features/shared/team.data.js`

A single registry feeds both the author schema and profile pages. `blogAuthors` (filtered by `isBlogAuthor`) drives `blogAuthorSchema = z.enum(keys(blogAuthors))`, so an author must exist here before a post can reference them. Posts reference authors by key.

## MDX auto-import

**File**: `astro.config.mjs`

The `/blog/` scope auto-imports three components into every post — never write `import` lines inside MDX:

```js
mdxAutoImport({
  scopes: [
    { match: "/blog/", imports: [
      "./src/features/blog/post-components/BlogpostImage.astro",
      "./src/features/blog/post-components/BlogpostVideo.astro",
      "./src/features/blog/post-components/BlogProductList.astro",
    ]},
    ...
  ],
})
```

`BlogProductList` pulls live products from a category/subcategory, so posts can embed a shop shelf. See `.docs/standards/mdx-content-rules.md`.

## Draft preview

`blogPublished` (`SHOW_DRAFTS || !draft`, where `SHOW_DRAFTS = import.meta.env.DEV`) hides drafts in production while showing them — with a `.badge.draft` — during `npm run dev`. Page size is `BLOG_PAGE_SIZE = 9`, and posts sort newest-first by `pubDate`.

## SEO

**File**: `src/features/blog/blog-schema.ts`

- `buildBlogPostSchema` → `BlogPosting` (author `Person`, `keywords`, `citation[]`, `dateModified`).
- `buildFaqSchema` → `FAQPage` when the post has `faq` entries.
- `buildProfilePageSchema` → `ProfilePage` for author pages.
- `getReadTime` uses `post.data.readTime ?? computeReadTime(body)`.

These pass to `Schema.astro` via `item` (post) and `additionalItems` (extra nodes). Hub meta comes from `blogHubSEO` (`all` + per-category keys).

## Components

| Component | Purpose |
|-----------|---------|
| `BlogCard` | Grid card (`hero` / `isBlogHub` variants, draft badge) |
| `BlogMetaLine` | Author avatar + date + category line |
| `BlogpostCoreUI` | Post body renderer |
| `BlogpostFooter` | End-of-post CTA |
| `RelatedPosts` | Similar / by-author / by-category carousel |
| `blogHeroPost` | `resolveHeroPost` for the hub hero |

## Key files

| File | Purpose |
|------|---------|
| `features/blog/blog-schema.ts` | BlogPosting / FAQ / Profile JSON-LD |
| `features/blog/blogHubSEO.js` | Hub + category meta |
| `content.config.ts` | `blogPostSchema` + author enum |
| `shared/team.data.js` | Author registry |
| `layouts/BlogLayout.astro` | Hub/category layout |
| `pages/blog/**` | Routes |
| `content/blog/*.mdx` | Posts |


## Next: [[Payment Gateways and Post-Purchase]]
