# Running this locally

The site is one static HTML file. No build step, no dependencies, no install.

## VS Code Live Server

1. Open the `tbd-advisory` folder in VS Code — the folder itself, not the file.
2. Right-click `index.html` → **Open with Live Server**.
3. It opens at `http://127.0.0.1:5500/`.

Opening the folder (rather than the file) matters: Live Server treats it as the
web root, so `assets/` resolves and the fonts, icons and social card all load.

## No VS Code? Any of these work

```bash
python3 -m http.server 8000     # then open http://localhost:8000
npx serve .                     # Node
php -S localhost:8000           # PHP
```

## Opening index.html directly

Double-clicking works and most of the page renders — but a local server is
better. Some browsers restrict `fetch` on `file://`, and the market strip needs
it to reach the Worker; on `file://` you may get an empty strip reading
"Indicative · data unavailable". The clocks work either way.

## Editing

Everything is in `index.html`: styles in the `<style>` block near the top,
markup in the middle, behaviour in the `<script>` at the bottom. Save and
Live Server reloads.

Colours are CSS custom properties in `:root` — change `--petrol` and the whole
accent shifts. Section order is just the order of `<section>` elements.
