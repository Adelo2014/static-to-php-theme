# CSS and JavaScript

## CSS overwrite

**Overwrite, do not merge.** Early in integration (with images/fonts), copy every file in `static/styles/` over the matching theme stylesheet and replace the theme file entirely. Static CSS is the source of truth. Do **not** diff-and-patch, keep leftover base-theme selectors, or leave base-theme rules that are absent from static.

**Typical filename map:**

| Static | Theme |
| --- | --- |
| `static/styles/style.css` | theme root `style.css` |
| `static/styles/critical.css` | `css/critical.css` |
| `static/styles/critical-attorneys.css` | `css/critical-attorneys.css` |
| `static/styles/homepage-style.css` | `css/homepage-style.css` |
| `static/styles/subpage-style.css` | `css/subpage-style.css` |
| `static/styles/webfonts.css` | `css/webfonts.css` |
| other `static/styles/*.css` | `css/<same-filename>` |

After each overwrite, fix **only**:

1. **Image URL paths** in root `style.css` (`../images/` → `images/`). Leave `css/*.css` as `../images/`.
2. WebP extensions later in the polish step ([polish](polish.md)).
3. Swiper enqueue order / pause-button CSS as required below — add those on top of the copied static file if the slice still needs them. Do not restore deleted base-theme CSS to do it.
4. **`all.min.css` font-display** — In `css/vendor/all.min.css` (copied from `static/styles/vendor/all.min.css`), every `@font-face` must use `font-display: swap`. Font Awesome ships `font-display: block`. After overwrite, replace every `font-display:block` / `font-display: block` with `font-display:swap`. Do not leave `block` on any face in that file.

Keep theme-only sheets that have **no** static counterpart (`login.css`, `editor-style.css`, `pdf.css`, unused module CSS). Do not invent static files for them.

**Image URL paths by stylesheet location:**

| Stylesheet location    | Correct image path                                 |
| ---------------------- | -------------------------------------------------- |
| Theme root `style.css` | `url('images/...')`                                |
| `css/*.css`            | `url('../images/...')`                             |
| `static/styles/*.css`  | Keep as in static (usually `url('../images/...')`) |

Do not copy `../images/` from static into root `style.css`.

## Stylesheet order

Read every `static/*.html` `<link rel="stylesheet">` and match that cascade in `functions.php`. A delayed stylesheet still wins over an earlier render-blocking sheet when its `<link>` is later in the document. Typical slice order:

1. `normalize.min.css`
2. `all.min.css` (Font Awesome)
3. `swiper-bundle.min.css`
4. `webfonts.css`
5. `critical.css` — this is **after** Swiper, so bullet size, shape, color, and button rules in critical overwrite Swiper defaults
6. `homepage-style.css` or `subpage-style.css` (plus `critical-attorneys.css` on attorney pages, after subpage CSS)
7. `style.css`

Skip vendors the theme does not use (Lity, SimpleBar, a second Normalize). Do not print Font Awesome or Swiper after `style.css`.

Match that cascade **without** making Swiper CSS render-blocking:

1. Print Swiper in `wp_head`, before `critical-css`. Give `webfonts` a dependency on `swiper`, and `critical-css` a dependency on `webfonts`, so the head order is Swiper, webfonts, critical. Do **not** enqueue Swiper only in the footer — that puts it after critical and Swiper defaults replace critical slider rules.
2. Keep `critical-css` (and `critical-attorneys-css`) render-blocking. Keep Swiper, webfonts, homepage, subpage, and `style.css` in `ps_delay_styles()`.
3. After Swiper and critical, print homepage or subpage CSS, then attorney critical CSS when needed, then `style.css`. Chain those dependencies so nothing that follows Swiper in the slice is printed before it.
4. After the CSS overwrite, raise specificity on homepage and subpage slider rules that Swiper still beats. Swiper’s `.swiper-horizontal > .swiper-pagination-bullets` sets `bottom`, `top`, `left`, and `width` and beats a shorter selector such as `.hero .swiper-pagination`. Repeat the slice pagination (and any other losing slider) rules on selectors at least as specific, for example `.hero .swiper-horizontal > .swiper-pagination-bullets` and `.hero .swiper-pagination.swiper-pagination-horizontal`. Do the same in `css/subpage-style.css` when that file styles sliders.
5. Raise button overrides the same way — prefer `button.swiper-button-next` / `button.swiper-button-prev` and the same prefix on `:after` / hover / focus.
6. Use `!important` only where Swiper already uses it, or where equal-specificity would still lose (common for `:after` `content`, `display`, and absolute `position` / `left` / `right`).

**Swiper autoplay pause/play (required):** Any slider with autoplay must get a pause/play toggle. `addPauseButtons()` in `js/sliders.js` should attach `.swiper-autoplay-toggle` to every autoplaying `.swiper` that does not have `no-pause`. This must work for class-only sliders (e.g. `.js-hero-slider`) — do **not** require an `id`. **If the slider has pagination**, append the toggle **inside** the pagination element (the Swiper `pagination.el`, typically `.swiper-pagination`) so it sits with the bullets — not on the swiper root. If there is no pagination, append to the `.swiper` as usual. Click handling should use the closest `.swiper` instance, or `data-swiper-target` when the toggle lives outside the slider (pagination outside `.swiper`, or a toggle in `.help-wrap` with `margin-left: auto`). Opt out with class `no-pause`.

Example pattern (adapt values from the static slice; do not copy these sizes into every project):

```css
button.swiper-button-next,
button.swiper-button-prev {
	position: unset !important;
	top: auto !important;
	left: auto !important;
	right: auto !important;
	margin-top: 0 !important;
	/* ...slice styles... */
}

button.swiper-button-next:after,
button.swiper-button-prev:after {
	display: none !important;
}
```

## JavaScript overwrite

**Overwrite, do not merge.** Early in integration (with images/fonts/CSS), copy every file in `static/scripts/` over the matching theme script and replace the theme file entirely. Static JS is the source of truth. Do **not** diff-and-patch `main.js` / `homepage.js` / page scripts, keep leftover base-theme functions, or leave base-theme behavior that is absent from static.

**Typical filename map:**

| Static | Theme |
| --- | --- |
| `static/scripts/main.js` | `js/main.js` |
| `static/scripts/homepage.js` | `js/homepage.js` |
| `static/scripts/sliders.js` | `js/sliders.js` |
| other `static/scripts/*.js` | `js/<same-filename>` (vendors such as `swiper-bundle.min.js` included when names match) |

After each overwrite, add **only** WordPress-required extras that static cannot contain (e.g. Gravity Forms label-icon injection in `js/main.js`). Append those to the copied static file. Do not restore the old base-theme `main.js` to get them.

Keep theme-only scripts that have **no** static counterpart (e.g. `js/common.js` when static has no `common.js`). Do not delete them just because static omitted the file. Do not copy a static vendor into the theme if nothing enqueues or calls it.

## JavaScript libraries

Compare `static/*.html` `<script>` tags to `functions.php`. Static order is the source of truth for **dependencies**, not a license to load every vendor on every page. Theme **file contents** still come from the overwrite step above.

**Load order (required):** If `homepage.js` (or another theme script) calls `anime()`, enqueue `anime.min.js` first and list it as a dependency of that script. The base theme often loads anime only on `template-animations.php`, which leaves homepage hero/letter animations broken. Keep both scripts in the footer and deferred — WordPress prints dependencies first, and `defer` preserves that order. Do **not** move anime into `wp_head` to “fix” it.

**Unused vendors:** Grep theme JS and PHP before enqueueing. Typical static leftovers that are **not** used unless initialized: `simplebar`, `sticky.min.js`, `modernizr`, `masonry` (only if `#blog-grid` Masonry remains), `lity` (only if `data-lity` exists). Remove those `wp_enqueue_script` / `wp_enqueue_style` calls from `functions.php`. Do not add a static vendor just because the HTML includes the tag.

## Render-blocking resources

Required polish step — after markup is synced and CSS/JS are overwritten from static, fix anything that can block first paint. Do not skip this because the static HTML loads vendors in the `<head>`.

1. **CSS** — Keep **only** `critical-css` (and `critical-attorneys-css` on attorney pages) as render-blocking. Defer every other theme stylesheet through `ps_delay_styles()` using `media="print" onload="this.media='all'"` plus a `<noscript>` fallback. Typical handles: `normalize`, `homepage-css`, `subpage-css`, `stylesheet`, `webfonts`, `fa-all`, `swiper`.
2. **Stylesheet order** — Match the static `<link>` order (see Stylesheet order above). Swiper is delayed but printed before render-blocking `critical.css`, so critical slider rules overwrite Swiper. Homepage, subpage, and `style.css` follow critical and stay delayed.
3. **JavaScript** — Keep theme and vendor scripts in the footer. Defer non-critical JS (`ps_defer_scripts`). Do not move libraries into `wp_head` to fix load order; use WordPress dependencies instead.
4. **Unused vendors** — Removing unused CSS/JS (Lity, Masonry, SimpleBar, etc.) is part of this step. Extra unused stylesheets in the head are render-blocking even when delayed poorly.
5. **Fonts** — Preload only the primary `.woff2`. Do not preload every weight. Keep `webfonts.css` delayed. In `css/vendor/all.min.css`, every `@font-face` must use `font-display: swap` (replace Font Awesome’s default `block`).
6. Do **not** change enqueue order as a substitute for the delay filter. Order is for cascade (Swiper before critical, then homepage or subpage, then `style.css`); the delay filter is the render-blocking fix.
7. Lighthouse may still list `critical.css`. That is expected. Other theme CSS and vendor CSS should not appear as render-blocking.
