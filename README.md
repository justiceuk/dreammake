# Dreammake

Website for Dreammake at Wash Common Farm, Berkshire.
One table. One maker. One day.

Live at **https://dreammake.co.uk** — served by GitHub Pages from this
repository's root.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The site. Replaced wholesale on each design update — never hand-edited. |
| `workshops.json` | Dates, prices, availability and Stripe booking links. **This is the file you edit.** |
| `map.html` | The map on the Visiting page (Leaflet + OpenStreetMap). |
| `assets/web/` | Photographs. |
| `support.js`, `image-slot.js` | Runtime the page needs. Leave alone. |
| `favicon.svg` | Tab icon. |
| `robots.txt`, `sitemap.xml` | For search engines. |
| `CNAME` | Binds the site to dreammake.co.uk. |
| `EDITING.md` | How to change a date, a price, or mark a day sold out. |
| `STRIPE.md` | How to set up a Payment Link for each workshop. |

## Editing

**Dates, prices, sold-out, booking links** — edit `workshops.json`. See `EDITING.md`.

**The map pin** — `map.html`, the line beginning `var FARM =`. Two numbers,
latitude then longitude.

**Anything else** (copy, photographs, layout, a new workshop) lives in the
design project. Ask for the change and it arrives as a replacement `index.html`.

## DNS

Apex `dreammake.co.uk` — four A records:

    185.199.108.153
    185.199.109.153
    185.199.110.153
    185.199.111.153

Subdomain `www` — one CNAME record: `justiceuk.github.io`

Pages settings: Settings → Pages → `main` / root, custom domain
`dreammake.co.uk`, **Enforce HTTPS** ticked.
