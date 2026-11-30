# Shared partials

## Header (`header.php`)

1. Diff mobile top, mobile header, desktop header against static.
2. Remove mega menu / header search / other chrome if absent from all static HTML.
3. Wire logo, phones, and menus to project dynamics (options, offices CPT, `wp_nav_menu`).
4. If static `<body>` includes `mobile-menu-accordion`, add that class in `add_body_classes()` in `functions.php`.

## Footer (`footer.php`)

1. Diff footer against static.
2. Prefer inline static-matching markup over unused footer modules when the design does not use modules.
3. Remove base-theme-only blocks (e.g. Theme Switcha / `#bottom-slideout`) when absent from static.
4. Forms: use the project’s form integration, not pasted static form fields. Match the wrapper and heading from **Contact form formatting** below.
5. **Gravity Forms field icons** — If static GF labels include Font Awesome icons, inject them with JS (typically in `js/main.js`). Do **not** paste icons into Gravity Forms admin. Walk visible `.gfield` elements in order (skip hidden, HTML, captcha, section, honeypot). Prepend the matching icon from the static sequence onto `label.gfield_label`. Typical order: `far fa-user`, `far fa-envelope`, `far fa-phone`, then any remaining icons from static (e.g. `far fa-align-left` for comments). Skip a field if the label already has an `<i>`. Run on ready and on `gform_post_render`.
6. **Footer disclaimer** — If the static footer includes disclaimer copy, add a field on **PS General Options** (options page `ps-general`, usually group **"PS General Options Page"**). Use a Textarea named `footer_disclaimer`. Do **not** add an ACF Tab for it; place it with the other general fields (not under Page IDs / API Keys). In `footer.php`, output that option and use the static disclaimer as fallback when empty. Field instructions in complete sentences.
7. **PaperStreet links** — Any link to `paperstreet.com` must include `target="_blank"` and `rel="noopener"` (e.g. `target="_blank" rel="noopener"`). Apply this to every PaperStreet credit in the footer and anywhere else the URL appears. Do not leave the credit opening in the same tab.
8. **Footer logo** — The footer logo is below the fold. Lazy-load every instance with `class="lazy-img"` and `data-img-src` (no eager `src`), including compact/contact footers and shared includes such as `include-footer-top.php`. Do this even if the static HTML uses a regular `src`. Keep the header logo eager.
9. **Footer copyright firm name** — In `.footer-copyright`, always wrap the firm name in a link to `home_url()`, even when the static slice uses plain text (e.g. `© 2026 Firm Name. All rights reserved.`). Apply this to every footer variant (full, compact, contact).

## Contact form formatting

Check every contact form in `static/*.html` before wiring forms in PHP. A shared form’s wrapper and heading apply to **every** contact form in the theme, not only the page where you first saw them.

1. Find each `<section class="form-container">` (or whatever wrapper the slice uses) and the heading inside it. Example from a blog detail sidebar:

```html
<section class="form-container">
	<h2>Contact Us To<br> Get Started</h2>
```

2. When that wrapper and heading are the same on every static contact form, use them for every contact form in PHP: contact templates, blog sidebar, default page sidebar, footer, and any other `gravity_form()` (or project form) output. Put the markup in one shared include and call that include everywhere. Do not leave a form as a bare `gravity_form()` call, and do not invent a second heading.
3. Keep the Gravity Form (or the project form) inside that section. Do not paste the static `<form>` fields.
4. Use different markup only when a static page shows **specific formatting for a different form** (a different wrapper class, heading, or layout). Match that page to its own static form. Every other contact form still uses the shared wrapper and heading.
5. Copy the heading HTML from the slice, including a `<br>` when the slice has one.

## Default page sidebar

In `includes/include-page-sidebar.php`, **remove** the table of contents (`#sidebar-toc` / `[toc]`) and the generic posts slider (`include-posts-slider.php`) by default. Do not pause to ask. Align remaining blocks (links, forms, project-specific promos) with static and existing ACF. Restore TOC or the posts slider only if the user explicitly asks.
