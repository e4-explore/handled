# Onhand concept templates

Every concept is one self-contained folder (`<slug>/index.html` + `<slug>/images/`). Nothing is shared at
runtime between folders, so each client's site can be handed over on its own. "Template" here means the
reference folder to copy when starting the next business in that industry.

This file is documentation only. It's excluded from the deploy in `.vercelignore`.

## Industry → reference folder

| Industry | Reference | Use it for |
| --- | --- | --- |
| Restaurant, upscale / wine | `upcellar/` | Wine bars, steakhouses, supper clubs. Hash-routed pages (home, menu, reservations, events, about), menu tabs from a `MENU` data object, OpenTable links, review carousel, event inquiry + newsletter forms, photo strips with lightbox. |
| Restaurant, wine bar / bistro | `vino-villa/` | Same structure as `upcellar/`, warmer palette, adds a lazy video tour section and a press/feature block. |
| Restaurant, casual | `lolas-table/` | Casual, colourful restaurants. |
| Home services (painting, pressure washing, fencing, cleaning, landscaping…) | `small-town-painters/` | Single long page: hero, why-us, services with photos/videos, **instant quote builder**, how it works, gallery with lightbox, about, referral/careers, mobile dock (Call / Text / Estimate). |

## Home-services template (`small-town-painters/`)

What's reusable:
- **Quote builder**: one shared component. The `.qb` CSS block and the `<script id="quote-builder">` block are
  copied unchanged between home-services concepts. All business-specific behaviour lives in `QUOTE_CONFIG`:
  - `types[]`: project types (step 1 cards), each with `controls[]` of kind `counter`, `choice`, `toggles` or
    `number` (e.g. square feet), plus a `summary(state)` line.
  - `rates`: **sample** rates, clearly labelled in the UI by `sampleNote`. Never present them as the client's prices.
  - `price(state, rates)`: returns line items `[{label, amount}]`; the builder shows a low–high range (`range`,
    `roundTo`), a sticky running total on phones, then a contact step (concept demo, sends nothing) and a confirmation.
- `SITE` object: phone, email and social/form links are set once and wired to every `.tel`, `.sms`, `.mail`, `.ig`,
  `.fb`, `.review`, `.referral`, `.apply` link.
- Photo + video viewer (`dialog.lb`): gallery images and any `[data-video]` button.

Swap per business:
1. `SITE` and `QUOTE_CONFIG` (types, controls, sample rates, price function, copy strings).
2. `--accent` (keep ≥4.5:1 with white text) and `images/` (logo, favicon, photos, optional short videos).
3. Section copy in `<main>`: services, why-us, gallery captions, about. Use only the business's real content;
   drop a section rather than invent it (no fake reviews).
4. `<title>`, meta description, footer note (mention that estimator prices are samples).

## Rules for every concept
- `noindex` meta on the page **and** a `noindex, nofollow` header entry for the folder in `vercel.json`
  (the site is indexable by default). Never list concept folders in `robots.txt` or `sitemap.xml`.
- Ribbon: "Buy as is for $495 · Want changes? Request a quote".
- Footer says it's an unofficial concept, not affiliated with the business.
- Only real content. Sample figures (like quote rates) are labelled as samples.
- Mobile-first; check at 320px and 390px for horizontal overflow before pushing.

## Changelog
- Small Town Painters: created the home-services template and the shared quote builder (ported from the Claude Design canvas).
- Above the Cut Restoration: second home-services concept (roofing); reuses the shared quote builder unchanged, only `QUOTE_CONFIG` differs.
