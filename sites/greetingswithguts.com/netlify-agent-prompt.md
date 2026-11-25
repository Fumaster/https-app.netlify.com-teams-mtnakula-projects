# Netlify Agent prompt: coupon box + single-use 100%-off code

Paste everything between the lines into Netlify → greetingswithguts → Agent runs → New run.

---

Add coupon codes to the on-site checkout (/checkout/?card=<slug>). Right now only 100%-off, single-use codes are needed. Keep the existing PayPal flow exactly as it is when no code is used.

## Where the codes live (already set up, do not change)
- Env var `GWG_COUPONS` (secret, functions scope, production context only) holds JSON like:
  `{"CODE":{"percentOff":100,"maxUses":1,"expires":"2026-12-02T23:59:59Z","note":"..."}}`
- Read it only inside functions. Never send the list, any code, or the env var to the browser. Never commit a code to the repo. Never log a code; log its first 8 characters of SHA-256 at most.
- If the var is missing or invalid JSON (for example on deploy previews), every code check returns "That code isn't valid." and checkout still works normally.

## Server (Netlify Functions, next to the existing /api/paypal/* functions)
1. `POST /api/coupon/check` body `{card, code}` → `{valid:true, percentOff:100, price:"0.00"}` or `{valid:false, error:"That code isn't valid."}`.
   - Normalise the code: trim, uppercase. Look it up in `GWG_COUPONS`.
   - Invalid if: not found, expired, `percentOff` is not 100 (other values aren't supported yet), card slug unknown, or card not available to buy (reuse the same availability check `/api/paypal/order` uses), or already redeemed.
   - Use one generic error message for every failure. This check does not use up the code.
2. `POST /api/order/free` body `{card, code}`:
   - Re-run every check from step 1 on the server.
   - Redeem atomically with Netlify Blobs:
     `getStore({ name: "coupon-redemptions-" + context.deploy.context, consistency: "strong" })`
     then `set(sha256(code), JSON.stringify({card, order, at}), { onlyIfNew: true })`.
     If `modified` is false, the code was already used: return the generic error. Pass the same `region` on every call to this store if you set one.
     The store name includes the deploy context so a deploy preview can never use up a production code.
   - Order id: `FREE-` + random 12 characters.
   - Then issue the download exactly the way `/api/paypal/capture` does after a successful payment (same signed link, same 14-day expiry, same response shape: `{ok, order, card, download}`). Factor the shared download-link code into a helper and reuse it. Do not duplicate or weaken it.
   - Never return a download link unless the redemption write succeeded.
3. Do not change `/api/paypal/order` or `/api/paypal/capture` behaviour for normal purchases.

## Checkout page (js/checkout.js, checkout.css, checkout HTML)
- Under the price, add a small "Have a code?" link that reveals a text input + "Apply" button (labelled, keyboard accessible, matches the site style).
- Apply calls `/api/coupon/check`. On success: show the price as ~~US$3.95~~ **Free**, hide the PayPal buttons, show a "Get my card" button and a "Remove code" link.
- "Get my card" calls `/api/order/free`, then uses the existing `showDone(d)` so the confirmation page and download button look exactly like a paid order. Save to sessionStorage the same way.
- Remove code puts the PayPal buttons back.
- Errors go in the existing `#co-msg` status line.

## Done means
- Paid PayPal checkout still works unchanged with no code.
- A wrong or expired code shows "That code isn't valid."
- On production, the code in `GWG_COUPONS` gives the card free once, and a second try (any card, any browser) is refused.
- No code value appears in the repo, in client JS, in responses or in logs.
- Explain in the run summary which files changed and how the download link is generated for free orders.
---
