
Astro offers a lot of ways to import and use assets *(`src/assets/`, `public/`, `<Image>`, import { Image } via "astro:assets", or the trusty `<img>`)*.

I've narrowed it down to 3 main paths for handling assets in this boilerplate. Good rule of thumb: **where the asset lives determines how you reference it.** 

## Three-tier strategy

| Tier | Location | Method | Optimization | Use case |
|------|----------|--------|-------------|----------|
| **Content assets** | R2 bucket | `getAssetUrl()` + `<Image inferSize>` | Build-time | Product photos, blog media, page banners |
| **System assets** | `public/` | `<img>` root-relative | None (pre-optimized) | Favicons, manifest, social share image |
| **UI graphics** | `src/assets/` | `import` + `<Image>` | Build-time | Logo, structural icons |


## Tier 1: R2 Content Assets

Product photos, blog images, page banners. Stored in Cloudflare R2, referenced through a single helper function.

### URL structure

```
https://assets.{domain}/{collection}/{slug}/{filename}
```

`{domain}` comes from `siteInfo.domain` in `siteInfo.js`. Example:

```
https://assets.yoursite.com/products/generic-physical/hero.webp
```

### getAssetUrl()

**File**: `src/features/shared/scripts/asset-handling/r2-linking.js`

```ts
function getAssetUrl(collection: string, slug: string, filename: string): string
```

Builds the R2 URL from `siteInfo.domain` + collection/slug/filename. Passes external URLs (`http://`, `https://`) through untouched — you can mix R2-hosted and CDN-hosted images in the same product.

> [!NOTE]
> You need to add the remote url to `astro.config.mjs`, or Astro won't allow the image to load, see [[Configuration#8-images-and-remote-patterns|remotePatterns config]]

### Images

Use Astro's `<Image>` with **`inferSize`**. Without it, Astro can't detect dimensions for remote URLs.

```astro
---
import { Image } from "astro:assets";
import { getAssetUrl } from "@scripts/asset-handling/r2-linking.js";
---

<Image
  src={getAssetUrl("products", product.id, product.data.images[0])}
  alt={product.data.name}
  inferSize
/>
```

The product's `images` field lives in the MDX frontmatter — see [[Product Catalog#field-reference]] for the schema. `ImageCarousel` and `ProductCarousel` ([[UI Components and Overlays#ImageCarousel-ProductCarousel]]) handle R2 resolution automatically.

### Videos

Standard `<video>` tag. `getAssetUrl()` resolves `.mp4` and `.webm` extensions.

```astro
<video
  src={getAssetUrl("products", product.id, "demo.mp4")}
  controls
  preload="metadata"
/>
```


## Tier 2: Public Directory Assets

Files in `public/` are served as-is — no build processing or optimization. Astro *(or speciically Vite)* copies them verbatim to the output.

### What goes here

| File | Path | Dimensions |
|------|------|------------|
| Favicon 96px PNG | `public/meta-assets/favicon-96x96.png` | 96×96 |
| Favicon SVG | `public/meta-assets/favicon.svg` | Vector |
| Favicon ICO | `public/meta-assets/favicon.ico` | 32×32 |
| Apple Touch Icon | `public/meta-assets/apple-touch-icon.png` | 180×180 |
| Web Manifest | `public/site.webmanifest` | — |
| Social Share | `public/meta-assets/social-share.webp` | 1200×630 |
| Logo (Schema.org) | `public/meta-assets/logo.png` | Reasonable size |
| Cover Image (siteInfo) | `public/meta-assets/cover-image.png` | Reasonable size |

These are referenced by `Meta.astro` for favicons and OG images — see [[SEO and Metadata#public-meta-assets]] for where they're consumed.

**How to use**: Trusty `<img>` tag with root-relative paths. 

```astro
<img src="/meta-assets/social-share.webp" alt="Share image" />
```


## Tier 3: Local UI Assets

Images in `src/assets/images/`, normally bundled with the application — logo, structural or UI icons, graphics that ship with the codebase.

```astro
---
import { Image } from "astro:assets";
import logo from "@assets/images/logo.png";
---

<Image src={logo} alt="Store Logo" />
```

Replace `logo.png` with your own — see [[Customization Checklist]] step 7.


## Key files

| File | Purpose |
|------|---------|
| `src/features/shared/scripts/asset-handling/r2-linking.js` | R2 URL builder — `getAssetUrl()` |
| `public/meta-assets/` | Favicons, manifest, social share, Schema.org logo |
| `src/assets/images/` | Local UI graphics (logo) |
| `astro.config.mjs` | `image.remotePatterns`, `assetsInlineLimit` |
| `wrangler.jsonc` | R2 bucket binding (`assets.binding`) |
| `.docs/standards/assets-handling-rules.md` | Agent-readable asset rules |


## Next: [[AI Agents]]
