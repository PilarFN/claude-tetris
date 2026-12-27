# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla + HTML5 Canvas. Sin `package.json`, sin build, sin tests, sin linter. Tres ficheros: `index.html`, `style.css`, `game.js`.

## Ejecutar

- Abrir `index.html` directamente (`start index.html` en PowerShell), o servidor estático: `python -m http.server 8000` / `npx serve .`.
- No hay comandos de test ni lint. Se verifica jugando en el navegador.

## Arquitectura (`game.js`, script único, `'use strict'`)

- **Estado global mutable** declarado en una sola línea (`board, current, next, score, lines, level, paused, gameOver, lastTime, dropAccum, dropInterval, animId`). `init()` lo resetea todo y también sirve de reinicio (botón `#restart-btn`).
- **Tablero**: matriz `ROWS × COLS`; cada celda es `0` o índice 1–7 que indexa a la vez `COLORS` y `PIECES`. Ese índice es el tipo de pieza: si añades una pieza, hay que tocar ambos arrays y `randomPiece` (que usa `Math.random() * 7`, valor fijo).
- **Flujo de pieza**: `spawn()` (current ← next, genera nueva next; si colisiona al aparecer → `endGame()`) → movimiento/rotación → `lockPiece()` = `merge()` + `clearLines()` + `spawn()`.
- **Bucle**: `loop(ts)` con `requestAnimationFrame`; acumula `dropAccum` y baja una fila al superar `dropInterval`. Pausa y game over cancelan el frame con `animId`; al reanudar se resetea `lastTime` para evitar un salto de `dt`.
- **Rotación**: `rotateCW` + `tryRotate` con wall kicks simples en x (`[0,-1,1,-2,2]`), no SRS.
- **Puntuación/nivel** en `clearLines()`: `LINE_SCORES[n] * level`; nivel = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`. Soft drop +1/fila, hard drop +2/celda.
- **Render**: `draw()` repinta todo cada frame (grid, tablero, ghost con alpha 0.2, pieza actual). `drawNext()` solo se llama desde `spawn()`.
- **Input**: un único listener `keydown` en `document`; `KeyP` se procesa antes del guard `paused || gameOver`.

## Acoplamiento con el HTML

`game.js` obtiene los elementos por id (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`); renombrar uno en `index.html` rompe el script. El `<canvas id="board">` mide `300×600` = `COLS×BLOCK` × `ROWS×BLOCK`: si cambias `COLS`, `ROWS` o `BLOCK`, actualiza `width`/`height` a mano. El canvas `next` es de `120×120` (cuadrícula de 4×4 con `NB = 30`).

## Idioma

README y UI están en español.
