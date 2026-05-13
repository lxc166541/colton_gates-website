# Colton Gates — Claude Code Rules
**Project:** coltongates.com Shopify Theme Build  
**Platform:** Shopify (Dawn base) · Local dev via Shopify CLI  
**Store:** colton-gates-design.myshopify.com

---

## Critical Rules — Never Break These

### No Temp Files
Never use temp files or intermediate files when editing any file in this project.  
Shopify CLI validates every file in the theme directory. Any file that is not a valid Shopify theme file — including `*.tmp.*`, `*.bak`, or any other intermediate file — will cause an upload error and break the preview.

**Always use `str_replace` to edit existing files in place. Never create a copy to edit.**

### No Full File Rewrites Unless Asked
Do not rewrite entire files when a targeted str_replace will do. Rewrites increase the risk of dropping required Liquid tags (like `{{ content_for_header }}`) or breaking valid JSON structure.

### JSON Files — Direct Edits Only
`templates/index.json` and all other `.json` files must remain valid JSON at all times.  
After any edit to a JSON file, mentally validate: every `{` has a matching `}`, every key has a value, no trailing commas on last items.

### Required Liquid Tags — Never Remove
`layout/theme.liquid` must always contain:
- `{{ content_for_header }}` inside `<head>`
- `{{ content_for_layout }}` inside `<body>`

Removing either of these breaks the entire theme.

---

## Project File Structure

```
colton-gates-theme/
├── assets/
│   └── base.css          ← Brand CSS variables and overrides live here
├── layout/
│   └── theme.liquid      ← Master layout — edit with extreme care
├── sections/
│   ├── header.liquid     ← Custom 3-column brand header
│   ├── cg-maker-story.liquid  ← Custom maker story section
│   └── ...               ← Dawn default sections (modify carefully)
├── templates/
│   └── index.json        ← Homepage section order — must stay valid JSON
└── CLAUDE.md             ← This file
```

---

## Brand Design System

### Colors
```css
--color-sage: #6F7A6B;
--color-desert-sand: #DCCDB8;
--color-rust: #A64B32;
--color-clay: #7E5A46;
--color-charcoal: #2B2B2B;
--color-cream: #F2EFE6;
--color-antique-gold: #C8A46A;

--color-bg-primary: #1A1714;
--color-bg-secondary: #2B2B2B;
--color-text-primary: #F2EFE6;
--color-text-secondary: #DCCDB8;
--color-accent: #C8A46A;
--color-accent-hover: #A64B32;
```

### Typography
- **Primary (headings, UI, nav):** Trade Gothic Next, Light Tracked — placeholder: Montserrat 300
- **Secondary (body, editorial):** Cormorant Garamond Regular
- **Accent (labels, small caps):** Montserrat Medium Letterspaced

### Font Loading
Google Fonts embed is in `layout/theme.liquid` `<head>`:
- Cormorant Garamond (300, 400, 600 — normal and italic)
- Montserrat (300, 400, 500)
- Trade Gothic Next: pending — web font files coming from designer via Adobe CC

---

## Homepage Sections (templates/index.json)

Current order:
1. `image_banner` — Hero with headline + CTA
2. `maker_story` (cg-maker-story) — Two-column brand story section

Planned additions:
3. Trust icon row — Handcrafted · Premium Materials · Built to Last · Made in Texas
4. Featured product spotlight
5. Featured collection grid

---

## Header Layout

Three-column split nav (sections/header.liquid):
- **Left:** SHOP · OUR STORY · CRAFTSMANSHIP
- **Center:** COLTON GATES wordmark
- **Right:** JOURNAL · CONTACT · cart icon

Styles: background #1A1714, cream text, Montserrat 300, 0.15em tracking, uppercase, 1px antique gold bottom border.

---

## Custom Section Naming Convention

All custom sections built for this project are prefixed `cg-`:
- `cg-maker-story.liquid`
- `cg-trust-icons.liquid` (planned)
- `cg-featured-product.liquid` (planned)

Dawn default sections are left unprefixed and modified minimally.

---

## Workflow Notes

- Dev server runs in **Terminal 1** — never stop it unless restarting
- Claude Code and all edits run in **Terminal 2**
- Shopify CLI auto-pushes on file save — no manual push needed during dev
- Always `git commit` after completing a logical unit of work
- If a Shopify upload error appears, check for temp files first: `ls -la templates/ layout/`
