# Ethereum 2027

A free online conference on where Ethereum goes next. Monday 4 January 2027, 9 AM ET (14:00 UTC, 7:30 PM IST), live on X.

Organised by Marilyn ([@marilyn100x](https://x.com/marilyn100x)) and Francesco Andreoli ([@francescoswiss](https://x.com/francescoswiss)).

## Links

| What | Link |
|---|---|
| Site (preview) | https://andreolf.github.io/ethereum2027/ |
| Site (production, once DNS is pointed) | https://www.ethereum2027.com |
| Support page | https://andreolf.github.io/ethereum2027/support.html |
| Register on Luma | https://luma.com/Ethereum2027 |
| Stream | https://x.com/marilyn100x and https://x.com/francescoswiss |
| Fund (Safe, Ethereum mainnet) | [0x5D6c04BDa98323dce8c8e622d2dC1Cb68e34D821](https://etherscan.io/address/0x5D6c04BDa98323dce8c8e622d2dC1Cb68e34D821) |

## What's in the repo

| Path | What it is |
|---|---|
| `index.html` | The event site. One static page, no build step. |
| `support.html` | Mission, what the fund pays for, the fund address, and how we report. |
| `images/` | Speaker photos, named `<speaker id>.jpg`. Host photos go here as `marilyn.jpg` and `francesco-andreoli.jpg`. |
| `social/` | X thumbnails (1600x900): announcement, one per panel, partners. |
| `og.png` | Link preview image (1200x630). |
| `luma-cover.png` | Luma cover (1080x1080). |
| `assets/` | Ethereum mark and "Live on X" stamp as SVG. |
| `LUMA.md` | Luma event copy and settings. |

## Editing

Speakers, agenda, FAQ and links live in the constants at the top of the last `<script>` in `index.html`:

- `SPEAKERS`: name, organisation, panels, optional `x` link. The photo is `images/<id>.jpg`.
- `SCHEDULE`: panel titles, descriptions and times.
- `LUMA`: the Luma event URL.

The fund address is in the `FUND` block at the bottom of `support.html`.

## Deploy

Every push to `main` publishes to GitHub Pages within about a minute.

To serve it on ethereum2027.com, point the domain's DNS at GitHub Pages (four `A` records for `@` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and a `CNAME` for `www` to `andreolf.github.io`), then set `www.ethereum2027.com` as the custom domain under Settings → Pages.
