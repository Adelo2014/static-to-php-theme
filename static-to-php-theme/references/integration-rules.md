# Integration rules

1. **Compare by CSS selector or HTML comment** — locate the same section in both files.
2. **Match static markup exactly** — classes, structure, spacing, icon classes, width/height attributes, and formatting.
3. **Preserve PHP dynamics** — keep `<?php ... ?>` for URLs, site name, ACF, menus, queries. Do not replace dynamics with static placeholders.
4. **Common PHP substitutions** (adapt to the project’s menus, CPTs, and helpers):

   | Static                         | PHP (typical)                                                                                  |
   | ------------------------------ | ---------------------------------------------------------------------------------------------- |
   | `images/logo.svg`              | `<?php echo get_template_directory_uri(); ?>/images/logo.svg`                                  |
   | Hard-coded site name in `alt`  | `alt="<?php echo get_bloginfo('name'); ?>"`                                                    |
   | Home `#` / home link           | `href="<?php echo home_url(); ?>"`                                                             |
   | Hard-coded phone               | Theme phone helper / office CPT / options field as used by the project                         |
   | Utility / main / footer nav    | `wp_nav_menu()` with the project’s menu names                                                  |
   | Office blocks                  | Loop `offices` (or project equivalent) with address/phone ACF fields                           |
   | Contact form markup            | Gravity Forms (or the project form) inside the static form wrapper. See [partials](partials.md) |
   | Copyright firm name            | Site name linked to `home_url()` in footer copyright — always, even if static is plain text |
   | PaperStreet credit / site link | `href="https://www.paperstreet.com"` with `target="_blank" rel="noopener"`                     |
   | Footer disclaimer copy         | ACF option `footer_disclaimer` on PS General Options, with static text as fallback             |

5. **Remove PHP-only features absent from static** — if markup exists in PHP but not in any `static/*.html`, remove it from PHP after confirming absence across static files.
6. **Skip placeholder preloaders** — if static `#preloader` heading is still `"This Is A Preloader"`, do not integrate it; remove from PHP if present.
7. **Default page sidebar extras** — when touching default page sidebars (`includes/include-page-sidebar.php`), **remove** these by default. Do not ask. Do not keep them only because the base theme includes them:
   - Table of contents (`#sidebar-toc` / `[toc]`)
   - Generic posts slider (`include-posts-slider.php`)
   Only put them back if the user explicitly asks.
8. **Homepage animation classes** — if the homepage JS expects it, any element with class `animate` should also have `opacity0` (e.g. `class="animate opacity0 fadeInUp"`). Confirm against the project’s `homepage.js` / animation setup.
9. **Homepage `<main>` landmark** — the homepage template must use a `<main>` landmark with `id="main"` even if the static template omits `id="main"` (e.g. `<main id="main" …>`). Keep any other static classes/attributes on that element.
10. **`mobile-menu-accordion` body class** — Check the static `<body>` class list. If `mobile-menu-accordion` is present, add `$bodyClasses[] = 'mobile-menu-accordion';` in `add_body_classes()` in `functions.php`. Do not rely only on the PS General Options `mobile_menu_type` field being filled. Skip this class if static does not use it.
11. **Attorney Print PDF** — In `includes/include-attorney-banner-a.php` (and the same block in other attorney banners), the Print PDF link is gated with `if (true)` / `if (false)`. Leave it **`if (false)` by default**. PDFs are not part of every hosting package. Only set it to `true` when the user confirms PDF generation is included. Do not enable it just because the static slice shows the link.
12. **Attorney placeholder image** — Default attorney photos (listing boxes, banners, modules, CSS fallbacks) must use `images/_attorney.webp`. Never use `_attorney.png`. If static HTML or existing PHP uses the `.png`, change it to `.webp`.
13. **JS library load order** — Compare `static/*.html` script tags to `functions.php` enqueues. If theme JS calls a vendor library (especially `anime.min.js` before `homepage.js`), enqueue that library **first** as a WordPress dependency. Do not invert static order. Keep vendor scripts in the footer and deferred. Load a vendor only on pages that call it (e.g. anime on the homepage / animations template, not every page).
14. **Unused JS libraries** — After mapping static scripts, grep theme JS/PHP for real usage. Do **not** enqueue static leftovers that are never initialized (`simplebar`, `sticky`, `modernizr` are common). Remove unused `wp_enqueue_script` / `wp_enqueue_style` calls from `functions.php` (e.g. Masonry if the blog grid no longer uses it, Lity if nothing has `data-lity`). Prefer dropping unused vendors over matching the static HTML tag-for-tag.
15. **Contact form formatting** — See [partials](partials.md). Check every static contact form before wiring forms in PHP.

## Template classification

Before adding ACF fields, classify each template:

| Type | Signs | Approach |
| --- | --- | --- |
| **Shared / CPT / standard** | Listing grids, CPT bios, blog archive/detail, contact, sidebars driven by existing CPTs or core posts | Sync markup; reuse existing fields/queries. Prefer **no new ACF** unless a clear gap exists. Continue without pausing. |
| **Custom content template** | Unique multi-section layout (hero, repeaters, mixed media, section-specific copy/images not from a CPT loop) | Use the [ACF workflow](acf.md). Sync markup + write plan, then **pause for approval** before JSON/fields. |

Homepages, attorney landings, practice landings, and contact pages **differ by project**. Always derive sections and fields from **this** project’s static HTML — do not reuse another project’s ACF plan or field group.

## Example: Static → PHP

**Static:**

```html
<img src="images/logo.svg" alt="Client Name" width="366" height="87" />
```

**PHP:**

```php
<img src="<?php echo get_template_directory_uri(); ?>/images/logo.svg" alt="<?php echo get_bloginfo('name'); ?>" width="366" height="87" />
```

Use the same approach for every section: match structure from static; substitute only the dynamic bits.
