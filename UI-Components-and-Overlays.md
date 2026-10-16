
A reference of all pre-built UI components and the Overlays management system. You can view what's available to decide if you'd like to re-use instead of building new components.

All interactive components are vanilla Web Components — registered once with the guard pattern to prevent double registration. See [[Architecture]] §5 for the full Web Components design rules.

## Carousels

Three components share one `BaseCarousel` Web Component — a scroll-snap track with prev/next arrows, dot indicators, and optional auto-cycle. `ImageCarousel` and `ProductCarousel` build on top of it, each adding their own slide rendering.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `BaseCarousel` + `base-carousel.js` | `Carousel/` | Web Component (`<base-carousel>`) | Scroll-snap carousel shell. Arrows, dot nav, IntersectionObserver active-slide tracking, auto-cycle with mouse/touch pause. |
| `ImageCarousel` | `Carousel/` | Astro component | Generic image carousel. Three source strategies (public assets → `<img>`, R2/remote → Astro `Image` with `inferSize`, imported metadata → `Image`). Optional per-slide `<a>` link. |
| `ProductCarousel` | `Carousel/` | Astro component | Product gallery for detail pages. Image slides via R2/URL resolution (`getAssetUrl`), plus YouTube iframe and self-hosted `<video>` support. Clicking an image opens a full-screen lightbox. |
| `FeaturedProductCarousel` | `Carousel/` | Astro component | Showcase of products where `isNew` or `isFeatured` (excluding draft/out-of-stock/pre-order), featured-first then cheapest. Renders nothing when empty. |


## Bento Carousel

A completely separate carousel system — tab-based navigation for marketing showcases. Not built on `BaseCarousel`. Uses its own IntersectionObserver to sync active tab with visible card, plus a scroll-driven progress bar.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `BentoCarousel` + `bento-carousel.js` | `BentoCarousel/` | Web Component (`<bento-carousel>`) | Tab bar + scrollable card slot. IntersectionObserver activates tab when card enters view. Click-to-scroll with smooth center alignment. Progress bar fill tracks scroll position. |
| `BentoFeatures` | `BentoCarousel/BentoFeatures/` | Astro component | Assembles `FeatureCard` (label/value table), `StatsCard` (stat grid), and `MediaCard` (single image) into an adaptive CSS grid layout. Supports 1, 2, or 3 card presets. Wraps inside `BentoCarousel`. |
| `BentoShowcase` | `BentoCarousel/BentoShowcase/` | Astro component | Hardcoded demo with sample data. All 3 cards in a fixed 3-column grid layout. Ready to drop into any page as a starting point. |


## Overlays

A self-contained overlay management system — not just UI components, but a full manager with queue logic, trigger modes, and persistent dismissal. Controls which overlay shows when and ensures only one is visible at a time.

**Manager** (`overlay.ts`):
- **Exclusive display** — at most one overlay visible. Others queue up with a 2s stagger between them.
- **Three trigger modes** — `immediate` (show on load), `delay` (show after N ms), `scroll` (show when user scrolls past threshold, uses AbortController for cleanup).
- **Campaign dismissal** — each overlay has a `campaignId`. Once dismissed, it stays gone (`overlay.store.ts` uses nanostores `persistentMap` keyed by `overlayId → campaignId`).
- **Toast bypass** — `showToast()` creates ephemeral notifications that skip the queue entirely. Auto-dismiss after configurable duration.
- **Auto-reset** — all overlays hide and queue clears on `astro:before-swap` (Astro view transitions).

| Overlay | Type | Trigger | Purpose |
|---------|------|---------|---------|
| `AnnouncementBanner` | Full-width banner | `immediate` | Top-of-page marquee banner. Self-dismisses via `dismissOverlay()` — uses localStorage checks to hide on subsequent loads. |
| `PromoModal` | Center modal | `scroll` (1000px) | Timed promo popup. Thin wrapper around `CenterModal` with hardcoded promo content. Config-driven via `overlayConfig`. |
| `CookieToast` | Bottom toast | `delay` (2s) | GDPR cookie consent with "Accept All" / "Essential Only" buttons. Sets `cookie-consent` in localStorage. |
| `CenterModal` | Center modal | Config-driven | Generic centered modal with backdrop blur, close button, backdrop-click-to-dismiss. Scale+fade animation. Slots any content. |
| `Toast` | Bottom toast | Config-driven | Ephemeral bottom toast (left or right). Supports error styling (`isError` prop), icon, title, close button. Auto-animates in/out. |

| Support file | Purpose |
|-------------|---------|
| `overlay.store.ts` | Persistent dismissal map, overlay config (`overlayConfig`), cookie consent utilities |
| `overlay.ts` | Queue manager, trigger attachment, `showToast()` utility, reset on navigation |


## DatePicker

Flatpickr wrapped as a Web Component. The only third-party JS dependency in the template beyond Astro and nanostores, because I'd rather be damned than to implement a date picker from scratch.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `DatePicker` + `date-picker.js` | `DatePicker/` | Web Component (`<date-picker>`) | Single date picker. Used in subscription delivery scheduling (first delivery date). |


## Forms

Reusable form field components built on a shared `InputWrapper` — floating label + error message container with column layout control.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `InputWrapper` | `Forms/` | Astro component | Floating label wrapper. Error `<p>` element. `cols` prop: `1` (full width), `2` (50%), `3` (33%). Responsive breakpoints. |
| `InputTextField` | `Forms/` | Astro component | Text/email/tel/number/password input. Floating label, `+` prefix for tel type, integrated `Tooltip`. Uses `InputWrapper`. |
| `InputSelectField` | `Forms/` | Astro component | Select dropdown with floating label + custom SVG arrow. Accepts string array or `{value, label}` options. Uses `InputWrapper`. |
| `InputCheckboxField` | `Forms/` | Astro component | Styled checkbox. Hidden native input, CSS pseudo-element checkmark (`✓`), focus ring. |
| `AddressForm` | `Forms/` | Astro component | Full address fields: street, city, state, postal code, country dropdown (from `shippingDestinations`). `prefix` prop distinguishes shipping vs billing. |
| `ProductFormWrapper` | `Forms/` | Astro component | Purchase form shell. Renders `VariantSelector`, dynamic price display (`[data-dynamic-price]`), quantity slot, submit button (disabled when out of stock), payment icons slot. |


## Embeds

Third-party content embeds with privacy and performance in mind.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `InstagramFeed` | `components/` | Astro component | Embedded Instagram grid fetched from behold.so API. |
| `YoutubeEmbed` | `components/` | Astro component | Lazy-loaded YouTube iframe with `youtube-nocookie.com` (privacy-enhanced). Loads iframe only on user click or scroll proximity. |
| `YouTubeModal` + `youtube-modal.js` | `YouTubeModal/` | Web Component | Opens a YouTube video or playlist in a global popover modal. Used from product MDX bodies. |


## FAQ

JSON-driven FAQ display with category tabs and auto-generated Schema.org `FAQPage` structured data.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `FaqTab` | `features/faq/` | Astro component | Clickable tab per FAQ category. |
| `FaqCategory` | `features/faq/` | Astro component | Question/answer list for one category. |
| `faq.json` | `features/faq/` | JSON data | FAQ content: array of `{ category, questions: [{ q, a }] }`. |


## Accordion

Shared expandable list used by product details and blog FAQs — see [[Shop and Product UI#accordion]].

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `Accordion` + `accordion.js` | `Accordion/` | Web Component (`<accordion-list>`) | Renders `{ summary, content }[]` as animated `<details>` sections. |


## Tooltips

Hover/click tooltips built on the native **Popover API** — one global `.tooltip` element rendered in the top layer, so it never fights component stacking contexts.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `Tooltip` | `Tooltips/` | Astro component | Trigger element — renders an info icon (`<svg>`) or slots custom content. Binds `data-tooltip-content`. |
| `tooltips.js` | `Tooltips/` | Vanilla JS | Global tooltip (`popover="manual"`). Positions via `getBoundingClientRect` with overflow-edge detection, fades in, closes on hover-out, and locks open on click. |


## Misc

Standalone utility components.

| Component | Location | Type | Purpose |
|-----------|----------|------|---------|
| `StepProgressBar` | `components/` | Astro component | Multi-step progress indicator used in checkout flow. |
| `AlsoAvailableIcons` | `components/` | Astro component | External platform links (Amazon, eBay, etc.) from product `externalLinks`. |


---

## Key files

| File | Purpose |
|------|---------|
| `components/Carousel/BaseCarousel.astro` | Carousel Web Component wrapper (arrows, dots, slot) |
| `components/Carousel/base-carousel.js` | Carousel logic (active slide, auto-cycle) |
| `components/Carousel/ImageCarousel.astro` | Generic image carousel |
| `components/Carousel/ProductCarousel.astro` | Product gallery with video + lightbox |
| `components/Carousel/FeaturedProductCarousel.astro` | New/featured product showcase |
| `components/BentoCarousel/BentoCarousel.astro` | Tab-based marketing carousel |
| `components/BentoCarousel/bento-carousel.js` | Tab sync + scroll navigation |
| `components/BentoCarousel/BentoFeatures/BentoFeatures.astro` | Feature/stat/media card grid |
| `components/BentoCarousel/BentoShowcase/BentoShowcase.astro` | Hardcoded demo showcase |
| `components/Overlays/overlay.ts` | Overlay queue manager + triggers |
| `components/Overlays/overlay.store.ts` | Dismissal persistence + cookie consent |
| `components/Overlays/AnnouncementBanner.astro` | Top banner overlay |
| `components/Overlays/PromoModal.astro` | Promo modal overlay |
| `components/Overlays/CookieToast.astro` | Cookie consent toast |
| `components/Overlays/CenterModal.astro` | Generic center modal |
| `components/Overlays/Toast.astro` | Ephemeral bottom toast |
| `components/DatePicker/DatePicker.astro` | Flatpickr date picker |
| `components/Forms/InputWrapper.astro` | Floating label form field wrapper |
| `components/Forms/InputTextField.astro` | Text/email/tel input |
| `components/Forms/InputSelectField.astro` | Select dropdown |
| `components/Forms/InputCheckboxField.astro` | Styled checkbox |
| `components/Forms/AddressForm.astro` | Full address form |
| `components/Forms/ProductFormWrapper.astro` | Product purchase form shell |
| `components/InstagramFeed.astro` | Instagram embed |
| `components/YoutubeEmbed.astro` | Lazy YouTube embed |
| `components/StepProgressBar.astro` | Checkout progress bar |
| `components/Accordion/Accordion.astro` | Shared accordion list |
| `components/YouTubeModal/YouTubeModal.astro` | YouTube popover modal trigger |
| `components/Tooltips/Tooltip.astro` | Tooltip trigger |
| `components/Tooltips/tooltips.js` | Global tooltip (Popover API) |
| `components/AlsoAvailableIcons.astro` | External platform links |
| `features/faq/FaqTab.astro` | FAQ category tab |
| `features/faq/FaqCategory.astro` | FAQ question/answer list |
| `features/faq/faq.json` | FAQ content data |


## Next: [[Pages and Routing]]
