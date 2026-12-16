# Kailash Sacred Walks Foundation — website

Static site, no build step, no server code, no host lock-in.

## Files
One page per menu item, each a fully self-contained HTML file (its own copy of the header, nav, footer and `<style>` block — no shared partials, no build step):
- `index.html` — Home
- `seva.html` — Seva
- `annadanam.html` — Annadanam
- `yatra.html` — Kailash Yatra
- `yatra-2027.html` — Yatra 2027 (itinerary tabs + registration form)
- `projects.html` — Our projects
- `videos.html` — Videos
- `newsletter.html` — Newsletter
- `donate.html` — Donate
- `images/logo.png` — hero logo (transparent background)
- `images/logo-small.png` — header logo

Because each page carries its own copy of the header/nav/footer/CSS, a change to any of those (e.g. adding a menu item, tweaking a colour) has to be made in all nine files.

## Hosting
Upload the folder to any static host (cPanel public_html, Netlify, GitHub Pages, Cloudflare Pages). Keep all the `.html` files and `images/` together, in the same folder. No build command, no server-side code, nothing host-specific — this is deliberate, so the site can move between hosts without touching the registration forms.

## Registration emails
Both the Kailash Yatra (`yatra.html`) and Yatra 2027 (`yatra-2027.html`) registration forms POST directly from the browser to [Web3Forms](https://web3forms.com), which delivers the submission to `kailashsacredwalk@gmail.com` and shows "Thank you for registering! We will get in touch with you soon." on success. There is no backend of any kind involved — Web3Forms' API is designed to be called straight from client-side JS, which is exactly what makes this work on any static host.

The real access key (from the `kailashsacredwalk@gmail.com` Web3Forms signup) is already wired into `WEB3FORMS_ACCESS_KEY` in both files — nothing further to configure. Both forms include a hidden `botcheck` honeypot field to filter out simple spam bots.

If the key is ever misused, regenerate it at web3forms.com and paste the new value into `WEB3FORMS_ACCESS_KEY` in both `yatra.html` and `yatra-2027.html` — that's the only place it lives.

## Before going live
1. Donate page (`donate.html`) — replace the "to be added" placeholders (bank/UPI/PayPal, email, WhatsApp) if anything there is still a placeholder.
2. Photo slots — the dashed grey boxes in `.gallery` divs on Annadanam, Yatra and Projects pages; replace each `<div>` with an `<img>`.
3. Newsletter issues — each `<article class="issue" id="issue-YYYY-MM">` in `newsletter.html`; copy the block to add an issue. Share/Copy buttons work from the id.
4. External dependencies: Google Fonts (Cormorant Garamond, Source Sans 3, Noto Serif Tamil, Noto Serif Devanagari), YouTube embeds, and the Web3Forms API (registration emails).
