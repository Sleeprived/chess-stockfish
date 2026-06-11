# Chess vs Stockfish

## ▶ Play now — just open this link

**https://sleeprived.github.io/chess-stockfish/**

That's it. Works on any phone, tablet, or computer, anywhere in the world.
Nothing to install, no account, no server to set up.

- The **first load downloads ~40 MB** (the engine's neural network). Give it a
  minute on slow connections — after that it's cached and loads instantly.
- On a phone, tap your browser's **"Add to Home Screen"** to install it like an
  app. It then works **offline** too.

Features: play as White or Black, adjustable difficulty (0–20), win-probability
bar, hint, undo/redo, and a clickable move **timeline with branching
variations**.

## How it works

Everything runs **in your browser**: chess rules via [chess.js], and
[Stockfish 16 compiled to WebAssembly] as the engine. There is no backend —
GitHub Pages just serves the static files, and your device does all the
thinking.

## For developers

### Running locally

Browsers refuse to load WebAssembly over `file://`, so double-clicking
`index.html` will not work — serve the folder over http instead, e.g.:

```
python -m http.server 8000
```

then open `http://localhost:8000`. Any static file server works.

### Hosting your own copy

Upload the repo contents to any static host (GitHub Pages, Netlify, Cloudflare
Pages, …). No special server config or COOP/COEP headers are needed — this uses
the *single-threaded* Stockfish build precisely so it runs on plain static
hosting.

### Files

```
index.html                  page shell
app.js                      all game logic + engine wrapper + UI
style.css                   responsive styling (scales to phone)
manifest.webmanifest, sw.js, icon.svg   PWA: installable + offline
vendor/
  chess.js                  move legality / SAN / FEN (ES module)
  stockfish-nnue-16-single.js / .wasm   the engine (single-threaded)
  nn-5af11540bbfe.nnue      neural net (~40 MB)
```

### Swapping the engine

`app.js` loads the engine from `vendor/stockfish-nnue-16-single.js`. To use a
different build (e.g. a smaller/older one), drop it in `vendor/` and update that
path plus the cache list in `sw.js`. When changing any deployed file, also bump
the `CACHE` name in `sw.js` (`chess-sf-v1` → `v2`, …) so installed clients pick
up the update.

[chess.js]: https://github.com/jhlywa/chess.js
[Stockfish 16 compiled to WebAssembly]: https://www.npmjs.com/package/stockfish
