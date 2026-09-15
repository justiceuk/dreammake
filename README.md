# Dreammake

Website for Dreammake at Wash Common Farm, Berkshire.
One table. One maker. One day.

## Hosting

Served by GitHub Pages from the repository root.
`index.html` is a single self-contained file — all styles,
fonts and images are inlined, no build step and no dependencies.

`CNAME` binds the site to **dreammake.co.uk**.
`.nojekyll` stops GitHub reprocessing the file.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site, self-contained. Replaced wholesale on each design update — never hand-edited. |
| `workshops.json` | Dates, prices, availability and Stripe booking links. **This is the file you edit.** |
| `EDITING.md` | How to change a date, a price, or mark a day sold out. |
| `STRIPE.md` | How to set up a Payment Link for each workshop. |
| `CNAME` | Binds the site to dreammake.co.uk. |

## DNS (at your domain registrar)

Apex `dreammake.co.uk` — four A records:

    185.199.108.153
    185.199.109.153
    185.199.110.153
    185.199.111.153

Subdomain `www` — one CNAME record:

    <username>.github.io

Then in the repo: Settings -> Pages -> Custom domain -> dreammake.co.uk,
and tick **Enforce HTTPS** once the certificate is issued (can take an hour).

## Editing

**Dates, prices, sold-out, booking links** — edit `workshops.json`. See `EDITING.md`.

**Anything else** (copy, photographs, layout, a brand-new workshop) lives in the
design project. Ask for the change and it arrives as a replacement `index.html`.
Do not hand-edit `index.html` — it is a compiled file and edits to it are lost
on the next export.
