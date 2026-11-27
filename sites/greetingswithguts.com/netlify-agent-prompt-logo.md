# Netlify Agent prompt: install the final Greetings with Guts logo

Paste everything between the lines into Netlify → greetingswithguts → Agent runs → New run.

---

Install the final, locked-in Greetings with Guts logo across the site. Do not change payment, checkout, functions, pricing, copy, layout or the After Dark range's look, apart from what is listed below.

## Logo files (download into the site)
Base URL: `https://raw.githubusercontent.com/Fumaster/https-app.netlify.com-teams-mtnakula-projects/claude/geo-optimization-netlify-kvpr4w/sites/greetingswithguts.com/logo-2026/`

Download each file below from the base URL into `/images/` (overwrite where the name already exists). Verify each download is a real image (PNG/WebP/ICO), not an HTML error page.

| File | Use |
|---|---|
| `logo-header.webp`, `logo-header.png` | Header logo (transparent background, 164×160, nearly square stacked logo) |
| `logo-footer.webp`, `logo-footer.png` | Footer logo (transparent background, 560px wide) |
| `logo.png` | Full logo, transparent, 1200px (schema / press) |
| `logo-mark.png` | Icon only (winking card), transparent |
| `og.png` | Share image 1200×630 on the page sage #9caf88 (replaces the current `/images/og.png`) |
| `apple-touch-icon.png` | 180×180 (replaces the current one) |
| `favicon.ico`, `favicon-32.png`, `favicon-16.png` | Favicons |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Web app manifest icons |

The logos have **transparent backgrounds** so they sit directly on the page colour (#9caf88). Never put them in a white or coloured box, card, border or shadow.

## 1. Header (every main-site page)
- Replace the text wordmark inside `<a class="brand">` with:
  `<picture><source srcset="/images/logo-header.webp" type="image/webp"><img src="/images/logo-header.png" alt="Greetings with Guts" width="82" height="80" class="brand-logo"></picture>`
  (Use the image's real aspect ratio for width/height so there is no layout shift.) Keep `aria-label` and the link.
- CSS: `.brand-logo { height: 72px; width: auto; display: block; }`, `.bar { min-height: 88px; }`, and on screens ≤600px `.brand-logo { height: 56px; }` with `.bar { min-height: 72px; }`. Update anything that depends on the 76px header height (the mobile `.nav` `inset: 76px …` and `.toolbar { top: 76px }`) to the new heights.
- **After Dark pages (`body.ad`)**: the dark navy lettering disappears on the near-black background, so do not show the full logo there. Show `logo-mark.png` (icon only, 44px tall) followed by the existing text wordmark.

## 2. Footer
- In `.foot-brand`, replace the text wordmark inside `<a class="brand">` with the footer logo (`logo-footer.webp` with PNG fallback, alt "Greetings with Guts", about 240px wide, 200px on phones). After Dark pages: same rule as the header (icon plus text).

## 3. Icons, manifest and sharing
- `<head>` on every page: replace the SVG favicon link with
  `<link rel="icon" href="/images/favicon.ico" sizes="48x48">`, `<link rel="icon" type="image/png" sizes="32x32" href="/images/favicon-32.png">`, `<link rel="icon" type="image/png" sizes="16x16" href="/images/favicon-16.png">`, and keep `<link rel="apple-touch-icon" href="/images/apple-touch-icon.png">`. Delete `/images/favicon.svg` only if nothing else references it. Also copy `favicon.ico` to the site root (`/favicon.ico`).
- `manifest.webmanifest`: icons → `icon-192.png` (192x192), `icon-512.png` (512x512), `icon-maskable-512.png` (512x512, purpose "maskable"); `background_color` and `theme_color` `#9caf88`.
- `og:image` / `twitter:image` keep pointing at `/images/og.png` (now the new logo). Add `?v=2` to those URLs so Facebook, WhatsApp and LinkedIn refetch it.
- Organization JSON-LD (add it on the home page if missing): `"logo": "https://greetingswithguts.com/images/logo.png"`.
- If the order/thank-you emails include a brand header, use `https://greetingswithguts.com/images/logo-header.png` (height 56px) there.

## Done means
- On the live site, the header and footer show the new logo with no box or background behind it. The page sage shows straight through.
- The favicon, home-screen icon and share preview are the new logo.
- After Dark pages still look right (icon plus text, nothing invisible).
- Checkout, PayPal, downloads and Ask Guts are untouched and still work.
- In the run summary: list the changed files and the final header height.
---
