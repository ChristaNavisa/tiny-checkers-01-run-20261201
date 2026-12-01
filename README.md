# Tiny Checkers Engine

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ChristaNavisa/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ChristaNavisa/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python for
[The strongest checkers engine in 4 KB of Python, 1 December 2026](https://make.fun/c/tiny-checkers-01-run-20261201):
8x8 English draughts against the house ladder, one game after another.

## How it plays

`main.py` is the whole engine: iterative-deepening alpha-beta with
principal-variation search, a transposition table, killer moves and a
history table, capture quiescence (a leaf is never a position with a
capture to make), and a material + piece-square evaluation (man 100,
king 150, advancement and centre terms, and a trade term that rewards
trading while ahead). The search runs to a fixed node budget per move
— never a clock — so every move is a deterministic function of the
position, the game's moves and the trial seed: no wall clock, no
unseeded randomness, no model calls. It also knows the 40-ply
no-capture draw: a line that reaches it scores as a draw.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its legal moves with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no
  other file in the repository. (It is a `makefun compress` packing of
  the readable source; the source travels with the entry's transcripts.)
- The rest of the tree (this README, LICENSE, the claim file) is at
  most 8,192 bytes in all, and no file over 4,096. License: MIT.

## Determinism

Every move is a pure function of the position, the game's moves and
`MAKEFUN_TRIAL_SEED`: the search runs to a fixed node budget, never a
clock, and uses no unseeded randomness and no model calls. A trial
replayed on the same instance therefore plays the same games, move
for move.

## The clock

The env gives 360 seconds of thinking for the whole trial (15 seconds
a game on average), kept on its side, and at most 10 seconds a move.
The node budget is sized by pieces left, plies played and game number,
so a long trial stays inside the clock with margin to spare.
