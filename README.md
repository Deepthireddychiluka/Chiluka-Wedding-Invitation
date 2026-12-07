# Chiluka Wedding Invitation

Engagement invitation website for **Preetham & Deepthi**, on Saturday, 26 December 2026 at 7:00 PM, KBR Convention, Mansoorabad, Hyderabad.

It is a fully static site: one `index.html` (all CSS and JS inline) plus images in `assets/images/`. There is no build step.

## Host on GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
3. The site will be live at `https://<username>.github.io/Chiluka-Wedding-Invitation/` within a minute or two.

## Editing details
All event data is in the `CONFIG` object near the top of the `<script>` in `index.html`: names, date and time, venue, the map query, and the list of celebrations.

- **Add a future event** (Mehendi, Haldi, Pellikuthuru, Wedding…): fill in its `when` and `where`, and when it has its own page (for example `wedding/index.html`), add `link: "wedding/"`. Its card then shows "View invitation".
- **Link preview image** (WhatsApp, etc.): the `og:image` meta tag uses an absolute GitHub Pages URL. Update it if the repo or username changes.

## Photo credits
Floral photographs from [Unsplash](https://unsplash.com/license), free to use under the Unsplash License:
- Red roses (`hero-roses*.jpg`), by Kelly Sikkema: https://unsplash.com/photos/QA3koHXkUM4
- Ranunculus (`ranunculus.jpg`), by Guillaume Lorain: https://unsplash.com/photos/d7j9Nq8IBdY

## Preview locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

Marigold, mango-leaf and rose-petal cut-outs (`assets/images/flowers/`) are cropped from Wikimedia Commons photos. The cut-outs are shared under the same licences:
- Marigolds `mg-y1`: "Tagetes erecta 01" by Lestat (Jan Mehlich), CC BY-SA 3.0
- Marigolds `mg-y2`, `mg-y3`, `mg-o1`, `mg-o2`: "Tagetes erecta 23122014 (3)", "26122014 (2)", "26122014 (1)" and "26122014 (3)" by Joydeep, CC BY-SA 3.0
- Marigold `mg-o3`: "Tagetes erecta Marigold flower at Madhurawada 01" by Adityamadhav83, CC BY-SA 3.0
- Mango leaf: "Mango leaf 3" by Elayabharathi Saravanan, CC BY-SA 4.0
- Rose petals: "Red Rose Petals (4386388455)" by THOR, CC BY 2.0
