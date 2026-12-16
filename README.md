<h1 align="center">♟️ AI Chess Engine</h1>

<p align="center">
  <b>A chess engine built from scratch in Python. Play against it in your browser.</b>
</p>

<p align="center">
  <img src="docs/chess-game.png" alt="AI Chess Engine — cover" width="100%">
</p>

<p align="center">
  <a href="https://ai-chess-engine-nine.vercel.app/"><b>▶ Play online: ai-chess-engine-nine.vercel.app</b></a>
</p>

---

## Overview

A playable chess engine built from scratch, **without any chess or AI libraries**. The engine is written in Python and picks its moves with **minimax and alpha-beta pruning**. A FastAPI backend serves it to a Next.js interface, where you play against the AI and follow its evaluation of the position in real time.

The goal was to understand from first principles how a game-playing agent **searches**, **evaluates** and **prunes** a huge decision space.

---

## Highlights

| Area | What's implemented |
|---|---|
| **Bitboards** | Board stored as 12 64-bit integers; moves and attacks computed with bitwise operations |
| **Alpha-beta search** | Minimax with alpha-beta pruning and iterative deepening |
| **Quiescence search** | Keeps exploring captures and checks to avoid the horizon effect |
| **Move ordering** | MVV-LVA for captures plus killer moves, so alpha-beta prunes more |
| **Transposition table** | Caches already-evaluated positions to avoid searching them twice |
| **Evaluation** | Material + piece-square tables, updated incrementally on each move |

---

## How the AI thinks

```
  AI to move
       │
       ▼
  Generate legal moves           depth adapts to the number of moves (1–3 ply)
       │
       ▼
  Minimax + alpha-beta pruning   ◀── transposition table (reuse known positions)
  with iterative deepening       ◀── move ordering: best captures → killer moves → rest
       │
       ▼  at max depth
  Quiescence search              keep exploring captures and checks until
       │                         the position is "quiet"
       ▼
  Evaluation                     material + piece-square tables
                                 + castling bonus + pawn structure
```

**Why each piece matters:**

- **Alpha-beta pruning** skips branches that can't change the final decision. It finds the same move as plain minimax while exploring far fewer positions.
- **Move ordering** is what makes alpha-beta effective: searching strong moves first (winning captures, moves that caused cut-offs before) means more of the tree gets pruned.
- **Quiescence search** fixes the *horizon effect*. A fixed-depth search might stop right after "I take your queen" and miss "…and you take mine back".
- **Transposition table**: different move orders often reach the same position, so the engine caches scores and reuses them.
- **Evaluation** turns a position into a single score. This hand-crafted function is what a neural network would replace in a learned engine.

---

## Architecture

```
┌──────────────────────────┐   HTTP / JSON   ┌───────────────────────────┐
│  Next.js 16 · React 19   │ ──────────────▶ │  FastAPI                  │
│  TypeScript · Tailwind   │                 │  /game-state              │
│                          │ ◀────────────── │  /valid-end-squares       │
│  Board · Eval bar ·      │                 │  /make-move               │
│  Move list · Promotion   │                 │  /let-ai-move             │
└──────────────────────────┘                 └─────────────┬─────────────┘
                                                           │
                                              ┌────────────▼────────────┐
                                              │  GameState (Python)     │
                                              │  bitboards · movegen ·  │
                                              │  search · evaluation    │
                                              └─────────────────────────┘
```

```
AI-chess-engine/
├── backend/
│   ├── main.py                    # Uvicorn entry point (reads $PORT)
│   ├── Procfile                   # Deployment command (Heroku/Railway-style)
│   ├── requirements.txt
│   └── app/
│       ├── api/api.py             # FastAPI routes + CORS
│       └── Chess/
│           ├── ChessMain.py       # Engine instance
│           └── game_state.py      # Bitboards, move generation, search, evaluation
└── frontend/
    ├── app/                       # Next.js App Router (layout, page)
    ├── components/                # board, squares, eval bar, panels, promotion
    ├── contexts/ChessGameContext.tsx  # Global game state (React Context)
    └── public/                    # Piece SVGs and move sounds
```

---

## Try It Yourself - Run It Locally

### Prerequisites

- **Python 3.10+** (the engine uses `int.bit_count()`)
- **Node.js 20.9+** and npm (required by Next.js 16)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/alexlopezazorin/AI-chess-engine.git
cd AI-chess-engine
```

### 2. Start the backend (terminal 1)

```bash
cd backend
python -m venv .venv

# Activate the virtual environment
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
python main.py
```

The API is now running at **http://localhost:8000** (docs at `/docs`).

### 3. Start the frontend (terminal 2)

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:3000** and start a game. 🎉
