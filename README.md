# Handled

Hosts standalone website redesign concepts. There is no home page:
each redesign lives at its own path, and the site root returns a 404.

**Live:** https://handled-design.vercel.app/ (custom domain `www.handled.co` not set up yet)

| Path | Redesign | Live link |
| --- | --- | --- |
| `/lolas-table/` | Lola's Table (unofficial concept for lolastable.com) | https://handled-design.vercel.app/lolas-table/ |
| `/upcellar/` | Up Cellar (unofficial concept, Bargersville IN) | https://handled-design.vercel.app/upcellar/ |

These are unofficial pitch mockups, not affiliated with the companies or their live sites.

## Add a new redesign

1. Pick a URL slug (lowercase, hyphens): e.g. `acme-coffee`.
2. Create a folder with that name at the repo root and put the redesign's `index.html` in it:
   ```
   acme-coffee/
     index.html
     images/...      (optional; reference with relative paths like "images/hero.jpg")
   ```
3. Add `<meta name="robots" content="noindex, nofollow">` to its `<head>`.
4. Add a row to the table above.
5. Commit and push to `main`. It goes live at `https://handled-design.vercel.app/acme-coffee/`.

Each folder is fully separate: give every redesign its own CSS, JS and assets inside its
folder so changes to one never affect another. Don't link between redesigns.

## How the site is set up

- Static files, no build step. Vercel serves each folder's `index.html` at `/<folder>/`.
- `trailingSlash: true` in `vercel.json` redirects `/lolas-table` to `/lolas-table/`, so
  relative asset paths inside a folder resolve correctly.
- `404.html` is shown for the root and any unknown path; it lists no redesigns.
- Search indexing is off everywhere: `robots.txt` disallows all, and `vercel.json` sends
  an `X-Robots-Tag: noindex` header on every response.

## Deploy on Vercel

Import the repo in Vercel with the framework preset "Other" and no build command.
The project's Vercel address is `handled-design.vercel.app`. To use the custom domain, add
`handled.co` and `www.handled.co` under Project → Settings → Domains.
