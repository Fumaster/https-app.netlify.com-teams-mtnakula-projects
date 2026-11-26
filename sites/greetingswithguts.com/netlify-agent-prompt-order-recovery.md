# Netlify Agent prompt: order emails + "Find my order"

Paste everything between the lines into Netlify → greetingswithguts → Agent runs → New run.

---

Buyers who close the thank-you page lose their download link: it lives only in sessionStorage and nothing is emailed. Fix this so every buyer can always get their cards back. Do not change how payment, pricing, coupons or the signed download link work. Reuse the existing helpers (`orderResult()`, `downloadUrl()`, the orders table) instead of duplicating them.

## Settings (env vars, functions scope)
- `MAIL_FROM` = `Greetings with Guts <orders@greetingswithguts.com>` (already set)
- `MAIL_REPLY_TO` = `hello@greetingswithguts.com` (already set)
- `RESEND_API_KEY` (secret). The owner will add it after this run. Until it exists, skip sending quietly: log "email not configured" and carry on. Never fail an order because an email could not be sent.

Send email with a plain `fetch` POST to `https://api.resend.com/emails` (`Authorization: Bearer ${RESEND_API_KEY}`), no SDK. Never log email addresses in full (mask as `m***@domain.com`) and never log download links.

## 1. Email the cards after every completed order
- After a successful PayPal capture and after a successful free (coupon) order, send one email to the buyer: the PayPal payer email for paid orders; for free orders, add an optional "Email for your receipt" field next to the coupon box and use it if given.
- Store the buyer email on the order row if it isn't stored already.
- Subject: `Your card from Greetings with Guts: <card title>`
- Body (simple HTML + plain-text version, site colours, no images required): thank you, card title, a big "Download your card" button with the signed link, "The link works for 14 days. Lost it? Get a new one any time at greetingswithguts.com/orders", order number, and hello@greetingswithguts.com for help.
- Thank-you screen: add "We've also emailed this link to <masked email>." when an email was sent.

## 2. "Find my order" page at /orders/
- A simple page in the site style with one field: "Email address you paid with" and a button "Email me my cards".
- `POST /api/orders/resend` body `{email}`:
  - Find completed orders for that email (case-insensitive) from the last 12 months.
  - For each, create a fresh signed link with the existing `downloadUrl()` (same 14-day expiry, same per-order download limit) and send ONE email listing every card with its own download button.
  - Always reply with the same message whether or not orders exist: "If we have orders for that address, we've just emailed your download links. Check your spam folder too." Never reveal whether an email has bought anything.
  - Rate limit: at most 3 requests per email address and 10 per IP per hour, stored in the existing database (not Blobs). Over the limit, show the same message without sending.
- Link to /orders/ from: the footer ("Find my order"), the FAQ page ("I lost my download link"), and the thank-you screen.
- Add /orders/ to the sitemap, and add `noindex` only if the page is thin; it should be indexable as a help page.

## 3. Put the link in the PayPal receipt
- In `/api/paypal/order`, set `purchase_units[0].description` to `Digital card: <title>. Get your files any time at greetingswithguts.com/orders` (truncate the title so the whole string is at most 127 characters). PayPal shows this on the buyer's receipt.
- Do not change the amount, currency or anything else in the order.

## 4. Remember the order on the same device
- On the checkout page, switch the saved result from sessionStorage to localStorage with a stored timestamp, and ignore saved results older than 14 days, so a buyer who comes back to the same card's checkout still sees the download button.

## Done means
- A paid order and a free order each send one email (once `RESEND_API_KEY` exists) with a working download button.
- Without `RESEND_API_KEY`, checkout still works exactly as before and the thank-you screen does not claim an email was sent.
- /orders/ always shows the same message, emails all past orders for a known address, and sends nothing for an unknown one.
- The PayPal receipt shows the /orders link.
- No email address in full, download link, API key or coupon code appears in logs, responses or client JS beyond the buyer's own thank-you screen.
- In the run summary: list changed files, how buyer emails are stored, and how the rate limit works.
---
