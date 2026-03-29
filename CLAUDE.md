# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Game

Open `index.html` directly in any browser — no server, no build step required.

For local development with live reload:
```bash
npx serve .
# then open http://localhost:3000
```

## Running Tests

Open `index.html` in a browser, open DevTools Console (F12), and run:
```js
runTests()
```

Expected output: all assertions pass (`27 passed, 0 failed`).

## Project Structure

Single file: `index.html` — the entire game lives here, divided into comment-labelled sections:

| Section | Responsibility |
|---|---|
| `<style>` | Dark/neon CSS theme, animations, responsive layout |
| `<!-- Screen N -->` | HTML for Start, Game, and Result screens |
| `// STATE` | `createInitialState(rows, cols, mode, difficulty)` |
| `// LOGIC` | Pure functions: `dropPiece`, `checkWin`, `isDraw`, `getValidCols` |
| `// AI` | `scoreWindow`, `scoreBoard`, `minimax`, `getAIMove` |
| `// TESTS` | `runTests()` — inline assertion suite for STATE, LOGIC, and AI |
| `// UI` | DOM rendering, event handlers, screen navigation |

**Key rule:** STATE, LOGIC, and AI sections have zero DOM access. Only UI touches the DOM.

## Game Rules

Connect Four variant: pieces fall by gravity to the lowest empty row. First player to get **4 in a row** (horizontal, vertical, or diagonal) wins.

## AI

- **Easy:** Random valid column
- **Medium:** Minimax, depth 4
- **Hard:** Minimax + alpha-beta pruning, depth 7

AI always plays as Player 2 (`p2`). Scoring: center column preference (+3 per piece), windows of 4 scored by piece count.
