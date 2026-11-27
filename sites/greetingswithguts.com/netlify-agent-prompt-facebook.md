# Netlify Agent prompt: add Facebook

Paste everything between the lines into Netlify → greetingswithguts → Agent runs → New run, then Publish.

---

Add the Greetings with Guts Facebook page to the site, alongside the existing Instagram and YouTube links. Change nothing else.

Facebook URL: https://www.facebook.com/share/1E3idzuncP/
First open that URL (follow redirects) and, if it resolves to a permanent page address (facebook.com/<pagename> or facebook.com/profile.php?id=…), use that resolved address everywhere instead, with all tracking parameters (mibextid, etc.) removed. If it cannot be resolved, use the share URL above exactly as written.

1. Footer social row (every page, main site and After Dark): add a Facebook link after YouTube, inline SVG Facebook glyph, text "Facebook", same styling, 44px tap target, new tab, rel="noopener me", aria-label "Greetings with Guts on Facebook". The single "Follow us" label still covers all three.
2. About and FAQ pages: under the YouTube line add "Facebook: Greetings with Guts" linked to the URL.
3. Every Organization JSON-LD sameAs array: add the Facebook URL (keep Instagram and YouTube). JSON must stay valid.
4. llms.txt and the order email footers (netlify/functions/lib/mail.mjs, HTML and plain text): add Facebook next to YouTube.

In the run summary, state the final Facebook URL used and list changed files.
---
