# Project checklist template

At the start of a new project (or when inventoring), create/update a **project-local** checklist. Example:

```
Header (header.php):
- [ ] Mobile / desktop header synced to static
- [ ] Features absent from static removed
- [ ] `mobile-menu-accordion` added to `$bodyClasses` if present on static `<body>`

Footer (footer.php):
- [ ] Footer synced to static
- [ ] Footer disclaimer (if present in static) added to PS General Options as `footer_disclaimer`
- [ ] Footer logo lazy-loaded (`lazy-img` + `data-img-src`)
- [ ] Gravity Forms label icons injected via JS when present in static
- [ ] Footer copyright firm name linked to `home_url()` (even if static is plain text)

Assets:
- [ ] `static/images/` copied over project `images/` (overwrite placeholders)
- [ ] Raster images in `images/` converted to WebP at 90%; references updated; originals removed
- [ ] `images/logo.svg` rasterized to `images/base/logo.png` (SVG kept; PNG not converted to WebP)
- [ ] `static/fonts/` copied over project `fonts/` (overwrite placeholders)
- [ ] `static/styles/` copied over matching theme CSS (full overwrite; root `style.css` image paths corrected)
- [ ] `static/scripts/` copied over matching theme JS (full overwrite; WP-only extras appended after)

Static templates:
- [ ] {each static/*.html} → {php target}
- [ ] Homepage `<main id="main">` (even if static omits the id)
- [ ] Attorney banner Print PDF left disabled (`if (false)`) unless hosting includes it
- [ ] Attorney photo fallbacks use `images/_attorney.webp` (never `_attorney.png`)
- [ ] Default page sidebar TOC and posts slider removed (do not ask)
- [ ] Shared contact form wrapper and heading from static applied to every contact form, unless a static page shows different formatting for that form

CSS / JS:
- [ ] Theme CSS fully overwritten from `static/styles/`; image paths corrected; `all.min.css` `@font-face` uses `font-display: swap`
- [ ] Theme JS fully overwritten from `static/scripts/`; WP-only extras appended after
- [ ] Stylesheet order matches the slice: Swiper, then `critical.css`, then homepage or subpage CSS, then `style.css`
- [ ] `critical.css` slider rules (bullets, buttons) apply over Swiper; Swiper stays delayed and is not printed after critical
- [ ] Homepage and subpage slider rules (pagination, arrows) beat Swiper defaults, including `.swiper-horizontal > .swiper-pagination-bullets`
- [ ] Autoplay sliders get pause/play toggles (`addPauseButtons`; opt out with `no-pause`); toggle is appended to pagination when present

Polish:
- [ ] Convert `images/` rasters to WebP at 90%; update CSS/PHP/JS refs; delete originals
- [ ] Rasterize `images/logo.svg` to `images/base/logo.png` and leave that PNG in place
- [ ] Lazy-load every below-fold `<img>` (including icons/SVGs); grep leftover `src=`
- [ ] Resolve render-blocking resources: delay non-critical CSS (with noscript), defer JS, drop unused vendors
- [ ] Keep only `critical.css` (and attorney critical) render-blocking
- [ ] `css/vendor/all.min.css` font-display is `swap` (not `block`) on every `@font-face`
- [ ] Vendor JS order matches static (anime before homepage.js); unused vendors not enqueued
- [ ] Delete `static/` once integration is complete and no longer required
```

Replace `{each static/*.html}` with the actual files in the project. Do not carry completed checkmarks from a previous client into a new build.
