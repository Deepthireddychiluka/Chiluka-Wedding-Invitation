# Chiluka Wedding Invitation

Engagement invitation website for **Deepthi & Preetham**, on Saturday, 26 December 2026 at 7:00 PM, KBR Convention, Mansoorabad, Hyderabad.

It is a fully static site: one `index.html` (all CSS and JS inline) plus images in `assets/images/`. There is no build step.

## Host on GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
3. The site will be live at `https://<username>.github.io/Chiluka-Wedding-Invitation/` within a minute or two.

## Editing details
All event data is in the `CONFIG` object near the top of the `<script>` in `index.html`: names, date and time, venue, the map query, and the list of celebrations.

- **Fill in a future event** (Mehendi, Haldi, Pellikuthuru, Wedding…): each one is a card in the "Our Celebrations" carousel. Set its `day`, `time`, `place`, and optionally `dress` (e.g. "Shades of yellow") with a `swatch` colour (e.g. "#f4c430"). Empty date, time and place show "to be announced"; the dress-code line stays hidden until `dress` is filled in. When the event gets its own page (for example `wedding/index.html`), add `link: "wedding/"` and the card shows "View invitation".
- **Link preview image** (WhatsApp, etc.): `assets/images/share-cover.jpg` (1200×630). The `og:image` meta tag uses an absolute GitHub Pages URL, so update it if the repo or username changes. If you replace the image, bump the `?v=` number in the meta tags so apps fetch the new one.

## Design
Opening: a wine-velvet cover on blush ("Tap to open"), with soft-focus roses in front and behind. Then the first page, Save the Date (pull the tassel to unroll the scroll), the celebrations carousel, and the venue. Fonts: Playfair Display, Montserrat and Tiro Telugu, from Google Fonts.

## Photo credits
Floral photographs from [Unsplash](https://unsplash.com/license), free to use under the Unsplash License:
- Red roses (`hero-roses*.jpg`), by Kelly Sikkema: https://unsplash.com/photos/QA3koHXkUM4
- Ranunculus (`ranunculus.jpg`, not used by the current design), by Guillaume Lorain: https://unsplash.com/photos/d7j9Nq8IBdY
- The rose cut-outs in `assets/images/flowers/rose*.webp` are cropped from the red roses photo above.

## Preview locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

Marigold, mango-leaf and rose-petal cut-outs (`assets/images/flowers/`) are cropped from Wikimedia Commons photos. The cut-outs are shared under the same licences:
- Marigolds `mg-y1`: "Tagetes erecta 01" by Lestat (Jan Mehlich), CC BY-SA 3.0
- Marigolds `mg-y2`, `mg-y3`, `mg-o1`, `mg-o2`: "Tagetes erecta 23122014 (3)", "26122014 (2)", "26122014 (1)" and "26122014 (3)" by Joydeep, CC BY-SA 3.0
- Marigold `mg-o3`: "Tagetes erecta Marigold flower at Madhurawada 01" by Adityamadhav83, CC BY-SA 3.0
- Mango leaf: "Mango leaf 3" by Elayabharathi Saravanan, CC BY-SA 4.0
- Rose petals: "Red Rose Petals (4386388455)" by THOR, CC BY 2.0
