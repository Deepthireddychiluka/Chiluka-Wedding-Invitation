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
- **Background music:** add a song at `assets/audio/music.mp3` and set `musicSrc: "assets/audio/music.mp3"`. If you leave it empty, a soft built-in melody plays instead.
- **Link preview image** (WhatsApp, etc.): the `og:image` meta tag uses an absolute GitHub Pages URL. Update it if the repo or username changes.

## Preview locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
