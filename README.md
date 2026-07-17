<p align="center">
  <img src="./banner.svg" alt="RESPIRO — breathwork instrument" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/build-none_needed-86D8BE?style=flat-square" alt="no build">
  <img src="https://img.shields.io/badge/stack-vanilla_JS-0A0F14?style=flat-square&labelColor=1C2933" alt="vanilla js">
  <img src="https://img.shields.io/badge/data-local_only-D9A566?style=flat-square&labelColor=1C2933" alt="local only">
  <img src="https://img.shields.io/badge/license-MIT-84939A?style=flat-square&labelColor=1C2933" alt="MIT">
</p>

# RESPIRO

A precision breathwork instrument. One HTML file, no build step, no account, no server — every session, breath-hold and custom pattern lives in your browser.

**Live:** `https://lorenzdm93.github.io/respiro/`

## Techniques

| Technique | Pattern | Geometry | For |
|---|---|---|---|
| Box Breathing | 4 · 4 · 4 · 4 | square, traced edge by edge | focus, pre-performance |
| Coherent Breathing | 5.5 · 5.5 | circle at ~5.5 breaths/min | HRV, balance |
| Physiological Sigh | 2× inhale · long exhale | double-crest wave | fastest acute-stress relief |
| 4 · 7 · 8 | 4 · 7 · 8 | triangle with sides 4 : 7 : 8 | sleep |
| Extended Exhale | 4 · 8 | tide circle | unwinding |
| Nadi Shodhana | L 4·4·6 / R 4·4·6 | twin channels, lit per nostril | pranayama, balance |
| Wim Hof Rounds | 30× · retention · 15 s | pulsing core + rep counter | energy (read the caution) |
| Pattern studio | yours | drawn to scale — each side as long as its phase (3·10·5·10 → trapezoid) | anything, in half-second steps |

Plus a **breath-hold test** with personal-best tracking, and Wim Hof retentions logged per round.

## The instrument

- Every technique draws its own geometry; a comet dot paces the breath along the path while a core glow swells and empties with your lungs.
- **Proportional shapes** — where a pattern has 3+ phases, the polygon's side lengths equal the phase seconds (a cyclic-polygon construction), so the dot moves at one constant speed and every phase change lands exactly on a vertex. The pattern studio previews the shape live as you drag the sliders. Two-phase and geometrically impossible patterns fall back to a circle with phase ticks.
- **Timestamp-based engine** — timing stays exact even when the browser throttles background tabs.
- Phase **chimes** and an **ambient drone** are synthesised with the Web Audio API (no audio files); the drone swells with the breath.
- **Haptics** on phase changes (devices that support vibration).
- **Wake lock** keeps the screen on during a session, where supported.
- Streaks, total minutes, a 14-day chart, per-technique breakdown and full history — with JSON **export / import** backup.

## Sound

- **Spotify library** — save any number of track / playlist / album / episode links (up to 20). Titles are fetched automatically from Spotify's public oEmbed API, or name them yourself. Tap one to dock its player above the tab bar; it keeps playing while you practise, and pause/resume happens inside the player. Full-length playback requires being logged into Spotify in the same browser; otherwise it plays previews.
- **Your recordings** — add your own guided-meditation audio (MP3/M4A/WAV…). Files are stored in the browser's IndexedDB, never uploaded anywhere, with optional loop playback.

## Deploy on GitHub Pages

1. Create a repository (e.g. `respiro`).
2. Upload `index.html`, `banner.svg`, `README.md`, `LICENSE`, `.nojekyll` via the GitHub web UI.
3. Settings → Pages → deploy from `main`, root folder.
4. Open `https://<user>.github.io/respiro/`. Add it to your phone's home screen for the full-screen feel.

## Data & privacy

Everything is stored locally: sessions/settings in `localStorage` (versioned key `respiro-v1`, with in-memory fallback), audio files in IndexedDB. Clearing site data erases it — export a backup from the Progress tab first.

## A note on safety

Breathwork is generally safe, but stop if you feel faint. Skip retentions and strong breathing if you're pregnant or have cardiovascular or respiratory conditions, and never practise breath-holds in or near water. This app is a pacing tool, not medical advice.

## License

MIT — see [LICENSE](./LICENSE).
