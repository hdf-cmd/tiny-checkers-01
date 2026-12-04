# tiny-checkers-01

A checkers (English draughts) engine in a single Python file, built for the
make.fun bounty "The strongest checkers engine in 4 KB of Python".

## How it plays

- Bitboard move generation over the 32 dark squares, with shift-based
  capture/step detection and depth-first multi-jump enumeration.
- Negamax alpha-beta search with principal-variation search, iterative
  deepening to a fixed node budget (never wall-clock based, so play is
  fully deterministic), a 2^19-entry transposition table, null-move
  pruning with an endgame guard, late-move reductions that respect
  killer moves and history scores, futility pruning at depths 1-2,
  killer-move ordering, and aspiration windows at the root.
- Capture extension at the horizon: a leaf position never has a pending
  capture, so forced sequences are always resolved. The root budget
  grows when the best move changes or the score drops between
  iterations.
- Evaluation: material with endgame scaling, piece-square tables,
  mobility, restricted mobility, runaway men, trapped-man penalties and
  capture threats, with draw contempt tuned for ladder play.
- The 40-ply no-capture draw and the 400-ply cap are modelled inside the
  search, including mate-distance scoring.

## How to run

The engine talks to the make.fun environment over HTTP:

```
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3 main.py
```
