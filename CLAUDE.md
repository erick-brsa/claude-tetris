# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build, no tests, no linter. README is in Spanish; UI text is mixed Spanish/English.

## Run

Open `index.html` directly, or serve locally (e.g. `python -m http.server`) and visit `localhost:8000`.

## Architecture

- `index.html`: static markup. `game.js` reads fixed element IDs (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`). Renaming IDs breaks the game.
- `game.js`: single script, global state, no modules. Constants at top (`COLS`=10, `ROWS`=20, `BLOCK`=30px, `COLORS`, `PIECES`, `LINE_SCORES`). Canvas size in `index.html` (300x600) must match `COLS/ROWS * BLOCK`.
- Game loop: `init()` resets state and starts `requestAnimationFrame(loop)`; `loop` accumulates time into `dropAccum` and drops the piece at `dropInterval` (shrinks with level). Flow: `spawn` → move/rotate (`collide`, `tryRotate` with wall kicks) → `lockPiece` → `merge` + `clearLines` → `spawn`, or `endGame` on spawn collision.
- Input: one `keydown` listener at the bottom of `game.js`; restart button calls `init`.
- `style.css`: layout/theme only.
