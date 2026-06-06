# Chess vs Stockfish — web app (runs anywhere, incl. phone)

A **fully client-side** version of the game: the chess rules ([chess.js]) and the
engine ([Stockfish 16 compiled to WebAssembly]) both run **in the browser**, so
there is no Python server and no native `.exe`. It works on a PC, an iPhone, or
an Android — online or, after the first load, offline.

It has the same features as the desktop version: win-probability bar, hint,
undo/redo, and a clickable move **timeline with branching variations**.

## Important: it must be *served*, not opened as a file

Browsers refuse to load WebAssembly over `file://`, so **double-clicking
`index.html` will not work.** You need to serve the folder over http. Two ways:

### A) Quick local / same-Wi-Fi phone play
```powershell
powershell -ExecutionPolicy Bypass -File web/serve.ps1
```
It prints two URLs — open the `localhost` one on this PC, or the `http://<ip>:8000`
one on your **phone** (must be on the same Wi-Fi; this PC must stay running).

### B) Host it once, play anywhere (recommended for phone)
Upload the contents of this `web/` folder to any static host. Easiest is
**GitHub Pages**: push the repo, enable Pages, and open the URL on your phone.
Then tap your browser's **“Add to Home Screen”** — it installs as an app and,
thanks to the service worker, works **offline** afterwards.

Any static host works too (Netlify drop, Cloudflare Pages, etc.). No special
server config or COOP/COEP headers are needed — this uses the *single-threaded*
Stockfish build precisely so it runs on plain static hosting.

## First load is ~40 MB

The neural network (`vendor/nn-5af11540bbfe.nnue`) is ~40 MB and downloads once,
then is cached by the service worker. Subsequent loads are instant and offline.

## Files

```
web/
  index.html                  page shell
  app.js                      all game logic + engine wrapper + UI
  style.css                   responsive styling (scales to phone)
  manifest.webmanifest, sw.js, icon.svg   PWA: installable + offline
  vendor/
    chess.js                  move legality / SAN / FEN
    stockfish-nnue-16-single.js / .wasm   the engine (single-threaded)
    nn-5af11540bbfe.nnue      neural net (~40 MB)
  fetch-vendor.ps1            re-download the vendored libs
  serve.ps1                   serve locally / over Wi-Fi
```

## Swapping the engine

`app.js` loads the engine from `vendor/stockfish-nnue-16-single.js`. To use a
different build (e.g. a smaller/older one), drop it in `vendor/` and update that
path plus the cache list in `sw.js`.

[chess.js]: https://github.com/jhlywa/chess.js
[Stockfish 16 compiled to WebAssembly]: https://www.npmjs.com/package/stockfish
