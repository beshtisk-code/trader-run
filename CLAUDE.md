# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the projects

No build step. Open any `.html` file directly in a browser:

```
start tradergame.html
start tictactoe.html
```

There are no dependencies, package managers, linters, or test runners.

## Git workflow

After completing each meaningful section of work:

```bash
git add <changed files>
git commit -m "descriptive message"
export PATH="$PATH:/c/Program Files/GitHub CLI" && git push
```

GitHub repo: `beshtisk-code/trader-run`
gh CLI is installed at `/c/Program Files/GitHub CLI/gh.exe` and is authenticated as `beshtisk-code`.
Git identity is set per-repo (not global) — `beshtisk-code` / `beshtisk-code@users.noreply.github.com`.

## Architecture — tradergame.html

Single-file game: all CSS, JS, and markup in one `<script>` block. Canvas is 900×500, `image-rendering: pixelated`.

**Script section order** (must be preserved — later sections depend on earlier ones):
1. Canvas/ctx
2. Constants: `W/H`, `C{}` palette, physics, terrain, spawn
3. State variables (`gameState`, `score`, `lives`, arrays)
4. Input listeners (keyboard + mouse)
5. Utilities: `px()`, `clamp()`, `lerp()`, `AABB()`, `randInt()`
6. Terrain: `generateNextCandle`, `initTerrain`, `updateTerrain`, `getFloorAt`, `drawTerrain`
7. Background + ticker
8. Player: `createPlayer`, `updatePlayer`, `drawPlayer`
9. Bear: `createBear`, `updateBear`, `drawBear`
10. *(Sections 3+)* Enemies, projectiles, particles, collisions, HUD, screens, full game loop

**Key design rules:**
- All rendering is Canvas 2D only — no DOM overlays or HUD elements outside the canvas.
- `px(color, x, y, w, h)` is the core drawing primitive — wraps `ctx.fillRect` with `Math.round`.
- Player/bear sprites use `ctx.save()` → `ctx.translate(x, y)` → optional `ctx.scale(-1, 1)` for facing → local-space `px()` calls → `ctx.restore()`. All sprite coordinates are relative to the character's foot position (y=0 = feet).
- `getFloorAt(screenX)` returns the `bodyTop` of whichever candle is at that X, or `H` if over a gap. Terrain collision checks both foot edges (`x-7` and `x+7`) and takes `Math.min` of the two results.
- Terrain scrolls left every frame at `SCROLL_SPEED = 2`. The player's x is a screen coordinate; the world moves around the player.
- `gameState` drives everything: `'START'` → `'PLAYING'` → `'DEAD'` → `'PLAYING'` or `'GAMEOVER'`.

**Colour palette** (shared across all projects):
- Background: `#1a1a2e` (tictactoe) / `#0a0a0f` (tradergame)
- Accent red: `#e94560`
- Teal: `#a8dadc`
- All colours for tradergame are centralised in the `C{}` object.

## Architecture — tictactoe.html

Standard DOM-based game. No canvas. Board state is a 9-element array; win detection uses a hardcoded `WINS` array of index triples. Score persists in a `scores` object across resets within the same session.
