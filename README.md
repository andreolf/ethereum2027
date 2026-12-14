# ethereum2027.com

Static one-page site for Ethereum 2027 (Mon 4 Jan 2027, 14:00 UTC, live on X). No build step.

## Edit

Everything that changes lives in the `CONFIG`, `SPEAKERS` and `TOPICS` blocks at the bottom of `index.html`.

- `CONFIG.lumaUrl`: paste the Luma event URL. Until it is set, Register buttons scroll to the Register section.
- `CONFIG.streamUrl`: swap for the X broadcast link once it is scheduled.
- `CONFIG.francescoEmail`: optional, shows in the contact card.
- Speaker photos go in `images/` with the file names listed in `SPEAKERS` (square, 800px or larger). Missing photos show initials.

## Files

- `index.html`: the site
- `og.png`: share image for X and link previews (1200x630)
- `luma-cover.png`: Luma cover (1080x1080)
- `LUMA.md`: Luma event copy and settings
- `favicon.svg`

## Deploy

Any static host works (Vercel, Netlify, Cloudflare Pages, GitHub Pages). Point it at the repo root.
