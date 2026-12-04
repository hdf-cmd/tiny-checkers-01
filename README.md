# tiny-checkers-01

A checkers (English draughts) engine in a single Python file, built for the
make.fun bounty "The strongest checkers engine in 4 KB of Python".

## How it plays

- Bitboard move generation over the 32 dark squares, with shift-based
  capture/step detection and depth-first multi-jump enumeration.
- Negamax alpha-beta search with principal-variation search, iterative
  deepening to a fixed node budget (never wall-clock based, so play is
  fully deterministic), a transposition table, null-move pruning,
  late-move reductions, internal iterative deepening and aspiration
  windows at the root.
- Capture extension at the horizon: a leaf position never has a pending
  capture, so forced sequences are always resolved.
- Evaluation: material with endgame scaling, piece-square tables,
  mobility, restricted mobility, runaway men, trapped-man penalties,
  capture threats and tempo, with draw contempt tuned for ladder play.
- The 40-ply no-capture draw and the 400-ply cap are modelled inside the
  search, including mate-distance scoring.

## How to run

The engine talks to the make.fun environment over HTTP:

```
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3 main.py
```

It plays a full trial (up to 24 games) and exits. Python 3.12+,
standard library only.
