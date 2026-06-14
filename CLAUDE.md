# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

No build step required. Open directly in a browser:

```bash
open index.html          # macOS
python3 -m http.server 8000  # then visit http://localhost:8000
```

## Architecture

Three files, no dependencies, no bundler:

- `index.html` — DOM structure: a 300×600 `<canvas id="board">` for the playfield, a 120×120 `<canvas id="next-canvas">` for the preview, and a single `#overlay` div reused for both PAUSE and GAME OVER states.
- `style.css` — Dark/retro aesthetic; the overlay uses `backdrop-filter: blur` and toggles via the `.hidden` class.
- `game.js` — All game logic (~305 lines, `'use strict'`, no modules).

## game.js key concepts

**State** is a set of module-level `let` variables: `board` (ROWS×COLS matrix, 0 = empty, 1–7 = piece color index), `current`/`next` (piece objects with `{ type, shape, x, y }`), `score`, `lines`, `level`, `paused`, `gameOver`, `dropAccum`, `dropInterval`, `animId`.

**Game loop**: `requestAnimationFrame`-based. `loop(ts)` accumulates `dropAccum`; when it exceeds `dropInterval` the piece drops one row or locks. `init()` resets all state and starts the loop; `togglePause()` cancels/resumes the `animId`.

**Piece rotation**: `rotateCW(shape)` does transpose + row-reverse. `tryRotate()` applies wall kicks by trying horizontal offsets `[0, -1, 1, -2, 2]` before giving up.

**Locking flow**: `lockPiece()` → `merge()` (writes piece into board matrix) → `clearLines()` (splice + unshift) → `spawn()` (promotes `next` to `current`, generates new `next`, triggers `endGame()` if collision on spawn).

**Scoring**: `LINE_SCORES = [0, 100, 300, 500, 800]` × level. Hard drop adds 2 pts/cell fallen; soft drop adds 1 pt/row.

**Speed**: `dropInterval = Math.max(100, 1000 − (level − 1) × 90)` ms. Level increments every 10 lines.

**Ghost piece**: `ghostY()` projects `current` straight down; drawn at `globalAlpha = 0.2`.

## Tunable constants (top of game.js)

| Constant | Default | Note |
|---|---|---|
| `COLS` / `ROWS` | 10 / 20 | Also update canvas `width`/`height` in `index.html` (`COLS×BLOCK` / `ROWS×BLOCK`) |
| `BLOCK` | 30 | Pixel size of each cell |
| `COLORS` | 7 colors | Index 1–7 maps to piece types I–L |
| `LINE_SCORES` | `[0,100,300,500,800]` | Points for 1–4 line clears |
