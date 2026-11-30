---
name: static-to-php-theme
description: Integrates static HTML/CSS templates into a WordPress PHP base theme by comparing section-by-section and updating PHP templates to match. Runs remaining steps continuously; pauses only for the ACF plan approval gate. Use when static templates are provided in a static/ folder, when integrating HTML into header.php/footer.php/page templates, or when the user asks to sync static and PHP template markup.
---

# Static Template to PHP Theme Integration

Integrate static HTML/CSS templates into the dynamic WordPress base theme by comparing each section in the static file against the corresponding PHP template and updating the PHP to match.

**Scope:** Reusable across projects. Do not hard-code one client’s homepage sections, ACF field names, or completed checklists into this skill. Per-project progress and ACF plans live in the project (e.g. `.cursor/skills/` or `data/`) — not in the user skill copy.

Read the matching reference **before** that phase. Do not rely on memory of a previous project.

| Phase | Read |
| --- | --- |
| Markup substitutions, sidebar, attorney PDF, body class, vendors | [references/integration-rules.md](references/integration-rules.md) |
| Custom-template fields | [references/acf.md](references/acf.md) |
| Header, footer, contact forms, page sidebar | [references/partials.md](references/partials.md) |
| CSS/JS overwrite, Swiper order, pause buttons, render-blocking | [references/css-js.md](references/css-js.md) |
| WebP, logo PNG, lazy-load | [references/polish.md](references/polish.md) |
| Project checklist | [references/checklist.md](references/checklist.md) |

## Execution model

When this skill is invoked (or the user says to continue / “next step” without naming a single section):

1. **Inventory** `static/*.html` and map each to a PHP target (existing template, new `template-*.php`, or CPT single/archive).
2. **Copy assets** — overwrite project `images/` with `static/images/`, `fonts/` with `static/fonts/`, theme CSS with `static/styles/`, and theme JS with `static/scripts/` when those folders exist. CSS/JS copies are **full file replacements**, not merges. Raster WebP conversion is the polish step, after the copy.
3. **Run continuously** through remaining unmatched static files and shared partials (header → footer → templates → CSS/JS overwrite → polish, including WebP conversion).
4. **Do not stop** between ordinary sections waiting for “next step.”
5. **Stop only for approval gates**, then resume automatically after the user answers:
   - **ACF plan** — after creating the plan (`data-acf-field` + plan markdown), pause before generating ACF JSON / coding fields. See [references/acf.md](references/acf.md).
   - **Ambiguous product decisions** — only when static vs PHP intent cannot be resolved from the skill rules.
6. Track progress in a **project-local** checklist ([references/checklist.md](references/checklist.md)). Do not treat another project’s completed checklist as done for the current site.
7. When nothing remains, report status and stop.
8. **Delete `static/` when done** — remind the user, or delete it only if they explicitly ask.

“One section at a time” means **work methodically**. It does **not** mean pause for confirmation after every section.

## Source and target files

| Static file (typical) | PHP target (typical) |
| --- | --- |
| `static/index.html` | Homepage template + shared partials (`header.php`, `footer.php`) |
| Other `static/*.html` | Matching page templates, CPT singles/archives, or shared includes |

Map from actual filenames in the project’s `static/` folder. Static files are the source of truth for markup, classes, structure, and dimensions. PHP keeps dynamic WordPress/ACF values.

- **Images:** copy `static/images/` over project `images/` and overwrite. Convert rasters to WebP in polish.
- **Fonts:** copy `static/fonts/` over project `fonts/` and overwrite. Also overwrite `webfonts.css` when static has it.
- **CSS / JS:** full overwrite of the matching theme files. See [references/css-js.md](references/css-js.md).

## Gates that apply on every project

Details and the rest of the rules are in the references above. These are easy to miss if a reference is skipped:

- Match static markup; keep PHP for URLs, menus, ACF, and queries.
- Homepage `<main id="main">` even if static omits the id.
- `mobile-menu-accordion` on the body class only when static `<body>` has it.
- Attorney Print PDF stays `if (false)` unless the user confirms PDFs are included.
- Attorney photo fallback is `images/_attorney.webp`, never `_attorney.png`.
- Remove default page-sidebar TOC and posts slider. Do not ask.
- Link fields carry button text. No ACF Tab fields. Pause after the ACF plan, not before it is written.
- Footer copyright firm name links to `home_url()`. PaperStreet links use `target="_blank" rel="noopener"`.
- Footer logo is lazy-loaded. `images/base/logo.png` is rasterized from the SVG and is not converted to WebP.
