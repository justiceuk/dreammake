# Setting up bookings with Stripe

One Payment Link per workshop day. Roughly ten minutes for the first,
two minutes for each after that.

## Before you start

- A Stripe account (stripe.com) with your bank details added
- Your business name set to **Dreammake Ltd** under Settings → Business details
  — this is what appears on the customer's card statement

## Create a Payment Link for one workshop

Stripe Dashboard → **Payment links** → **New**

1. **Product** → Add a new product
   - Name: the workshop title and date, e.g. `Hand-built Pottery — Thu 8 October 2026`
   - Description: one line. This shows at checkout, e.g. `10am – 4pm at Wash Common Farm, Newbury. Tuition, lunch and materials included.`
   - Image: the same photograph used on the workshop page
   - Price: the fee, e.g. `185.00 GBP`, **One-off**
2. **Options → Limit the number of payments**
   - Set to **15**. The link closes itself when the last place sells.
3. **Options → Collect customers' addresses** → Billing address only
4. **Options → Custom fields** → Add a field
   - Label: `Dietary requirements or allergies`
   - Type: Text, **Optional**
   - This is how the dietary question gets asked. Answers appear on the payment
     in your Stripe dashboard and in the export.
5. **Options → Custom fields** → Add a second field
   - Label: `Anything we should know before the day?`
   - Type: Text, Optional
6. **After payment** → Show confirmation page, and write a short message:
   *"Thank you — your place is booked. We'll email you joining instructions and
   directions about a week before. Any questions in the meantime, just reply to
   your receipt."*
7. **Advanced → Terms of service** → paste `https://dreammake.co.uk` (the terms
   page). This ticks the legal box that people agreed to your cancellation policy.
8. Create the link, then **copy the URL** — it looks like
   `https://buy.stripe.com/aEU14n8Kx...`

## Put the link on the site

Open `workshops.json`, find the matching `slug`, and paste the URL into
`bookingUrl`:

    "slug": "pottery",
    "bookingUrl": "https://buy.stripe.com/aEU14n8Kx...",

Commit. The button on that workshop page now goes straight to checkout.

Any day left as `"bookingUrl": ""` shows an email enquiry button instead, so
you can put links in one at a time without anything looking broken.

## Sold out

Stripe stops accepting payments once the place limit is reached, but it won't
update the website. Set that day's `availability` to `"sold"` in
`workshops.json` and the button becomes a waiting-list email.

Worth checking after a busy week.

## Costs

- No monthly fee
- 1.5% + 20p per UK card payment; 2.5% + 20p for non-UK cards
- On a £185 booking that's about £3

## VAT

Dreammake Ltd is not VAT registered, so leave Stripe's Tax settings alone and
state prices as they are. Nothing to add at checkout.

## What this does not do

No automatic reminder emails, no calendar view, no attendee list beyond
Stripe's own export (Payments → Export, which includes the custom field
answers). If you outgrow that, Bookwhen or Cademy slot into the same place on
the page without redesigning anything.
