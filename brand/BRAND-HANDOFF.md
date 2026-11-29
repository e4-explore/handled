# Rebrand the homepage to Onhand

Paste this file into the coding chat along with the homepage code, and put this whole folder in the repo (for example at `/brand`). The task: rebrand the existing homepage from **Handled** to **Onhand**. Change the brand only. Keep the page structure, sections, pricing, copy, checkout logic and behavior as they are unless something below says otherwise.

## 1. The brand in one paragraph
Onhand gives small businesses websites, design and creative work on a monthly subscription. The tagline is **"Always on hand. Always growing."** The logo is the lowercase wordmark "onhand". Its o is an organic ring with an orange-and-leaf shape cut out of it, and the a and d have matching fruit-shaped bowls. The look is warm and hand-made but tidy: cream pages, deep forest green type, and tangerine as the one bright spark.

## 2. Name and copy changes
- Replace every "Handled" (and "Handle Studios") with **Onhand**: visible text, `<title>`, meta description, Open Graph and Twitter tags, alt text, aria-labels, JSON-LD, and footer copyright.
- In sentences write **Onhand** (capital O). The logo itself is always lowercase and is an image, never live text.
- The tagline "Always on hand. Always growing." can be the hero eyebrow or the line under the hero headline. Don't rewrite the existing headlines unless they say "Handled".
- Domain: **onhand.design** (site at `https://onhand.design`). Contact email: **hello@onhand.design**. Put it in one constant, `const CONTACT_EMAIL = 'hello@onhand.design'`, and point every mailto link at it. Replace any old handled.co or handled.design addresses and links.
- Leave all prices and plan names exactly as they are.

## 3. Logo files (in `assets/`)
| Use | File |
|---|---|
| Nav and footer on cream or white | `assets/logo/onhand-logo-forest.svg` |
| Nav and footer on forest | `assets/logo/onhand-logo-cream.svg` |
| Icon only (small spaces, loaders, avatars) | `assets/icon/onhand-icon-forest.svg` / `-cream.svg` |
| App or touch icon | `assets/icon/onhand-app-icon.svg` (1024px PNG also included) |
| Favicon set | `assets/favicon/` (`favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`) |
| Social share image | `assets/social/og-image.png` (1200×630) |

The SVGs are single-color, traced vector outlines. Inline them or use `<img>`. When using `<img>`, set `alt="Onhand"` on the wordmark and `alt=""` on decorative icons.

Rules:
- Nav wordmark height is 26–32px on desktop and 22–26px on mobile. Never show the wordmark below 96px wide. Never show the icon below 20px.
- Clear space around the logo is at least the height of the o on every side.
- Use only forest on cream or white, cream on forest, or forest on tangerine. Don't recolor, stretch, outline or add shadows, and don't retype the wordmark in a font.

Add to `<head>`:
```html
<link rel="icon" href="/brand/assets/favicon/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/brand/assets/favicon/favicon.ico" sizes="any">
<link rel="apple-touch-icon" href="/brand/assets/favicon/apple-touch-icon.png">
<meta name="theme-color" content="#0F3D2E">
<meta property="og:image" content="/brand/assets/social/og-image.png">
```
Adjust the paths to wherever the folder lives. Make the OG image and canonical URLs absolute on the new domain, for example `https://onhand.design/brand/assets/social/og-image.png`, and add `<link rel="canonical" href="https://onhand.design/">` and `<meta property="og:url" content="https://onhand.design/">`.

## 4. Color: 60 / 30 / 10
| Role | Hex | Where |
|---|---|---|
| **60% Cream** | `#FFF4E3` | Page background. White `#FFFFFF` for cards and inputs |
| **30% Forest** | `#0F3D2E` | All text, nav text, dark bands (one or two per page), footer, feature cards |
| **10% Tangerine** | `#FF7A2F` | Primary buttons, the single most important highlight per screen, selected states |
| Sand | `#F3E6CF` | Quiet alternate section background |
| Forest 2 | `#1D5642` | Cards, borders and dividers on forest |
| Muted text | `#4A6A5E` | Secondary text on cream or white |
| Tangerine for text | `#C2410C` | Use instead of `#FF7A2F` whenever tangerine is *text* on cream or white |
| Leaf | `#3DDC84` | Only in the full-color icon. Not a UI color |

Contrast rules:
- Buttons are tangerine with **forest** text. White on tangerine fails contrast, so never use it.
- Forest on cream and cream on forest are both well above AA.
- Keep tangerine to about 10% of any screen. If a section starts to feel orange, swap tangerine fills for forest.

All of these exist as CSS variables in `tokens.css`. Map the page's existing color variables onto those tokens rather than hard-coding hex values.

## 5. Type
- **Display: Outfit** (600–800) for headings, nav, buttons, prices and big numbers. Use tracking −0.02em and line-height 1.05.
- **Body: Inter** (400–600) for paragraphs, FAQ answers, forms and small print. Use 17px body with line-height 1.55.
- Load both with the Google Fonts link at the top of `tokens.css` and remove the old brand fonts.

## 6. Shapes and details
- The radii are 8px, 14px, 22px and pill. Buttons and chips are pills, cards use 22px, and inputs use 14px.
- One optional brand device is faint concentric rings in forest at 7–16% opacity behind the hero. They echo the o, so use them in one place only.
- Use the icon as a small accent, such as a "status: on hand" pill or a loader, rather than repeating it as decoration.
- Focus states are a 3px tangerine outline.

## 7. Checklist for the coding agent
1. Add `tokens.css` and the font link. Replace old color and font variables with the token variables.
2. Swap the nav and footer logo for the SVGs: forest on light backgrounds, cream on forest. Make the nav logo link to the top of the page.
3. Update the favicons, theme-color, title, meta description and OG/Twitter tags.
4. Replace all "Handled" text. Search case-insensitively for "handled" and "handle studio".
5. Restyle buttons, links, the selected pricing state, the order bar and the checkout dialog to the tokens. Primary actions are tangerine with forest text, and secondary actions are forest with cream text.
6. Re-check contrast on every text and background pair, especially anything that was white text before.
7. Test at 375px, 768px and 1280px. The logo must not wrap or squash, and there should be no horizontal scroll.
8. Don't change pricing numbers, plan logic, checkout behavior or section order.

## 8. Reference
- `reference/onhand-logo-preview.png` shows the logo on cream, forest and tangerine, with the app icon at small sizes.
- `reference/homepage-from-design-chat.html` is the standalone homepage built earlier in the design chat, still branded Handled. If the repo's homepage has moved on since, the repo version wins. Use this only to see the sections.
- `reference/settings.json` holds the exact logo settings from the Leaf tuner, in case the logo ever needs regenerating.
