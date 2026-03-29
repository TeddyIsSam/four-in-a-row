# Four-in-a-Row Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a browser-based Four-in-a-Row game (Connect Four variant) in a single `index.html` file with dark/neon visuals, Human vs Human and Human vs AI modes, and Easy/Medium/Hard AI using minimax with alpha-beta pruning.

**Architecture:** Single `index.html` with inline CSS and JS. The script is divided into four comment-delimited sections — STATE, LOGIC, AI, and UI — where only UI touches the DOM. Game state is a plain object; all logic functions return new state (no mutation).

**Tech Stack:** Vanilla HTML/CSS/JS — no build tools, no npm, opens directly in browser.

---

## File Structure

| File | Purpose |
|---|---|
| `index.html` | Entire game — CSS, HTML (3 screens), and JS (4 sections) |
| `.gitignore` | Exclude `.superpowers/`, OS files |

---

## Task 1: HTML Scaffold + CSS Theme

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html` with 3-screen HTML structure and complete dark/neon CSS**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Four in a Row</title>
  <style>
    :root {
      --bg: #1a1a2e;
      --board-bg: #16213e;
      --cell-bg: #0f3460;
      --p1: #e94560;
      --p2: #00b4d8;
      --p1-glow: rgba(233, 69, 96, 0.6);
      --p2-glow: rgba(0, 180, 216, 0.6);
      --text: #e0e0e0;
      --cell-size: 64px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, sans-serif;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .screen { display: none; flex-direction: column; align-items: center; gap: 24px; padding: 32px; }
    .screen.active { display: flex; }
    h1 { font-size: 2.5rem; letter-spacing: 4px; text-transform: uppercase; }
    h1 .p1 { color: var(--p1); text-shadow: 0 0 20px var(--p1); }
    h1 .p2 { color: var(--p2); text-shadow: 0 0 20px var(--p2); }
    .form-group { display: flex; flex-direction: column; align-items: center; gap: 10px; width: 100%; }
    .form-group label { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 2px; color: #888; }
    .toggle { display: flex; gap: 2px; background: var(--board-bg); border-radius: 6px; padding: 4px; }
    .toggle-btn {
      background: none; border: none; color: var(--text); padding: 8px 16px;
      border-radius: 4px; cursor: pointer; font-size: 0.9rem; transition: all 0.2s;
    }
    .toggle-btn.active { background: var(--cell-bg); }
    .size-inputs { display: flex; align-items: center; gap: 12px; font-size: 1.2rem; }
    .size-inputs input {
      width: 64px; text-align: center; background: var(--board-bg);
      border: 1px solid var(--cell-bg); color: var(--text);
      padding: 8px; border-radius: 4px; font-size: 1.2rem;
    }
    .btn-primary, .btn-secondary {
      padding: 12px 32px; border: none; border-radius: 6px;
      font-size: 1rem; cursor: pointer; letter-spacing: 1px; transition: all 0.2s;
    }
    .btn-primary {
      background: var(--p1); color: #fff;
      box-shadow: 0 0 20px var(--p1-glow);
    }
    .btn-primary:hover { box-shadow: 0 0 30px var(--p1-glow); transform: translateY(-1px); }
    .btn-secondary { background: var(--cell-bg); color: var(--text); }
    .hidden { display: none !important; }
    #player-indicator {
      font-size: 1.1rem; text-transform: uppercase; letter-spacing: 2px;
      padding: 8px 24px; border-radius: 20px; transition: all 0.3s; min-height: 42px;
    }
    #player-indicator.p1 { color: var(--p1); border: 1px solid var(--p1); box-shadow: 0 0 12px var(--p1-glow); }
    #player-indicator.p2 { color: var(--p2); border: 1px solid var(--p2); box-shadow: 0 0 12px var(--p2-glow); }
    #board-container { background: var(--board-bg); padding: 8px; border-radius: 8px; cursor: pointer; }
    #board { display: grid; gap: 4px; }
    .cell {
      width: var(--cell-size); height: var(--cell-size);
      border-radius: 50%; background: var(--cell-bg);
      position: relative; overflow: hidden; transition: background 0.15s;
    }
    .cell.col-hover { background: #1a3a6e; }
    .piece { position: absolute; inset: 0; border-radius: 50%; }
    .piece.p1 { background: var(--p1); box-shadow: 0 0 12px var(--p1-glow), inset 0 -4px 8px rgba(0,0,0,0.3); }
    .piece.p2 { background: var(--p2); box-shadow: 0 0 12px var(--p2-glow), inset 0 -4px 8px rgba(0,0,0,0.3); }
    .piece.new-piece { animation: drop 0.3s ease-in forwards; }
    @keyframes drop {
      from { transform: translateY(calc(-1 * var(--drop-dist, 400px))); }
      to   { transform: translateY(0); }
    }
    .piece.win-piece { animation: pulse 0.6s ease-in-out infinite alternate; }
    .piece.p1.win-piece { --glow-color: var(--p1); }
    .piece.p2.win-piece { --glow-color: var(--p2); }
    @keyframes pulse {
      from { box-shadow: 0 0 12px var(--glow-color); }
      to   { box-shadow: 0 0 30px var(--glow-color), 0 0 60px var(--glow-color); }
    }
    #result-title { font-size: 2rem; text-align: center; }
    #result-title.p1 { color: var(--p1); text-shadow: 0 0 20px var(--p1); }
    #result-title.p2 { color: var(--p2); text-shadow: 0 0 20px var(--p2); }
    .result-buttons { display: flex; gap: 16px; }
  </style>
</head>
<body>
  <!-- Screen 1: Start -->
  <div id="screen-start" class="screen active">
    <h1><span class="p1">Four</span> in a <span class="p2">Row</span></h1>
    <div class="form-group">
      <label>Mode</label>
      <div class="toggle" id="mode-toggle">
        <button class="toggle-btn active" data-mode="hvh">Human vs Human</button>
        <button class="toggle-btn" data-mode="hvai">Human vs AI</button>
      </div>
    </div>
    <div id="difficulty-group" class="form-group hidden">
      <label>Difficulty</label>
      <div class="toggle" id="diff-toggle">
        <button class="toggle-btn" data-diff="easy">Easy</button>
        <button class="toggle-btn active" data-diff="medium">Medium</button>
        <button class="toggle-btn" data-diff="hard">Hard</button>
      </div>
    </div>
    <div class="form-group">
      <label>Board Size (Columns × Rows)</label>
      <div class="size-inputs">
        <input type="number" id="input-cols" value="7" min="5" max="10">
        <span>×</span>
        <input type="number" id="input-rows" value="6" min="4" max="8">
      </div>
    </div>
    <button id="btn-start" class="btn-primary">Start Game</button>
  </div>

  <!-- Screen 2: Game -->
  <div id="screen-game" class="screen">
    <div id="player-indicator"></div>
    <div id="board-container">
      <div id="board"></div>
    </div>
    <button id="btn-restart" class="btn-secondary">Restart</button>
  </div>

  <!-- Screen 3: Result -->
  <div id="screen-result" class="screen">
    <h2 id="result-title"></h2>
    <div class="result-buttons">
      <button id="btn-play-again" class="btn-primary">Play Again</button>
      <button id="btn-menu" class="btn-secondary">Main Menu</button>
    </div>
  </div>

  <script>
    // ===== STATE =====

    // ===== LOGIC =====

    // ===== AI =====

    // ===== TESTS =====

    // ===== UI =====
  </script>
</body>
</html>
```

- [ ] **Step 2: Open `index.html` in browser — verify the start screen appears**

Expected: Dark navy background, "FOUR in a ROW" title (red/cyan neon), mode toggle buttons, board size inputs, pink "Start Game" button. Clicking "Human vs AI" should show the difficulty group (it won't work yet — that's fine, JS is empty).

- [ ] **Step 3: Commit**

```bash
cd C:/Sam/dev/ai_pocs/chess_game
git add index.html
git commit -m "feat: add HTML scaffold and dark/neon CSS theme"
```

---

## Task 2: Game State + Core Logic + Inline Tests

**Files:**
- Modify: `index.html` — add STATE, LOGIC, and TESTS sections inside `<script>`

- [ ] **Step 1: Add the test runner and tests FIRST (before any logic)**

Replace `// ===== STATE =====` through `// ===== TESTS =====` with:

```js
// ===== STATE =====

// ===== LOGIC =====

// ===== AI =====

// ===== TESTS =====
function runTests() {
  let passed = 0, failed = 0;
  function assert(desc, cond) {
    if (cond) { console.log('✓', desc); passed++; }
    else { console.error('✗', desc); failed++; }
  }

  // createInitialState
  const s = createInitialState(6, 7, 'hvh', 'medium');
  assert('board has 6 rows', s.board.length === 6);
  assert('board has 7 cols', s.board[0].length === 7);
  assert('all cells start null', s.board.flat().every(c => c === null));
  assert('currentPlayer is p1', s.currentPlayer === 'p1');
  assert('status is playing', s.status === 'playing');
  assert('winner is null', s.winner === null);

  // getValidCols
  assert('all 7 cols valid on empty board', getValidCols(s.board, 7).length === 7);

  // dropPiece
  const s2 = dropPiece(s, 3);
  assert('piece lands at bottom row (row 5)', s2.board[5][3] === 'p1');
  assert('currentPlayer flips to p2', s2.currentPlayer === 'p2');
  assert('status still playing', s2.status === 'playing');
  assert('original board is NOT mutated', s.board[5][3] === null);
  assert('lastPlaced set correctly', s2.lastPlaced.row === 5 && s2.lastPlaced.col === 3);

  // dropPiece stacking
  const s3 = dropPiece(s2, 3);
  assert('second piece stacks at row 4', s3.board[4][3] === 'p2');

  // dropPiece on full column returns same state
  let sFullCol = s;
  for (let i = 0; i < 6; i++) sFullCol = dropPiece(sFullCol, 0);
  const sBefore = sFullCol;
  const sAfter = dropPiece(sFullCol, 0);
  assert('drop on full column returns unchanged state', sAfter === sBefore);

  // checkWin — horizontal
  const hBoard = s.board.map(r => [...r]);
  hBoard[5][0] = hBoard[5][1] = hBoard[5][2] = hBoard[5][3] = 'p1';
  const hWin = checkWin(hBoard, 5, 3);
  assert('horizontal win detected', hWin !== null);
  assert('horizontal win has 4 cells', hWin && hWin.length === 4);

  // checkWin — 3 in a row is NOT a win
  const nBoard = s.board.map(r => [...r]);
  nBoard[5][0] = nBoard[5][1] = nBoard[5][2] = 'p1';
  assert('3 in a row is not a win', checkWin(nBoard, 5, 2) === null);

  // checkWin — vertical
  const vBoard = s.board.map(r => [...r]);
  vBoard[5][0] = vBoard[4][0] = vBoard[3][0] = vBoard[2][0] = 'p2';
  assert('vertical win detected', checkWin(vBoard, 2, 0) !== null);

  // checkWin — diagonal (top-left to bottom-right)
  const dBoard = s.board.map(r => [...r]);
  dBoard[5][0] = dBoard[4][1] = dBoard[3][2] = dBoard[2][3] = 'p1';
  assert('diagonal \\ win detected', checkWin(dBoard, 5, 0) !== null);

  // checkWin — anti-diagonal (top-right to bottom-left)
  const aBoard = s.board.map(r => [...r]);
  aBoard[5][3] = aBoard[4][2] = aBoard[3][1] = aBoard[2][0] = 'p1';
  assert('diagonal / win detected', checkWin(aBoard, 5, 3) !== null);

  // isDraw
  const fullBoard = Array.from({ length: 2 }, (_, r) =>
    Array.from({ length: 2 }, (_, c) => (r + c) % 2 === 0 ? 'p1' : 'p2')
  );
  assert('completely full 2x2 board is a draw', isDraw(fullBoard, 2));
  assert('empty board is not a draw', !isDraw(s.board, 7));

  // scoreWindow
  assert('4 AI pieces scores 1000', scoreWindow(['p2','p2','p2','p2']) === 1000);
  assert('4 human pieces scores -1000', scoreWindow(['p1','p1','p1','p1']) === -1000);
  assert('3 AI + 1 empty scores 10', scoreWindow(['p2','p2','p2',null]) === 10);
  assert('2 AI + 2 empty scores 1', scoreWindow(['p2','p2',null,null]) === 1);
  assert('3 human + 1 empty scores -10', scoreWindow(['p1','p1','p1',null]) === -10);
  assert('2 human + 2 empty scores -1', scoreWindow(['p1','p1',null,null]) === -1);
  assert('mixed window scores 0', scoreWindow(['p1','p2',null,null]) === 0);

  console.log(`\n${passed} passed, ${failed} failed`);
}
```

- [ ] **Step 2: Open `index.html`, open DevTools Console (F12), run `runTests()`**

Expected: All assertions fail with `ReferenceError: createInitialState is not defined` (or similar). This confirms tests are wired up correctly before implementation.

- [ ] **Step 3: Add STATE section — `createInitialState`**

Replace `// ===== STATE =====` with:

```js
// ===== STATE =====

function createInitialState(rows, cols, mode, difficulty) {
  return {
    board: Array.from({ length: rows }, () => Array(cols).fill(null)),
    rows,
    cols,
    currentPlayer: 'p1',
    mode,
    difficulty,
    status: 'playing',
    winner: null,
    winCells: [],
    lastPlaced: null,
  };
}
```

- [ ] **Step 4: Add LOGIC section — all pure logic functions**

Replace `// ===== LOGIC =====` with:

```js
// ===== LOGIC =====

function getValidCols(board, cols) {
  return Array.from({ length: cols }, (_, i) => i).filter(c => board[0][c] === null);
}

function isDraw(board, cols) {
  return getValidCols(board, cols).length === 0;
}

function checkWin(board, row, col) {
  const player = board[row][col];
  if (!player) return null;
  const rows = board.length;
  const cols = board[0].length;
  const directions = [[0, 1], [1, 0], [1, 1], [1, -1]];

  for (const [dr, dc] of directions) {
    const cells = [[row, col]];
    for (let i = 1; i < 4; i++) {
      const r = row + dr * i, c = col + dc * i;
      if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] !== player) break;
      cells.push([r, c]);
    }
    for (let i = 1; i < 4; i++) {
      const r = row - dr * i, c = col - dc * i;
      if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] !== player) break;
      cells.push([r, c]);
    }
    if (cells.length >= 4) return cells.map(([r, c]) => ({ row: r, col: c }));
  }
  return null;
}

function dropPiece(state, col) {
  const validCols = getValidCols(state.board, state.cols);
  if (!validCols.includes(col)) return state;

  let row = -1;
  for (let r = state.rows - 1; r >= 0; r--) {
    if (state.board[r][col] === null) { row = r; break; }
  }

  const newBoard = state.board.map((r, ri) =>
    ri === row ? r.map((v, ci) => ci === col ? state.currentPlayer : v) : [...r]
  );

  const winCells = checkWin(newBoard, row, col);
  const draw = !winCells && isDraw(newBoard, state.cols);

  return {
    ...state,
    board: newBoard,
    currentPlayer: state.currentPlayer === 'p1' ? 'p2' : 'p1',
    status: winCells ? 'won' : draw ? 'draw' : 'playing',
    winner: winCells ? state.currentPlayer : null,
    winCells: winCells || [],
    lastPlaced: { row, col },
  };
}
```

- [ ] **Step 5: Run `runTests()` in console — verify all pass**

Expected output: 27 lines of `✓ ...` followed by `27 passed, 0 failed`.

If any assertion fails, fix the implementation until all 27 pass before continuing.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add game state model and core logic with inline tests"
```

---

## Task 3: Start Screen Interactivity + Screen Navigation

**Files:**
- Modify: `index.html` — add UI section (screen nav + start screen wiring)

- [ ] **Step 1: Add the UI section — screen management, start screen, and a stub `startGame`**

Replace `// ===== UI =====` with:

```js
// ===== UI =====

let gameState = null;
let gameSettings = { rows: 6, cols: 7, mode: 'hvh', difficulty: 'medium' };
let aiThinking = false;

function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

// --- Mode toggle ---
const modeToggle = document.getElementById('mode-toggle');
modeToggle.addEventListener('click', e => {
  const btn = e.target.closest('.toggle-btn');
  if (!btn) return;
  modeToggle.querySelectorAll('.toggle-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  gameSettings.mode = btn.dataset.mode;
  document.getElementById('difficulty-group').classList.toggle('hidden', gameSettings.mode === 'hvh');
});

// --- Difficulty toggle ---
const diffToggle = document.getElementById('diff-toggle');
diffToggle.addEventListener('click', e => {
  const btn = e.target.closest('.toggle-btn');
  if (!btn) return;
  diffToggle.querySelectorAll('.toggle-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  gameSettings.difficulty = btn.dataset.diff;
});

// --- Start button ---
document.getElementById('btn-start').addEventListener('click', () => {
  const rawCols = parseInt(document.getElementById('input-cols').value);
  const rawRows = parseInt(document.getElementById('input-rows').value);
  gameSettings.cols = Math.min(10, Math.max(5, isNaN(rawCols) ? 7 : rawCols));
  gameSettings.rows = Math.min(8,  Math.max(4, isNaN(rawRows) ? 6 : rawRows));
  startGame();
});

// --- Restart / Menu / Play Again ---
document.getElementById('btn-restart').addEventListener('click', () => showScreen('screen-start'));
document.getElementById('btn-menu').addEventListener('click', () => showScreen('screen-start'));
document.getElementById('btn-play-again').addEventListener('click', startGame);

function startGame() {
  gameState = createInitialState(gameSettings.rows, gameSettings.cols, gameSettings.mode, gameSettings.difficulty);
  aiThinking = false;
  showScreen('screen-game');
  // render() and maybeDoAIMove() added in next task
}
```

- [ ] **Step 2: Open `index.html` — verify start screen interactions**

- Click "Human vs AI" → difficulty selector appears
- Click "Human vs Human" → difficulty selector hides
- Click difficulty buttons → they highlight correctly
- Click "Start Game" → screen goes blank (game screen shown but empty — expected)
- Check console: no errors

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: wire up start screen toggles and screen navigation"
```

---

## Task 4: Board Rendering + Player Indicator

**Files:**
- Modify: `index.html` — add `render`, `renderBoard`, `renderPlayerIndicator` to UI section; call from `startGame`

- [ ] **Step 1: Add rendering functions to the UI section (after the `startGame` function)**

```js
// --- Rendering ---

const CELL_SIZE = 64;
const CELL_GAP  = 4;

function render() {
  renderBoard();
  renderPlayerIndicator();
}

function renderPlayerIndicator() {
  const el = document.getElementById('player-indicator');
  if (gameState.status !== 'playing') { el.textContent = ''; el.className = ''; return; }
  const isAI = gameState.mode === 'hvai' && gameState.currentPlayer === 'p2';
  el.textContent = isAI ? 'AI thinking...' : `Player ${gameState.currentPlayer === 'p1' ? '1' : '2'}'s turn`;
  el.className = gameState.currentPlayer;
}

function renderBoard() {
  const boardEl = document.getElementById('board');
  const { rows, cols, board, winCells, lastPlaced } = gameState;

  boardEl.style.gridTemplateColumns = `repeat(${cols}, ${CELL_SIZE}px)`;
  boardEl.style.gridTemplateRows    = `repeat(${rows}, ${CELL_SIZE}px)`;

  const winSet = new Set(winCells.map(c => `${c.row},${c.col}`));

  boardEl.innerHTML = '';
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      const cell = document.createElement('div');
      cell.className = 'cell';
      cell.dataset.col = c;

      const player = board[r][c];
      if (player) {
        const piece = document.createElement('div');
        piece.className = `piece ${player}`;

        if (winSet.has(`${r},${c}`)) {
          piece.classList.add('win-piece');
        } else if (lastPlaced && lastPlaced.row === r && lastPlaced.col === c) {
          piece.classList.add('new-piece');
          // Distance from top of board to this row, in pixels
          const dropDist = (r + 1) * (CELL_SIZE + CELL_GAP);
          piece.style.setProperty('--drop-dist', `${dropDist}px`);
        }

        cell.appendChild(piece);
      }

      boardEl.appendChild(cell);
    }
  }
}
```

- [ ] **Step 2: Update `startGame` to call `render()` after creating state**

Find this line inside `startGame`:
```js
  showScreen('screen-game');
```
And add `render();` on the next line:
```js
  showScreen('screen-game');
  render();
```

- [ ] **Step 3: Open `index.html`, start a game — verify board renders**

Expected:
- 7×6 grid of dark circular cells on a dark board
- Player indicator at top reads "Player 1's turn" with red glow
- Changing board size inputs and restarting shows the new grid size

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add board rendering and player indicator"
```

---

## Task 5: Column Hover + Click to Place + Drop Animation

**Files:**
- Modify: `index.html` — add event listeners and `handleMove` to UI section

- [ ] **Step 1: Add column hover and click handlers (after the `renderBoard` function)**

```js
// --- Board interaction ---

const boardEl = document.getElementById('board');

boardEl.addEventListener('mousemove', e => {
  const cell = e.target.closest('.cell');
  const hoverCol = cell ? parseInt(cell.dataset.col) : -1;
  boardEl.querySelectorAll('.cell').forEach(c => {
    c.classList.toggle('col-hover', parseInt(c.dataset.col) === hoverCol);
  });
});

boardEl.addEventListener('mouseleave', () => {
  boardEl.querySelectorAll('.cell').forEach(c => c.classList.remove('col-hover'));
});

boardEl.addEventListener('click', e => {
  if (gameState.status !== 'playing') return;
  if (aiThinking) return;
  if (gameState.mode === 'hvai' && gameState.currentPlayer === 'p2') return;
  const cell = e.target.closest('.cell');
  if (!cell) return;
  handleMove(parseInt(cell.dataset.col));
});

function handleMove(col) {
  const newState = dropPiece(gameState, col);
  if (newState === gameState) return; // column full — ignore
  gameState = newState;
  render();

  if (gameState.status !== 'playing') {
    setTimeout(showResult, 800);
    return;
  }

  maybeDoAIMove();
}

function maybeDoAIMove() {
  // Filled in Task 8 — placeholder for now
}
```

- [ ] **Step 2: Open `index.html`, start a Human vs Human game — verify moves work**

- Hover over columns → entire column highlights with faint blue glow
- Click a column → piece appears at bottom with a drop animation (slides from top)
- Pieces alternate red (P1) and cyan (P2)
- Clicking a full column does nothing

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add column hover, click-to-place, and drop animation"
```

---

## Task 6: Win Detection UI + Result Screen

**Files:**
- Modify: `index.html` — add `showResult` function

- [ ] **Step 1: Add `showResult` function to the UI section (after `maybeDoAIMove`)**

```js
function showResult() {
  const titleEl = document.getElementById('result-title');
  if (gameState.status === 'draw') {
    titleEl.textContent = "It's a Draw!";
    titleEl.className = '';
  } else {
    const winner = gameState.winner;
    const isAI = gameState.mode === 'hvai' && winner === 'p2';
    titleEl.textContent = isAI ? 'AI Wins!' : `Player ${winner === 'p1' ? '1' : '2'} Wins!`;
    titleEl.className = winner;
  }
  showScreen('screen-result');
}
```

- [ ] **Step 2: Open `index.html` — verify win/draw detection**

Play a Human vs Human game. To win quickly: stack 4 pieces in the same column (all in col 0, alternating with col 1 to give P2 a move each turn).

Expected:
- After P1 gets 4 in a row, the 4 winning pieces pulse with a brighter red glow for ~800ms
- Result screen slides in: "Player 1 Wins!" in red neon
- "Play Again" restarts the same game settings
- "Main Menu" returns to start screen

Also verify draw: this is hard to force manually, but confirm no JS errors exist.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add win/draw result screen with pulsing win cells"
```

---

## Task 7: AI — Scoring Heuristic (scoreWindow + scoreBoard)

**Files:**
- Modify: `index.html` — add AI section functions + tests

- [ ] **Step 1: The `runTests()` function already includes `scoreWindow` assertions (added in Task 2)**

Run `runTests()` in the console now. The `scoreWindow` assertions will fail with `ReferenceError: scoreWindow is not defined`. This confirms TDD is in order.

Expected failure:
```
✗ 4 AI pieces scores 1000
✗ 4 human pieces scores -1000
...
```

- [ ] **Step 2: Add `scoreWindow` and `scoreBoard` to the AI section**

Replace `// ===== AI =====` with:

```js
// ===== AI =====

function scoreWindow(window) {
  const ai    = window.filter(c => c === 'p2').length;
  const human = window.filter(c => c === 'p1').length;
  const empty = window.filter(c => c === null).length;
  if (ai === 4)              return  1000;
  if (human === 4)           return -1000;
  if (ai === 3 && empty === 1)    return  10;
  if (ai === 2 && empty === 2)    return   1;
  if (human === 3 && empty === 1) return -10;
  if (human === 2 && empty === 2) return  -1;
  return 0;
}

function scoreBoard(board, cols) {
  let score = 0;
  const rows   = board.length;
  const center = Math.floor(cols / 2);

  // Center column preference
  for (let r = 0; r < rows; r++) {
    if (board[r][center] === 'p2')      score += 3;
    else if (board[r][center] === 'p1') score -= 3;
  }

  // Horizontal windows
  for (let r = 0; r < rows; r++)
    for (let c = 0; c <= cols - 4; c++)
      score += scoreWindow([board[r][c], board[r][c+1], board[r][c+2], board[r][c+3]]);

  // Vertical windows
  for (let r = 0; r <= rows - 4; r++)
    for (let c = 0; c < cols; c++)
      score += scoreWindow([board[r][c], board[r+1][c], board[r+2][c], board[r+3][c]]);

  // Diagonal \\ windows
  for (let r = 0; r <= rows - 4; r++)
    for (let c = 0; c <= cols - 4; c++)
      score += scoreWindow([board[r][c], board[r+1][c+1], board[r+2][c+2], board[r+3][c+3]]);

  // Diagonal / windows
  for (let r = 3; r < rows; r++)
    for (let c = 0; c <= cols - 4; c++)
      score += scoreWindow([board[r][c], board[r-1][c+1], board[r-2][c+2], board[r-3][c+3]]);

  return score;
}
```

- [ ] **Step 3: Run `runTests()` — verify `scoreWindow` assertions now pass**

Expected: All 7 `scoreWindow` assertions output `✓`. Total: `27 passed, 0 failed`.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add AI scoring heuristic (scoreWindow + scoreBoard)"
```

---

## Task 8: AI — Minimax + Alpha-Beta + getAIMove

**Files:**
- Modify: `index.html` — add `minimax` and `getAIMove` to AI section; complete `maybeDoAIMove`

- [ ] **Step 1: Add `minimax` and `getAIMove` to the AI section (after `scoreBoard`)**

```js
function minimax(state, depth, alpha, beta, isMaximizing) {
  // Terminal states
  if (state.status === 'won') return isMaximizing ? -1000 - depth : 1000 + depth;
  if (state.status === 'draw' || depth === 0) return scoreBoard(state.board, state.cols);

  const validCols = getValidCols(state.board, state.cols);
  // Center-first ordering improves alpha-beta pruning
  const ordered = [...validCols].sort((a, b) =>
    Math.abs(a - Math.floor(state.cols / 2)) - Math.abs(b - Math.floor(state.cols / 2))
  );

  if (isMaximizing) {
    let maxScore = -Infinity;
    for (const col of ordered) {
      const score = minimax(dropPiece(state, col), depth - 1, alpha, beta, false);
      if (score > maxScore) maxScore = score;
      if (score > alpha)    alpha    = score;
      if (beta <= alpha)    break; // beta cut-off
    }
    return maxScore;
  } else {
    let minScore = Infinity;
    for (const col of ordered) {
      const score = minimax(dropPiece(state, col), depth - 1, alpha, beta, true);
      if (score < minScore) minScore = score;
      if (score < beta)     beta     = score;
      if (beta <= alpha)    break; // alpha cut-off
    }
    return minScore;
  }
}

function getAIMove(state) {
  const validCols = getValidCols(state.board, state.cols);
  if (validCols.length === 0) return null;

  if (state.difficulty === 'easy') {
    return validCols[Math.floor(Math.random() * validCols.length)];
  }

  const depth   = state.difficulty === 'medium' ? 4 : 7;
  const ordered = [...validCols].sort((a, b) =>
    Math.abs(a - Math.floor(state.cols / 2)) - Math.abs(b - Math.floor(state.cols / 2))
  );

  let bestCol   = ordered[0];
  let bestScore = -Infinity;

  for (const col of ordered) {
    const newState = dropPiece(state, col);
    if (newState.status === 'won') return col; // immediate win — take it
    const score = minimax(newState, depth - 1, -Infinity, Infinity, false);
    if (score > bestScore) { bestScore = score; bestCol = col; }
  }

  return bestCol;
}
```

- [ ] **Step 2: Replace the `maybeDoAIMove` stub with the real implementation**

Find:
```js
function maybeDoAIMove() {
  // Filled in Task 8 — placeholder for now
}
```

Replace with:
```js
function maybeDoAIMove() {
  if (gameState.mode !== 'hvai')           return;
  if (gameState.currentPlayer !== 'p2')    return;
  if (gameState.status !== 'playing')      return;

  aiThinking = true;
  renderPlayerIndicator(); // shows "AI thinking..."

  setTimeout(() => {
    const col = getAIMove(gameState);
    aiThinking = false;
    if (col !== null) handleMove(col);
  }, 400);
}
```

- [ ] **Step 3: Open `index.html` — verify Human vs AI works on all three difficulties**

- Start a game in **Human vs AI / Easy**: AI picks random columns. Should feel chaotic.
- Start a game in **Human vs AI / Medium**: AI makes reasonable defensive/offensive moves. "AI thinking..." shows briefly.
- Start a game in **Human vs AI / Hard**: AI plays strongly, often blocks winning threats. May take up to ~1s to move on larger boards.

Check console for errors. Verify the result screen shows "AI Wins!" when AI wins.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add minimax AI with alpha-beta pruning and three difficulty levels"
```

---

## Task 9: .gitignore + CLAUDE.md Update

**Files:**
- Create: `.gitignore`
- Modify: `CLAUDE.md`

- [ ] **Step 1: Create `.gitignore`**

```
.superpowers/
.DS_Store
Thumbs.db
```

- [ ] **Step 2: Update `CLAUDE.md` with how to run the game and project structure**

Replace the full contents of `CLAUDE.md` with:

```markdown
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
```

- [ ] **Step 3: Final end-to-end verification**

Open `index.html` and run through these flows:

1. **HvH game** → play until someone wins → "Player 1 Wins!" → Play Again → same board size
2. **HvH game** → Restart → returns to start screen
3. **HvAI / Hard** → play until AI wins or you win → result screen correct
4. **Change board to 5×4** → start game → 5-column 4-row board renders → win condition still 4 in a row
5. Run `runTests()` → `27 passed, 0 failed`

- [ ] **Step 4: Commit**

```bash
git add .gitignore CLAUDE.md
git commit -m "chore: add .gitignore and update CLAUDE.md with run instructions"
```

---

## Self-Review Notes

- All 5 spec sections covered: Overview ✓, Architecture ✓, Game State ✓, AI Engine ✓, UI Flow ✓
- `createBoard` from spec is implemented as part of `createInitialState` (board is created inline — no separate function needed per YAGNI)
- `lastPlaced` added to state shape (not in spec but required by drop animation)
- Hard AI uses alpha-beta at depth 7; medium uses plain minimax at depth 4 — matches spec exactly
- Win cells pulsing animation implemented via `.win-piece` CSS class — matches spec
- All color values match spec exactly: `#e94560`, `#00b4d8`, `#1a1a2e`, `#16213e`, `#0f3460`
