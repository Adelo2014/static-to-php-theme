# Polish

## Convert images to WebP

Required polish step — after `static/images/` is copied into the project `images/` folder (and before lazy-loading markup, so paths are already `.webp`). Convert **every raster image** under `images/` (including subfolders) to **WebP at 90% quality**. Do not skip this because files are already “small” or because static used JPG/PNG.

**Convert:** `.jpg`, `.jpeg`, `.png`, `.gif`, `.tif`, `.tiff`, `.bmp`  
**Skip:** `.svg`, `.webp` (already WebP), video (`.mp4`, `.webm`), `.ico`, `.pdf`, `images/base/logo.png`, and anything that is not a raster image.

**How:**

1. Detect a converter: ImageMagick (`magick`), `cwebp`, or Python Pillow. If none are available, stop and report that — do not skip the step silently.
2. For each raster file, write a sibling `.webp` with the same basename at quality **90** (`magick input -quality 90 output.webp` or `cwebp -q 90`). Preserve alpha on PNGs.
3. Update every reference to the old filename in integrated PHP, CSS, JS, and ACF JSON (`url()`, `src`, `data-img-src`, `get_template_directory_uri()`, hardcoded paths). Change the extension to `.webp`.
4. After a successful convert **and** reference update, delete the original raster. Do not leave duplicate `.jpg`/`.png` next to the `.webp`.
5. Do **not** convert images outside `images/` (plugin assets, uploads, `static/` leftovers). Do **not** re-encode files that are already `.webp`.
6. Default attorney placeholder remains `images/_attorney.webp`. If the copy step left `_attorney.png`, convert it and update fallbacks.

**Lazy-loading / CSS:** After conversion, background examples like `consult-bg.jpg` become `consult-bg.webp`. Apply lazy-load rules to the `.webp` paths.

## Logo PNG for `images/base/`

After `images/logo.svg` is in the theme (from the static image copy), rasterize it to PNG and save that file as `images/base/logo.png`. Create `images/base/` if it does not exist.

1. Source is `images/logo.svg`. Keep that SVG. Header and other on-page logos still use it.
2. Render at the SVG’s own `width` and `height` (or the `viewBox` size if those attributes are missing). Preserve transparency.
3. Write `images/base/logo.png`. Use ImageMagick when available: `magick -background none images/logo.svg images/base/logo.png`. If ImageMagick is missing, use another local SVG rasterizer. Do not skip the step silently.
4. Do **not** convert `images/base/logo.png` to WebP, and do **not** delete it in the WebP polish step.

## Lazy loading (when the theme uses lozad)

Required polish step — do not treat this as optional or “large photos only.” After markup is synced **and images are converted to WebP**, **grep every integrated PHP file** (`template-*.php`, `single-*.php`, `header.php`, `footer.php`, used `includes/`, listing helpers) for `<img`. Convert every below-fold image, including icons, SVGs, decorative arrows, repeater/fallback markup, and footer assets.

Rules:

- Below-fold `<img>`: `class="lazy-img"` + `data-img-src` and **no** eager `src`
- This includes small assets (`.svg` icons, arrows, social images) — they still count
- Footer logo: always lazy-load, even if static uses `src`
- Listing photos (attorney boxes, blog cards): lazy-load
- Slider slides after the first: lazy-load when they are plain `<img>`s. Keep the first/LCP slide eager
- CSS backgrounds: grep integrated stylesheets for `url(...images...)`. Do not leave below-fold photos on a selector that always matches.
  - Prefer `active-in-view` on the section (lozad adds `.active`) and move the `background-image` to `.section.active` (keep a solid fallback color on the base selector). Example: `.consult` uses `active-in-view`; `.consult.active` loads `consult-bg.webp` (after the WebP polish step).
  - Or use `lazy-bg` + `data-bg-src` and remove the CSS `url()`
- Decorative tiny assets (e.g. quote mark SVG) may stay in CSS
- Keep eager: header logo, first homepage hero image, attorney banner photo (above the fold)
- Hidden schema images (`class="hide"`) may stay as-is
- Match the theme’s fade-in class behavior on load
- If a lazy image sits inside a parent that already animates (`animate opacity0 fadeIn…`), add `data-lazy-fade="false"` so the image fade does not stack with the container animation

Before finishing, grep again for `<img src=` in the files you integrated. Any remaining `src=` must be one of the eager exceptions above.

Confirm patterns in `js/main.js` (or project equivalent) before applying.
