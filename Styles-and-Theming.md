
Vanilla CSS written in PostCSS style. You've got two paths: customize the existing system, or delete `styles/` entirely and bring your own system.

**Philosophy**:
- **Vanilla CSS** — no Sass, no Tailwind. PostCSS-style `@media` nested inside classes (Astro processes it natively).
- **Design tokens** — CSS custom properties in `theme.css` for colors, spacing, fonts, shadows. Light + dark theme.
- **Import chain** — `global.css` as single entry point. Foundation files load globally. Section layouts load per-page.
- **Replaceable** — delete the `styles/` directory and swap in Tailwind, Panda CSS, or your own vanilla system.

---

## CSS import chain

`global.css` imports these at build time — every page gets them:

```
global.css
│
├── custom/theme.css              # Design tokens (loads first — sets variables)
│
├── foundation/
│   ├── base.css                  # CSS reset + page structure + z-index scale
│   ├── header-footer.css         # Header and footer styles
│   ├── sections.css              # Section padding, layout classes, break sections
│   ├── ui-elements.css           # Buttons, typography, forms, images, tables
│   ├── animations.css            # Scroll animations, shimmer skeletons, marquee, spinners
│   └── utility.css               # Margin/padding-zero overrides + text alignment
│
└── custom/custom-styles.css      # Page-specific overrides (loads LAST)
```

**Load order**: theme → foundation → custom. `custom-styles.css` loads last and can override anything.

> [!NOTE]
> `section-layouts/` (card, grid, overlap, tab) and `others/` (legal-pages, decorative-floats) are **NOT in global.css**. They're imported per-page as-needed via Astro component frontmatter — this helps keep the pages lean. 

---

## Theme

**File**: `src/features/shared/styles/custom/theme.css`

All visual design lives in CSS custom properties. Light theme by default, dark theme via `@media (prefers-color-scheme: dark)`. To customize, just edit these values. Every component references these variables.

```css
:root {
  /* Sizing */
  --standard-border-radius: 10px;
  --border-width: 1px;

  /* Heading scale (mobile overrides via media query in file) */
  --h1-fs: 3.5rem;
  --h2-fs: 2.5rem;
  --h3-fs: 2rem;
  --h4-fs: 1.5rem;
  --h5-fs: 1.25rem;
  --h6-fs: 1.1rem;

  /* Font weights */
  --body-font-weight: 400;
  --bold-font-weight: 650;
  --accordion-font-weight: 500;    /* 400 in dark mode */

  /* Image overlay masks (generic opacity levels) */
  --image-overlay-color-less: rgba(255, 255, 255, 0.1);
  --image-overlay-color: rgba(255, 255, 255, 0.3);
  --image-overlay-color-more: rgba(255, 255, 255, 0.7);

  /* Shadows */
  --header-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);

  /* Light theme (default) — all colors are oklch() */
  --bg: oklch(1 0 0);
  --accent-bg: oklch(0.97 0.01 260);
  --text: oklch(0.22 0.02 260);
  --text-light: oklch(0.55 0.02 260);
  --border: oklch(0.92 0.01 260);
  --accent: oklch(0.52 0.20 260);
  --accent-hover: oklch(0.46 0.20 260);

  /* Semantic colors (oklch, own hues) */
  --code: oklch(0.55 0.20 20);     /* hue 350 in dark */
  --marked: oklch(0.97 0.08 100);
  --disabled: oklch(0.87 0.01 260);
  --error: oklch(0.55 0.20 25);
  --success: oklch(0.60 0.15 150);
  --warning: oklch(0.65 0.15 70);
}
```

Neutrals and accent share hue **260** for a cohesive palette; semantic colors use their own hues. Change the base hue to shift the whole theme, then adjust the dark-mode overrides (same file, `@media (prefers-color-scheme: dark)`) to keep AA contrast.

---

## Two customization paths

### Option A: Keep the system
*Recommended if you don't want to restyle the whole site.*

1. **Edit `theme.css`** — colors, fonts, spacing and more to make it your own
2. **Edit `custom-styles.css`** — Loads last so it can override almost anything *(except some edge cases on CSS specificity when dealing with with Astro Components)*. Use this file for shared classes that don't live in a single component, or dynamically generated elements.
3. **Edit foundation files as needed** — `ui-elements.css` for button styles, `sections.css` for layout spacing.

> [!TIP]
> For most cases, you can just put styles directly in the component's `.astro` file. So far, I found that the only time you need to create separate `.css` file is if it's an Astro component that is imported in the products `.mdx` Content body.

### Option B: Replace entirely

1. **Delete** `src/features/shared/styles/`
2. **Add your own** — Tailwind, Panda CSS, custom vanilla system
3. **Update `global.css`** — remove old imports, add your entry point
4. **Restyle components** — replace existing class references with your own

```bash
rm -rf src/features/shared/styles/
npm install -D tailwindcss @tailwindcss/vite
```

## Fonts

**File**: `astro.config.mjs`

Loaded via Astro's font providers — inlined at build time, no runtime CDN requests:

```js
fonts: [
  {
    provider: fontProviders.fontsource(),
    name: "Playfair Display",
    cssVariable: "--serif-font",
    weights: [400, 700],
    styles: ["normal"],
    fallbacks: ["Avenir Next", "Avenir", "Nimbus Sans L", "Roboto",
               "Noto Sans", "Segoe UI", "Arial", "Helvetica", "sans-serif"],
  },
  {
    provider: fontProviders.fontsource(),
    name: "Source Sans 3",
    cssVariable: "--sans-font",
    weights: [400, 700],
    // ... same pattern
  },
],
```

To change fonts: update `name` to your Fontsource font, adjust `cssVariable` (or keep `--serif-font`/`--sans-font`), update weights and fallbacks. See [[Configuration]] §Fonts for the full config.

## Current CSS System
### Foundation layer

All 6 files imported globally via `global.css`. Every page gets these.

| File | What it covers |
|------|---------------|
| `base.css` | CSS reset (`*::before/after` box-sizing), z-index scale, body grid (`1fr min(55rem, 90%) 1fr`), `hidden-visually` utility |
| `header-footer.css` | Sticky header, responsive nav, mobile menu, footer columns, subgrid alignment |
| `sections.css` | Section padding (`3.5rem`), `.section-title`/`.section-subtitle`/`.section-body`/`.section-cta`, `.center-layout`, `.break-section` with image backgrounds |
| `ui-elements.css` | Unified `.button` style (+ `.button.right` variant), headings, links, form inputs, images/video (`max-width: 100%`), dark-aware zebra-striped tables, `<details>` accordion, `.notice`, `.tooltip`, cart item styles |
| `animations.css` | Scroll-triggered `.animate-element` + `.is-visible` (fade, slide), `.shimmer` skeleton loaders, `.seamless-marquee` banner, `.spin` spinner, `.loading-dots` |
| `utility.css` | Zero overrides: `m-b-0`, `m-t-0`, `m-l-0`, `m-r-0`, `m-0`, `p-b-0`, `p-t-0`, `p-l-0`, `p-r-0`, `p-0` + `.text-left`/`.text-center`/`.text-right` |


### Section layouts & page-specific CSS

```astro
---
import "@styles/section-layouts/grid.css";
import "@styles/section-layouts/overlap.css";
---
```

| File                           | Purpose                                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `section-layouts/grid.css`     | CSS Grid system: `.grid-layout`, `.grid-2/3/4/5`, `.grid-auto` (fluid), `.shrink-left/right/center/sides`, `.align-end/center/start` |
| `section-layouts/overlap.css`  | Overlapping image + text layout: `.overlap-layout`, 12-column grid, `.reverse` variant                                               |
| `section-layouts/card.css`     | Card layout: `.card-layout` (12-col grid wrappers), `.card-layout-wrapper.left/right` with shadow accents                            |
| `section-layouts/tab.css`      | Tab component: `.tab-layout`, `.tab-nav`, `.tab-button`, `.tab-pane` with active state + fade animation                              |
| `others/legal-pages.css`       | Legal page typography styling                                                                                                        |
| `others/decorative-floats.css` | Floating decorative background elements                                                                                              |


---

## Key files

| File | Purpose |
|------|---------|
| `styles/global.css` | CSS entry point — imports foundation + custom layers |
| `styles/custom/theme.css` | Design tokens (colors, spacing, fonts, shadows, light + dark) |
| `styles/custom/custom-styles.css` | Page-specific overrides (loads last) |
| `styles/foundation/base.css` | CSS reset + z-index scale + body grid |
| `styles/foundation/ui-elements.css` | Buttons, typography, forms, images, tables |
| `styles/foundation/sections.css` | Section spacing + layout classes |
| `styles/foundation/animations.css` | Scroll animations, shimmer, marquee, spinners |
| `styles/foundation/utility.css` | Zero overrides + text alignment |
| `styles/foundation/header-footer.css` | Header + footer |
| `styles/section-layouts/` | Grid, overlap, card, tab — imported per-page |
| `styles/others/` | Legal pages, decorative floats — imported per-page |


## Next: [[Assets and Images]]
