# byte.market — Dev Gear Catalog

Single-file e-commerce product catalog built as a Web Development Capstone Project. No framework, no build step — plain HTML/CSS/JS, everything inlined in `index.html`.

## Features

- Modular frontend — data layer, router, and views separated inside one file
- Client-side routing (hash-based, no server config needed):
  - `#/` — home
  - `#/products` — full catalog with category filters
  - `#/product/:id` — product detail page
  - `#/cart` — cart with qty controls and total
- Optimized assets:
  - `loading="lazy"` on every product image
  - `width`/`height` set on images to prevent layout shift
  - No external JS libraries — zero framework payload
- Responsive layout, keyboard-focus visible, respects `prefers-reduced-motion`

## Run locally

No install needed. Either:

```bash
# Option 1: just open it
open index.html          # macOS
xdg-open index.html      # Linux

# Option 2: serve it (recommended, avoids file:// quirks)
npx serve .
```

## Project structure

```
index.html   → everything: markup, <style>, <script>, mock product data
README.md    → this file
```

## Data

Products are in the `PRODUCTS` array inside `<script>`. To connect a real backend later, replace that array with a `fetch()` call:

```js
const PRODUCTS = await fetch('/api/products').then(r => r.json());
```

## Before deploying — minify (optional)

Run on your local machine (needs internet):

```bash
npx html-minifier-terser index.html -o index.min.html \
  --collapse-whitespace --minify-css true --minify-js true
mv index.min.html index.html
```

## Deploy

**Netlify (drag & drop):**
1. Go to https://app.netlify.com/drop
2. Drag `index.html` in
3. Get live URL instantly

**Vercel:**
```bash
npm i -g vercel
vercel --prod
```

**Render:**
1. Push this repo to GitHub
2. New → Static Site → connect repo
3. Build command: empty, Publish directory: `.`

## Notes

- Cart state is in-memory (JS variable) — resets on page refresh. Swap to `localStorage` in `cart = {}` section if you want it to persist across sessions on your live deployment.
- Product images are placeholder (`picsum.photos`) — swap `img` URLs in `PRODUCTS` with your own optimized (WebP, compressed) images before going live.
