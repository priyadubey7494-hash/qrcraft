# QRcraft — Free QR Code Generator

A clean, fast, privacy-first QR code generator. Works entirely in your browser — no server, no sign-up, no ads.

## Features

- **5 QR types:** URL, plain text, Wi-Fi, vCard contact, Email
- **Custom colours:** any foreground + background colour
- **3 export formats:** PNG download, SVG download, Copy to clipboard
- **4 size options:** 200 → 600px
- **100% client-side:** your data never leaves your browser

## Live Demo

🔗 [Deployed on Vercel](#) ← replace with your Vercel URL after deploy

## Deploy in 60 seconds

### Option A — Vercel (recommended)

1. Fork this repo on GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project** → import your fork
3. Click **Deploy** — done. No config needed.

### Option B — Netlify

1. Drag the project folder onto [netlify.com/drop](https://app.netlify.com/drop)
2. Done.

### Option C — GitHub Pages

1. Push to a GitHub repo
2. Settings → Pages → Source: `main` branch, `/ (root)`
3. Your site is live at `https://yourusername.github.io/qr-generator`

## Local development

No build step needed — it's a single HTML file.

```bash
# Just open it
open index.html

# Or serve with Python
python3 -m http.server 3000
```

## Tech stack

- Vanilla HTML/CSS/JS — zero dependencies, zero build tools
- [QRCode.js](https://github.com/davidshimjs/qrcodejs) via CDN for QR generation
- [Space Grotesk + Space Mono](https://fonts.google.com) from Google Fonts

## License

MIT — use it however you like.
