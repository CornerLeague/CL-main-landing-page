# Corner League landing page

A static site. No build step and no dependencies.

- `index.html` holds the whole page: markup, styles and scripts.
- `assets/` holds the images and video clips the page uses.

## Run it locally

Open a terminal in this folder and run:

    python3 -m http.server 8000

Then visit http://localhost:8000

## Deploy

Upload `index.html` and the `assets` folder to any static host
(GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3). Keep the two side by side.

The font (Inter Tight) loads from Google Fonts.

## Links to review before launch

The buttons point at the QA apps: `qa.admin.cornerleague.com` and `qa.media.cornerleague.com`.
Search `index.html` for `qa.` and replace with the production addresses when ready.
