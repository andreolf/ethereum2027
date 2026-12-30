# Ethereum 2027

A free online conference on where Ethereum goes next. Monday 4 January 2027, 8:55 AM ET (13:55 UTC, 7:25 PM IST), live on X.

Organised by Marilyn ([@marilyn100x](https://x.com/marilyn100x)) and Francesco Andreoli ([@francescoswiss](https://x.com/francescoswiss)).

## Links

| What | Link |
|---|---|
| Site | https://www.ethereum2027.com |
| Support page | https://www.ethereum2027.com/support.html |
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
| `assets/` | Ethereum mark, "Live on X" stamp, and sponsor logos. |
| `og.png` | Link preview image (1200x630). |
| `luma-cover.png` | Luma cover (1080x1080). |
| `LUMA.md` | Luma event copy and settings. |

## Editing

Speakers, agenda, FAQ and links live in the constants at the top of the last `<script>` in `index.html`:

- `SPEAKERS`: name, organisation, panels, optional `x` link. The photo is `images/<id>.jpg`.
- `SCHEDULE`: panel titles, descriptions and times.
- `LUMA`: the Luma event URL.

The fund address is in the `FUND` block at the bottom of `support.html`.

## Deploy

Every push to `main` publishes to https://www.ethereum2027.com within about a minute.

The domain's DNS points at GitHub Pages (four `A` records for `@` to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and a `CNAME` for `www` to `andreolf.github.io`). The `CNAME` file in this repo tells GitHub which domain to serve; don't delete it.
