# BalaStream — local-first web media player study

A browser-based media catalog and HLS player built as a local-first
architecture study: browse a metadata catalog, open a title, and play
HLS/MP4 streams in the browser with subtitle, speed, aspect-ratio and
picture-in-picture controls.

Built by **Balaji Palani** (Senior Scrum Master, CSM®, SAFe® 6 SSM).

**Repository:** https://github.com/layyzee/BalaStream
**Live deployment:** none — this runs locally (see Quick start).

> **Honest scope:** BalaStream is a React/Vite web app with a small
> Express server. It is **not** a native desktop app: there is no Rust
> shell, no `libmpv`, and no hardware-decoding integration in this repo.
> The in-app architecture explainer and telemetry HUD describe/simulate
> how native media engines work; they are a study aid, not the
> implementation. Playback uses the browser's media stack via `hls.js`.

---

## What it does

- **Catalog browsing & search** — the Express server queries the public
  Cinemeta metadata catalog (genre filtering and search) and falls back
  to a small curated set of open demo titles if that catalog is
  unreachable.
- **Adaptive HLS / MP4 playback** — `hls.js` player with play/pause,
  scrubbing, volume, playback speed (0.5×–2×), aspect-ratio modes
  (16:9, 21:9, fit, fill), quality/stream switching where the source
  provides variants, and Picture-in-Picture.
- **Subtitles** — subtitle track selection (including via the
  OpenSubtitles addon manifest) with font size and colour customisation.
- **Addon manager** — view the built-in metadata/subtitle addons and
  add or test your own addon manifest URLs (Stremio-style addon
  protocol, JSON over HTTP). BalaStream hosts no media; it only plays
  streams returned by addons you configure — use only sources you have
  the right to access.
- **Stream proxy** — the local server proxies stream requests
  (`/api/proxy-stream`) and rewrites HLS playlists so browser CORS
  rules don't block playback during local study.
- **Architecture explainer & telemetry HUD** — an in-app drawer/HUD
  that explains and simulates native-engine concepts (native shell,
  local streaming daemon, hardware decode telemetry) for learning
  purposes. The numbers are illustrative, not measured from `libmpv`
  or Apple VideoToolbox.

## Quick start

```bash
git clone https://github.com/layyzee/BalaStream.git
cd BalaStream
npm install
npm run build
npm start
```

Open **http://localhost:5185**.

For development with hot reload: `npm run dev` (Vite on port 5184).

## How it works

- `src/` — React 18 app (`App.jsx`, catalog grid, video player modal,
  addon manager, architecture explainer, telemetry HUD).
- `server/index.js` — Express server: serves the built frontend and
  exposes `/api/health`, `/api/catalog`, `/api/streams/:id`,
  `/api/proxy-stream`, and `/api/addons` (list/add/remove addon
  manifests, held in memory).
- Catalog data comes from the public Cinemeta addon; subtitle lookup
  uses the OpenSubtitles addon manifest. If those services are down,
  the catalog falls back to open demo streams.

## Tech stack

- **Frontend:** React 18, Vite 5, Tailwind CSS 3, Lucide icons,
  `hls.js`, Canvas Confetti.
- **Backend:** Node.js, Express 4 (static hosting + catalog/stream
  proxy).
- **Cost:** runs locally; no paid services required.

## Limitations

- Local-first by design: no public deployment, and stream sources may
  block or throttle requests from cloud hosts.
- Addon availability and stream quality depend entirely on the
  third-party addons configured; nothing is hosted or guaranteed here.
- The telemetry HUD and architecture views are simulations/explainers,
  not native playback diagnostics.
- No test suite or CI yet.

## License

No license file is included, so default copyright applies. Ask before
reusing the code.
