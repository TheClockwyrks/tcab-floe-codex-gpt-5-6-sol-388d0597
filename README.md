# Floe

Floe is a single-screen browser arcade game about crossing a frozen strait while a polar bear closes in. Dodge sliding traffic, ride drifting ice, fill five bays per level, and survive all eight levels.

## Run

```bash
npm install
npm run dev
```

Build the static site with `npm run build`; output is written to `dist/`. Preview it with `npm run preview` or serve that directory from any static host or base path.

## Controls

- Arrow keys or WASD: hop one tile
- P or Escape: pause/resume
- M: mute
- Arrow keys or W/S and Enter/Space: menus
- Backtick: diagnostic overlay

The game runs entirely in the browser. `window.__floe` exposes the deterministic automation API documented in `specs/instrumentation.md`.
