# Frutteria Bigone — todo

Things not done yet (or deliberately left as they are). The site lives in `docs/` (GitHub Pages: branch `main`, folder `/docs`).

## Content to supply
- [x] **Intro video**: now a YouTube embed (privacy mode, loaded only when the button is pressed; video id `UL_gEU1mOwU`, set in the script at the bottom of `docs/index.html`). The local mp4 files and poster were deleted.
- [x] **New photos of staff and pets** (Miele, Moretta, Fortuna, Arya added; originals in `assets/team-originals/`).
- [x] **Hero image**: now the drone photos (front by default, round-arrow buttons flip the photo to the back; `docs/img/house_front_*.webp` / `house_back_*.webp` at 1280, 1920 and 2560 px wide (the browser picks by screen size), full-size originals in `assets/house-originals/`). To go back to the cherry photo, change `class="hero"` to `class="hero cherry"` in `docs/index.html` (one word; the flip photos and arrows hide themselves). Still open: the house sits behind the title/buttons, so consider moving the text if the photos should show more.
- [x] **Icons**, all made from the 2410 px logo in `assets/`: every one shows the whole logo, on white (strokes slightly thickened below 100 px so they stay visible): `docs/favicon.ico`, `docs/img/favicon.png`, `apple-touch-icon.png`, and `icon-192.png` / `icon-512.png` (listed in `docs/site.webmanifest`).

- [x] **`Stato` tab in the sheet** (A1 `Modalità`, A2 `aperto` or `su richiesta`).
- [ ] Paste the updated `guida-foglio.tsv` (it explains `Stato`) into the sheet's `Guida` tab.

## Contacts
- [ ] **WhatsApp Business link** (`https://wa.me/<number>`) and/or a **form that hides the email** (Formspree / Web3Forms). For now the only contact is the Instagram DM (`https://ig.me/m/_frutteria_bigone`).

## Decisions pending
- [x] **Map and cookie consent**: solved. The map is now a static picture (`docs/img/mappa.jpg`, a capture of the Google embed with its logo and attribution, cropped so the rating card is not shown: Google draws "4.9 ★" with a single star, which looked like a one-star review) that links to Google Maps, so no Google cookies are set. The uncropped capture is in `assets/map-original/`. Recapture only if the area changes.
- [x] **Public URL**: `https://frutteriabigone.it/`, written in `docs/index.html` (also inside the JSON-LD block), `docs/novita/index.html`, `docs/sitemap.xml`, `docs/robots.txt` and `docs/CNAME`.
- [x] **Domain DNS (Aruba)**: delete the `@` A record `62.149.128.40`, keep the four `185.199.108-111.153` records and the `www` CNAME. Then Settings → Pages → Enforce HTTPS.

## After deploying
- [x] Settings → Pages → Deploy from branch → `main` / `/docs`.
- [x] Put `…/novita/` as the only link in the Instagram bio.
- [x] Check on real phones (iPhone Safari, Android Chrome) and run Lighthouse.
- [x] Share the link in WhatsApp/Instagram once to check the preview image (`docs/img/og.jpg`).
- [x] Add the site to Google Search Console and submit `https://frutteriabigone.it/sitemap.xml`.
- [x] Google Business Profile (the Maps listing): set the website to `https://frutteriabigone.it`, hours 8–20 (update it during on-request periods), and add recent photos.
- [x] Test the home page in Google's Rich Results Test (structured data). If the address, hours or social links change, update the JSON-LD block in `docs/index.html` too.

## Known and accepted (check after each sheet edit)
The site reads the Google Sheet directly, so after editing it, reload the site and check the change.
- Tabs: `Frutta`, `Orto`, `Lavorati` (jams, preserves and other things you make), `Blog`. All three lists use the columns `name | Inizio | Fine | Emoji`. In `Lavorati`, leaving Inizio and Fine empty means all year. Lavorati never appear in the hero line.
- Row 1 of each tab is always treated as the header; a fruit typed in row 1 is lost.
- A misspelled tab name makes Google return the first tab (wrong data, no error). Tabs: `Frutta`, `Orto`, `Lavorati`, `Stato`, `Blog`.
- Months must be numbers 1–12; a row with a bad month is skipped.
- Blog: `Data` is only display text; `Dal` / `Al` decide when a post shows. Writing the year (`dd/mm/yyyy`) is best. Without a year it means this year, so a post that crosses New Year (e.g. 20/12 → 5/1) needs the years written, or it may hide too early. Details in `README.md`.
- The sheet is read through Google's `gviz` address, which is unofficial. If it ever stops working, switch to File → Share → "Publish to web" (CSV link).
- Edits can take a few minutes to appear (Google cache, GitHub Pages cache ~10 min).
- Without JavaScript the fruit list and news are empty (ignored on purpose).

## Possible later
- Photos for blog posts; the old Christmas catalogues are plain text.
- Unused photos from the old site are kept in `assets/site-unused/` (cherry, pear, plum, small-fruit, vegetable and herb photos) in case they are useful again.
- Photos that Wix refused to download (Christmas catalogue, kaki, kiwi, Aperincampo) would need to be re-supplied.
