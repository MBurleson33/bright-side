# Bright Side Home & Business Cleaning

Single-page informational site for Bright Side, an OKC Metro home and business cleaning service.

**A cleaner space. A brighter day.**

## Files

- `index.html` — the whole page (HTML + inline CSS, no build step)
- `logo.png` — full-color stacked logo (800px, transparent)
- `favicon.ico`, `favicon.png`, `apple-touch-icon.png` — tab and home-screen icons
- `living-room.jpg` — photo band image
- `brittany.png` — Brittany's profile photo
- `sparkle.svg` — standalone copy of the two-star sparkle accent (inlined in the page)
- `brand/` — other logo versions for later use: `logo-horizontal.png`, `logo-black.png`, `logo-white.png`, `favicon-512.png`

## Deploy

Static site — import the repo in Vercel (framework preset: **Other**, no build command) or enable GitHub Pages on `main`.

After the domain is live, update the `og:image` meta tag in `index.html` to the full URL (e.g. `https://yourdomain.com/logo.png`) so link previews show the logo.

## Editing

Brand colors are CSS variables at the top of `index.html`:

| Variable | Value | Use |
| --- | --- | --- |
| `--teal` | `#048681` | Headline, buttons, step numbers (logo teal) |
| `--teal-dark` | `#035F5B` | Services line, hover |
| `--orange` | `#FC9C58` | "A brighter day." and step 3 |
| `--peach` | `#FFF4EA` | Steps section background |

Logo colors: teal `#048681`, salmon `#F19878`.
