# AGENTS.md

Static Indonesian-language dealer landing site for KIA (sales consultant Adi). Plain HTML + one CSS file — no framework, no JavaScript, no package manager, no build step, no server. Entry point: `index.html`. All paths are relative so the site works from `file://` without a server.

## Project Overview

- **Type:** Static multi-page marketing/landing site for a KIA dealership.
- **Tech:** Plain HTML5 + a single CSS file. No front-end framework, no JavaScript, no preprocessor.
- **Entry point:** `index.html`.
- **No** package manager, build tool, bundler, task runner, or server is used or required.
- **No JavaScript anywhere** — the site must function purely with HTML + CSS. `grep <script` should return nothing.
- Content language is Indonesian (`lang="id"` on every `<html>`).

## Project Structure

```
KIA/
├── index.html          Home page (full product line-up)
├── about.html          About the dealer / company page
├── profile.html        Sales consultant profile page (Adi)
├── css/
│   └── style.css       Single shared stylesheet for ALL pages
├── assets/
│   ├── images/         All raster image assets (see Images/Assets)
│   └── spesifikasi/    Product brochure PDFs (see Specification Brochures)
└── .vscode/
    └── launch.json     Launches index.html in Chrome for local viewing
```

## Pages

There are exactly three pages. Every page carries the shared header + footer markup (see Shared Components).

### `index.html` — Home
Sections in order:
1. **`.hero`** — headline, lead text, `hero-actions` buttons (`.btn-red` → `#produk`, `.btn-ghost` → WhatsApp "Hubungi Sales"), `hero-points`, `hero-visual` with `hero-car.jpg` and a promo chip.
2. **`.strip`** — 4 benefit items (`Harga Terbaik`, `Kredit Mudah`, `Unit Siap Antar`, `Garansi Resmi`) with inline SVGs.
3. **`#produk`** — product grid (`.grid-3` of `.card`) listing all 6 KIA models (Sonet, Seltos, Carens, Carnival, EV6, EV9). Each card's button is a **"Lihat Spesifikasi"** link to its brochure PDF (see Specification Brochures).
4. **`#terlaris`** — Best Seller section (`.best-list` of `.best-card`): 3 models, each with a `.btn-wa` **"Tanya Sales"** WhatsApp CTA.
5. **`#promo`** — Promo section (`.grid-3` of `.card`): 3 promo cards, each with a `.btn-red btn-block` **"Tanya Promo"** WhatsApp CTA, plus a `<ul>*Syarat & Ketentuan berlaku </ul>` note.
6. **`.cta-band`** — closing CTA with `.btn-white btn-lg` **"Chat WhatsApp"**.
7. **`.site-footer`** — shared footer.

### `about.html` — About
Sections: `.page-head` (with `.crumb` breadcrumb), `.split` about text with `.frame` image (`profile-comp.jpeg`) and `.stats-row`, `.value-grid` of 4 `.value-card`s, `.split` reasons list (`.check-list`) + `.guarantee-panel`, `.quote` blockquote (links "Adi" to `profile.html`), `.cta-band`, footer.

### `profile.html` — Profile
Sections: `.page-head` (no breadcrumb here), `.profile-grid` containing `.avatar-card` (contact info list) + `.profile-info` (bio + `.profile-actions`: `.btn-wa` "Chat WhatsApp" and `.btn-outline` "Lihat Produk KIA" → `index.html#produk`), `.mini-grid` of 3 `.mini-card`s, `.cta-band`, footer.

## Shared Components / Markup

Because this is a static site with **no includes or templating**, the following markup is **duplicated verbatim in all three HTML files**:

- **Header/navigation** (`.site-header` → `.nav-wrap`): logo + `nav-toggle` checkbox + `.nav-menu` (3 `.nav-link`s + a "Chat WhatsApp" `.btn btn-wa btn-sm`) + `.burger` label.
- **Footer** (`.site-footer`): brand/logo, "Navigasi" column, "Hubungi Kami" column (WhatsApp link, business hours, showroom location), and `.footer-bottom` copyright line.

**Rule:** Any change to the header, nav, burger, footer, or any shared/global CTA must be applied **identically across all three files** or the pages will drift. `.vscode/launch.json` opens the site for manual cross-page comparison.

## Navigation Rules

- Visible top-nav menu: **Home** (`index.html`), **About** (`about.html`), **Profile** (`profile.html`), plus a "Chat WhatsApp" button (not a normal link).
- The footer "Navigasi" column additionally links **Produk** (`index.html#produk`) and **Promo** (`index.html#promo`), which are not in the top nav.
- Active page is marked by adding `class="active"` to that page's `.nav-link` **in that file only** (e.g. `about.html` puts `active` on the About link). All other `.nav-link`s remain plain.
- When adding/renaming a menu item: update the `.nav-menu` in all three pages, update the footer "Navigasi" column in all three pages, and set `active` correctly in each page.

## Mobile Navigation

The mobile menu is a **pure-CSS checkbox hack** — there is intentionally no JavaScript.

- Markup: `<input type="checkbox" id="nav-toggle" class="nav-toggle">` (hidden via `display:none`) followed by `<nav class="nav-menu">`, followed by `<label for="nav-toggle" class="burger">` with 3 `<span>` bars.
- CSS: `.burger` is `display:none` on desktop; at `@media (max-width: 880px)` the burger shows and `.nav-menu` becomes a hidden absolutely-positioned dropdown (below the header). `#nav-toggle:checked ~ .nav-menu` shows the menu, and `:checked` toggles the burger bars into an X.
- The header order matters: checkbox **must** precede both `.nav-menu` and `.burger` so the `~` sibling selector works.
- **Preserve this pattern.** Do not replace it with JS-driven menus, and do not remove `id="nav-toggle"` / the sibling structure.

## WhatsApp CTA

- **Number (intl):** `6285353297856`. Display format used in text: `+62 853-5329-7856`.
- **URL format:** `https://wa.me/6285353297856?text=<URL-encoded message>` (query param `text`).
- Every WhatsApp link uses `target="_blank" rel="noopener"`.
- Pre-filled messages are URL-encoded Indonesian. Observed message patterns in the codebase:

| Button text (label) | Typical message intent |
|---|---|
| **Chat WhatsApp** | General inquiry about KIA products / best offer / persisted as "menanyakan ... mobil KIA" |
| **Hubungi Sales** | "saya ingin konsultasi untuk pembelian mobil KIA" |
| **Tanya Sales** | Per-model inquiry, e.g. "saya tertarik dengan KIA X. Mohon info ketersediaannya." |
| **Tanya Promo** | "saya ingin menanyakan promo KIA X." |
| **(footer contact)** | General inquiry: "saya ingin bertanya tentang produk KIA." |

- Encoding style: spaces → `%20`, `,` → `%2C`, `.` → `.` kept literal, apostrophes → `%2C`-style not used; model names appear unencoded as in the source. Match the existing encoding exactly (don't invent new formatting).

### CTA locations
- **Nav** (all 3 pages): "Chat WhatsApp" (`.btn btn-wa btn-sm`) inside `.nav-menu`.
- **Hero** (`index.html` only): "Hubungi Sales" (`.btn btn-ghost btn-lg`).
- **Product cards** (`index.html` `#produk`): "Lihat Spesifikasi" — links to PDFs, **not** WhatsApp (see Specification Brochures).
- **Best Seller cards** (`index.html` `#terlaris`): "Tanya Sales" (`.btn btn-wa`).
- **Promo cards** (`index.html` `#promo`): "Tanya Promo" (`.btn btn-red btn-block`).
- **CTA band** (all 3 pages): "Chat WhatsApp" (`.btn btn-white btn-lg`). Page 2 and 3 use the same general inquiry message; `index.html` uses the "penawaran terbaik" message.
- **Profile page** (`profile.html`): `.profile-actions` has "Chat WhatsApp" (`.btn btn-wa btn-lg`) and "Lihat Produk KIA" (`.btn btn-outline btn-lg` → `index.html#produk`).
- **Footer** (all 3 pages): WhatsApp number link with the general inquiry message.

## Specification Brochures

Product card buttons labelled **"Lihat Spesifikasi"** link to brochure PDFs in `assets/spesifikasi/` and open in a new tab. Each is an `<a>` with `class="btn btn-wa btn-block"`, `target="_blank"`, and `rel="noopener noreferrer"`. Exact file names (verbatim, including spaces/case/parentheses — audit the filesystem before referencing):

| Product | PDF |
|---|---|
| KIA Sonet | `assets/spesifikasi/The New Sonet Brochure-V2.pdf` |
| KIA Seltos | `assets/spesifikasi/Brosur KIA Seltos.pdf` |
| KIA Carens | `assets/spesifikasi/The All New Carens Brochure-V2.pdf` |
| KIA Carnival | `assets/spesifikasi/brosur_carnival_nov24.pdf` |
| KIA EV6 | `assets/spesifikasi/Kia EV6 (CV) Brochure_240717_081638.pdf` |
| KIA EV9 | `assets/spesifikasi/Kia EV9 (MV) Brochure_240717_081238.pdf` |

Rules:
- Do **not** rename, convert, duplicate, or alter the PDFs.
- Use the exact on-disk filename with its real capitalization, spaces, and parentheses.
- These links must stay **relative** so they work from `file://`.
- Do not create separate specification HTML pages — the PDFs open directly.

## Images / Assets

All images live in `assets/images/`. Actual on-disk files (exact names and extensions — extensions are **not** mixed; everything is `.jpg`/`.jpeg` and there are **no** `.webp`, `.avif`, or `.svg` image files):

- `logo-kia.jpg` — site logo (header + footer).
- `hero-car.jpg` — hero visual (`index.html` only).
- `car-sonet.jpeg` — product card + best-seller card + promo card.
- `car-seltos.jpeg` — product card + best-seller card.
- `car-carens.jpeg` — product card + promo card.
- `car-carnival.jpeg` — product card + promo card.
- `car-ev-6.jpeg` — product card + best-seller card.
- `car-ev-9.jpeg` — product card.
- `profile-comp.jpeg` — about page image (`about.html` only).

Rules:
- Reference each file with its **exact on-disk extension** (`.jpeg` vs `.jpg` matters).
- Do **not** assume an asset exists; verify the path resolves before referencing it. Inline SVGs in the markup are literal SVG markup (icons), **not** files.
- No `car-sportage` asset exists — KIA Sportage is intentionally absent from the line-up (model list is Sonet, Seltos, Carens, Carnival, EV6, EV9).

## Design System

All design tokens are CSS custom properties in `:root` at the top of `css/style.css`. Reuse them instead of hardcoding values.

- **Brand colors:** `--brand: #05141f` (near-black navy), `--brand-2: #0e2233`, `--red: #bb162b`, `--red-d: #93101f`, `--wa: #1da851`, `--wa-d: #158c41`.
- **Neutrals:** `--paper: #ffffff`, `--mist: #f4f6f9`, `--line: #e4e9f0`, `--text: #22303e`, `--muted: #64748b`.
- **Radius:** `--radius: 16px`.
- **Shadows:** `--shadow-sm: 0 2px 10px rgba(5,20,31,.07)`, `--shadow-md: 0 16px 38px rgba(5,20,31,.14)`.
- **Typography:** body uses `"Segoe UI", system-ui, -apple-system, "Helvetica Neue", Arial, sans-serif`; headings use the same stack with heavy weights (700–900). Accent text in the dark hero/best sections uses `#ff6b81`; promo "sold" uses `#ffb020`.

### Buttons
Base `.btn` (inline-flex, padding `13px 26px`, radius `12px`, 700 weight, 15px, hover lift). Variants:
- `.btn-red` (red bg), `.btn-wa` (green bg), `.btn-ghost` (transparent, white border), `.btn-outline` (brand border), `.btn-white` (white bg, dark-red text).
- Sizes: `.btn-sm` (10px 18px), `.btn-lg` (17px 36px), `.btn-block` (width 100%).
- Buttons carrying a WhatsApp CTA are **links** (`<a>`), not `<button>`.

### Cards
- `.card` — white, 1px `--line` border, `--radius`, flex column, hover lift + `--shadow-md`. Used with `.card-media` (16:9 image), `.card-body`, `.price`, `.desc`, `.meta`, `.badge` variants.
- `.best-card` — dark featured layout (grid `380px 1fr`), `.best-media`, `.best-body`, `.rank`, `.sold`, `.reason`.
- `.value-card`, `.mini-card`, `.avatar-card`, `.stat` — related white cards.

## Responsive Rules

Desktop-first max-width media queries in `style.css`. Actual breakpoints:

- **`@media (max-width: 980px)`** — hero to single column; `.strip-grid` to 2 cols; `.split`/`.profile-grid`/`.best-card` to single column; `.best-media` gets `aspect-ratio: 16/9`; `.footer-grid` to 2 cols.
- **`@media (max-width: 880px)`** — mobile nav activates: `.burger` shows, `.nav-menu` becomes the dropdown toggled by `#nav-toggle:checked`.
- **`@media (max-width: 640px)`** — smaller section padding, `.container` side-padding 40px, `.strip-grid` to 1 col, hero buttons flex, `.footer-grid` to 1 col, tighter `.cta-inner`.

The `.container` uses `width: min(1160px, calc(100% - 48px))` (40px gutter at 640px). Design bottom-up from desktop, collapsing down at these breakpoints.

## Styling Rules

- All pages share the **single** stylesheet `css/style.css` (linked in every `<head>`). Do not create additional stylesheets unless strictly necessary.
- Keep using existing utility/component classes rather than inventing new ones. If a new component is genuinely needed, add its CSS to `style.css` using the existing tokens and naming conventions (kebab-case class names, `.component` / `.component-element` pattern).
- Content sections are centered via `.container`; page sections use `.section`, `.section-mist` (light bg), `section[id]` gets `scroll-margin-top: 90px` for anchor offset.
- Visual changes affect every page and every use of a class — review for cross-page impact before shipping.

## Content / Copy Rules

- All copy is **Indonesian** (`lang="id"`). Maintain Indonesian for any new text.
- **Prices** are the lowest variant only, formatted:
  - Under Rp 1 miliar: `Rp 263 Jt`, `Rp 359 Jt`, `Rp 269 Jt`.
  - Over Rp 1 miliar: `Rp 1.039 M`, `Rp 1.349 M`, `Rp 1.985 M` (uses `M` for miliar).
- **CTA labels** are short Indonesian phrases: "Chat WhatsApp", "Hubungi Sales", "Tanya Sales", "Tanya Promo", "Lihat Spesifikasi", "Lihat Produk KIA".
- Section headings, eyebrow microcopy, and descriptive paragraphs follow the existing tone (professional, customer-focused, transparent pricing).
- HTML entities used for punctuation (`&amp;`, `&mdash;`, `&ndash;`, `&ldquo;`, `&rdquo;`, `&#9733;`).

## Coding Constraints

- **Plain HTML + CSS only.** No JavaScript — do not introduce `<script>` tags, event handlers, or JS frameworks.
- No front-end framework, no package manager, no build step, no tooling.
- All links and asset references must be **relative paths** — no absolute filesystem paths (e.g. `D:/...`), no `http://`/`https://` for local assets, no `file:///` absolute refs. The site must work when opened directly via `file://`.
- WhatsApp CTAs intentionally use external `https://wa.me/...` URLs and are allowed as the sole exception.

## Verification

There are **no** lint/test/build commands. All verification is manual in a browser.

Use `.vscode/launch.json` (opens `index.html` in Chrome), or open each HTML file directly, and verify:

1. All three pages (`index.html`, `about.html`, `profile.html`) load without broken paths (no console 404s / broken images).
2. Top navigation links work and the correct `.nav-link` is `active` on each page.
3. Mobile burger menu opens/closes at ≤ 880px without JS.
4. Every image path resolves (watch for `.jpeg` vs `.jpg` extension errors).
5. All WhatsApp CTAs point to `wa.me/6285353297856` with the intended pre-filled message and open in a new tab.
6. Each "Lihat Spesifikasi" button opens the correct brochure PDF in a new tab (file names with spaces/parentheses must work).
7. Responsive layout holds at desktop, 980px, 880px, and 640px.
8. Changes to shared header/nav/footer/CTA markup are consistent across all three pages.
9. No `<script>` tags were added.

## Known / Historical Notes

- The previous docs claimed `.webp`/`.avif`/`.svg` image files existed under `assets/images/` — this is **incorrect**. All image assets are `.jpg`/`.jpeg` as listed above. Treat the filesystem as the source of truth.
- KIA Sportage was intentionally removed from the line-up; EV6/EV9 replaced it. Do not add Sportage assets/links.
