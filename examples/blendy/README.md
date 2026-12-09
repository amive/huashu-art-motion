# Blendy — smoothie flavour slider hero

A single-screen landing hero for a fictional smoothie brand: four flavours (Berry, Kiwi, Banana, Strawberry), each a flat pastel backdrop with a giant white word, a centred bottle and floating fruit cropped from one 2048 × 2048 cut-out sheet per flavour. Changing flavour plays a measured right-to-left panel wipe with layered parallax.

- `index.html`: one file, inline CSS and vanilla JS, fonts loaded from `fonts/` (latin WOFF2).
- `blendy-standalone.html`: the same page with the fonts embedded as base64, so it opens on its own.

Images load through `images.higgs.ai` as WebP, so both files need network access. Serve the folder over HTTP to view `index.html` (for example `python3 -m http.server`), since some browsers block local font files on `file://`.

Controls: tabs, arrows, ← / → keys, swipe or drag. Autoplay advances every 2.6 s and pauses for 6 s after any interaction. Respects `prefers-reduced-motion`.
