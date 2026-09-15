# Editing the programme

You do not need to touch the website's HTML to change a date, a price or
whether a day is sold out. All of that lives in one file: **workshops.json**.

## How to edit it

1. Go to the repository on github.com
2. Click **workshops.json**
3. Click the pencil icon (top right) — "Edit this file"
4. Change what you need, keeping the punctuation exactly as it is
5. Scroll down, click **Commit changes**

The live site updates within about a minute.

## What each field does

| Field | What it does |
| --- | --- |
| `slug` | **Do not change.** Ties the entry to its page and photograph. |
| `title` | Workshop name, shown everywhere. |
| `date` | Free text, e.g. `Thu 8 October 2026`. The season a workshop appears under is worked out from this, so keep the month and year in it. |
| `time` | e.g. `10am – 4pm` |
| `tutor` | Tutor's name. |
| `price` | Free text, e.g. `£185 · materials included`. This is display only — the amount actually charged is set in Stripe. |
| `availability` | `open`, `one` or `sold` — see below. |
| `bookingUrl` | The Stripe Payment Link for that day. |
| `hidden` | `true` removes the day from the site entirely. |

## availability

- `open` — "Places available", button reads *Book this workshop*
- `one` — "Only one space left", button reads *Book the last place*
- `sold` — "Sold out — join the waiting list", button becomes an email to
  hello@dreammake.co.uk instead of a checkout

## Two rules that will save you a broken page

1. **Every value stays inside its double quotes.** `"price": "£185"` — not `"price": £185`
2. **Every line ends with a comma except the last one in a block.**

If the site looks wrong after an edit, GitHub keeps every previous version —
open the file's History and revert. Nothing is ever lost.

## Adding a brand-new workshop

Adding an entry here is not enough on its own: a new day also needs a
photograph and its descriptive copy, which live in the design. Ask for a new
one to be added and it will come through as an updated `index.html`.
