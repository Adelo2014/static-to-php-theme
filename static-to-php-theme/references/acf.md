# ACF integration workflow

**Approval gate: pause after Step 1 only.** After approval, run Steps 2–3 immediately and continue remaining work.

## Step 1: Create an ACF plan

1. Review static HTML and the PHP template. Identify editable text, images, and repeating sections.
2. Assign **one content block near the top** to `get_the_content()` / `the_content()` — not ACF.
3. Do **not** create alt text fields for Image fields. Pull `alt`, `width`, and `height` from the Media Library.
4. **Link fields include the button text.** When a CTA uses an ACF Link field, do **not** add a sibling text field for the label. Use the Link field’s title for the visible button text and `url` / `target` for the href. Apply this to every button or text-link pair (including “read more” links). A template fallback title is fine when the Link title is empty.
5. Build a plan table: Field Label, Field Name, Field Type, Required, If Empty (Exclude vs Use Fallback). Paragraphs **>50 words** → Exclude when empty (no fallback).
6. Do **not** use ACF **Tab** fields. List fields in page order as a single group. Plan markdown may use section headings for readability, but those headings must not become Tab fields in JSON.
7. **Section visibility toggles** — For multi-section custom templates (especially homepages), add a true/false **Show** field per section (`show_{section}`), default on. Keep the section markup in the template; hide it when the toggle is off so it can be turned back on later. Treat an unset field as shown. Do not delete section markup when hiding.
8. Location rule: match the page template (or page ID when intentionally page-specific).
9. Add `data-acf-field="field_name"` on elements prepared for dynamic content. For Link CTAs, point this at the Link field (not a separate text field).
10. Write the plan as a **project-local** markdown file (e.g. `.cursor/skills/static-to-php-theme/acf-plan-{slug}.md` or `data/acf-plan-{slug}.md`).
11. **Pause. Ask for permission before Step 2.**

## Step 2: Generate ACF JSON

After approval, generate ACF JSON for sync/import. Name the group after the page (e.g. **"Homepage"**, **"About"**) — not "X Template Fields". Field instructions in complete sentences. Leave Field Group Description blank unless the project requires otherwise. Do **not** generate ACF Tab fields.

## Step 3: Code fields into the template

Implement per the plan. Exclude empty repeaters and long empty text. Short taglines/images may use static fallbacks. For Link CTAs, render `$link['title']` as the button text (with a fallback title when empty) — do not read a separate `*_button_text` field. Wrap each section in its Show toggle (unset = shown). Then continue remaining skill work.
