# Four-in-a-Row Game — Design Spec

**Date:** 2026-03-29
**Status:** Approved

---

## Overview

A browser-based two-player Four-in-a-Row game (Connect Four variant). Players take turns dropping pieces into columns; pieces fall by gravity to the lowest empty row. First to get 4 in a row (horizontal, vertical, or diagonal) wins. Supports Human vs Human and Human vs AI modes with configurable board size and a dark/neon visual theme.

---

## Architecture

Single `index.html` file — no build tools, no dependencies. Opens directly in a browser. Internally divided into four sections:

```
index.html
├── <style>          — dark/neon CSS, animations, responsive layout
├── <body>           — 3 screens (start, game, result), shown/hidden via CSS class
└── <script>
    ├── STATE        — single game state object, never mutated in place
    ├── LOGIC        — pure functions: dropPiece, checkWin, getValidCols
    ├── AI           — minimax + alpha-beta pruning, 3 difficulty levels
    └── UI           — render(), event handlers, drop animations
```

**Key constraint:** STATE, LOGIC, and AI sections have zero DOM access. Only UI touches the DOM. This keeps game logic pure and easy to reason about.

---

## Game State

Single state object — source of truth. All operations return a new state (no mutation).

```js
{
  board: [],            // 2D array [row][col] — null | 'p1' | 'p2'
  rows: 6,              // configurable: 4–8
  cols: 7,              // configurable: 5–10
  currentPlayer: 'p1',
  mode: 'hvh',          // 'hvh' | 'hvai'
  difficulty: 'medium', // 'easy' | 'medium' | 'hard'
  status: 'playing',    // 'playing' | 'won' | 'draw'
  winner: null,         // null | 'p1' | 'p2'
  winCells: [],         // [{row, col}, ...] — the 4 winning cells
}
```

### Core Logic Functions

| Function | Signature | Description |
|---|---|---|
| `createBoard` | `(rows, cols) → board` | Returns empty 2D array |
| `dropPiece` | `(state, col) → state` | Returns new state with piece placed at lowest empty row |
| `checkWin` | `(board, row, col) → winCells\|null` | Checks all 4 directions from last placed piece |
| `isDraw` | `(board, cols) → bool` | True if all columns are full |
| `getValidCols` | `(board, cols) → col[]` | Returns indices of non-full columns |

---

## AI Engine

AI always plays as `'p2'`.

| Difficulty | Strategy | Search Depth |
|---|---|---|
| Easy | Random valid column | — |
| Medium | Minimax | 4 |
| Hard | Minimax + alpha-beta pruning | 7 |

### Scoring Heuristic (non-terminal nodes)

- Win/Loss: +1000 / -1000
- Window of 4 cells: +10 for 3 AI + 1 empty; +1 for 2 AI + 2 empty; mirror negatives for opponent
- Center column preference: +3 per AI piece in center column

### Move Ordering

Center columns evaluated first to maximize alpha-beta pruning efficiency.

### AI Turn Timing

AI move is triggered automatically after a 400ms delay following the player's move, giving the appearance of "thinking".

---

## UI Flow

Three screens — one visible at a time via CSS class toggling.

### Screen 1 — Start

- Game title
- Mode selector: "Human vs Human" / "Human vs AI"
- Difficulty selector (Easy / Medium / Hard) — visible only in HvAI mode
- Board size inputs: columns (5–10, default 7) and rows (4–8, default 6)
- "Start Game" button

### Screen 2 — Game

- Dark board with neon-glowing circular pieces
  - Player 1: red/pink glow (`#e94560`)
  - Player 2: cyan glow (`#00b4d8`)
- Column hover: faint glow highlight on the entire hovered column
- Current player indicator at top, glowing in that player's color
- Drop animation: piece slides down to its final row over ~300ms (CSS transition)
- "Restart" button returns to start screen

### Screen 3 — Result

- Winner announcement ("Player 1 wins!" / "Player 2 wins!" / "It's a Draw!")
- The 4 winning cells pulse with a brighter glow animation
- "Play Again" button — restarts with same settings
- "Main Menu" button — returns to start screen

### Interaction Loop

```
Player clicks column
  → dropPiece() → render board
  → checkWin() → if won: show Result screen
  → isDraw()   → if draw: show Result screen
  → flip currentPlayer
  → if AI turn: wait 400ms → getBestMove() → repeat loop
```

---

## Visual Design

- **Background:** `#1a1a2e` (deep dark navy)
- **Board:** `#16213e` with `#0f3460` cell backgrounds
- **Player 1 piece:** `#e94560` with `box-shadow: 0 0 12px #e94560`
- **Player 2 piece:** `#00b4d8` with `box-shadow: 0 0 12px #00b4d8`
- **Win cells:** pulsing glow animation via CSS `@keyframes`
- **Font:** System sans-serif, white text on dark background
- **Layout:** Centered, responsive — board scales to fit viewport

---

## Out of Scope

- Multiplayer over network
- Game history / replay
- Score persistence across sessions
- Sound effects
