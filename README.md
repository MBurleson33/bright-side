# Bright Side Home & Business Cleaning

Single-page informational site for Bright Side, an OKC Metro home and business cleaning service.

**A cleaner space. A brighter day.**

## Files

- `index.html` — the whole page (HTML + inline CSS, no build step)
- `logo.png` — Bright Side logo (800px wide)
- `favicon.png` — browser tab / home-screen icon
- `living-room.jpg` — photo band image

## Deploy

Static site — import the repo in Vercel (framework preset: **Other**, no build command) or enable GitHub Pages on `main`.

After the domain is live, update the `og:image` meta tag in `index.html` to the full URL (e.g. `https://yourdomain.com/logo.png`) so link previews show the logo.

## Editing

Brand colors are CSS variables at the top of `index.html`:

| Variable | Value | Use |
| --- | --- | --- |
| `--green` | `#008E66` | Headline, buttons, step numbers |
| `--green-dark` | `#00563E` | Services line, hover |
| `--orange` | `#FC9C58` | "A brighter day." and step 3 |
| `--peach` | `#FFF4EA` | Steps section background |
