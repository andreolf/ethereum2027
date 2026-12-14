# ethereum2027.com

Static one-page site for Ethereum 2027 (Mon 4 Jan 2027, 14:00 UTC, live on X). No build step.

## Edit

This is the live ethereum2027.com page with small edits. Data (speakers, agenda, FAQ, links) lives in the constants at the top of the last `<script>` in `index.html`.

- `LUMA`: paste the Luma event URL. Register buttons stay hidden until it is set.
- Speaker photos go in `images/` as `<speaker id>.jpg`, the same files the live site uses.

## Files

- `index.html`: the site
- `og.png`: share image for X and link previews (1200x630)
- `luma-cover.png`: Luma cover (1080x1080)
- `LUMA.md`: Luma event copy and settings
- `favicon.svg`

## Deploy

Any static host works (Vercel, Netlify, Cloudflare Pages, GitHub Pages). Point it at the repo root.
