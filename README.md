# Onhand

The Onhand website. The root (`/index.html`) is the Onhand home page, and each
redesign concept lives at its own path, separate from the home page and from each other.

**Live:** https://onhand.design/ (the same project also answers at https://handled-design.vercel.app/,
which concept links already sent to businesses use, so keep it working)

| Path | Page | Live link |
| --- | --- | --- |
| `/` | Onhand home page (`index.html`) | https://onhand.design/ |
| `/lolas-table/` | Lola's Table (unofficial concept for lolastable.com) | https://handled-design.vercel.app/lolas-table/ |
| `/upcellar/` | Up Cellar (unofficial concept, Bargersville IN) | https://handled-design.vercel.app/upcellar/ |
| `/vino-villa/` | Vino Villa (unofficial concept, Greenwood IN) | https://handled-design.vercel.app/vino-villa/ |
| `/smocktown-brewery/` | Smocktown Brewery (unofficial concept, Greenwood IN) | https://onhand.design/smocktown-brewery/ |
| `/small-town-painters/` | Small Town Painters (unofficial concept, Greenwood IN) | https://handled-design.vercel.app/small-town-painters/ |
| `/yokohama/` | Yokohama Japanese Cuisine & Sushi (unofficial concept, Greenwood IN) | https://onhand.design/yokohama/ |
| `/roscoes-tacos/` | Roscoe's Tacos (unofficial concept, Greenwood IN) | https://handled-design.vercel.app/roscoes-tacos/ |
| `/our-table/` | Our Table American Bistro (unofficial concept, Bargersville IN) | https://onhand.design/our-table/ |
| `/above-the-cut-restoration/` | Above the Cut Restoration (unofficial concept, Greenwood IN) | https://onhand.design/above-the-cut-restoration/ |

These are unofficial pitch mockups, not affiliated with the companies or their live sites.

## Add a new redesign

Start from the industry reference folder listed in `TEMPLATES.md`.


1. Pick a URL slug (lowercase, hyphens): e.g. `acme-coffee`.
2. Create a folder with that name at the repo root and put the redesign's `index.html` in it:
   ```
   acme-coffee/
     index.html
     images/...      (optional; reference with relative paths like "images/hero.jpg")
   ```
3. Add `<meta name="robots" content="noindex, nofollow">` to its `<head>`.
4. **Add a noindex header entry for the folder in `vercel.json`** (copy an existing concept line):
   `{ "source": "/acme-coffee(/.*)?", "headers": [{ "key": "X-Robots-Tag", "value": "noindex, nofollow" }] }`.
   The site is indexable by default now, so a concept without this entry could end up on Google.
   Don't add concept folders to `robots.txt` or `sitemap.xml`: both are public and would reveal them.
5. Add a row to the table above.
6. Commit and push to `main`. It goes live at `https://handled-design.vercel.app/acme-coffee/` (and the same path on onhand.design).

Each folder is fully separate: give every redesign its own CSS, JS and assets inside its
folder so changes to one never affect another. Don't link between redesigns, and don't
link to them from the home page.

## How the site is set up

- Static files, no build step. Vercel serves each folder's `index.html` at `/<folder>/`.
- `trailingSlash: true` in `vercel.json` redirects `/lolas-table` to `/lolas-table/`, so
  relative asset paths inside a folder resolve correctly.
- `404.html` is shown for any unknown path; it lists no redesigns.
- Search: only the home page is indexable on `onhand.design`.
  - `robots.txt` allows crawling and points at `sitemap.xml`, which lists only `https://onhand.design/`.
  - `vercel.json` sends `X-Robots-Tag: noindex, nofollow` for each concept folder, `/404.html`, and brand-kit
    files the home page doesn't use. It also sends `noindex` for every request on a `*.vercel.app` host,
    so Google indexes only onhand.design.
  - Each concept page also carries its own robots noindex meta tag.

## Deploy on Vercel

Import the repo in Vercel with the framework preset "Other" and no build command.
The project's Vercel address is `handled-design.vercel.app`; the custom domain `onhand.design` is
connected under Project → Settings → Domains.
