# Tiny Checkers Engine

A checkers engine in 4 KB of Python for make.fun's
`tiny-checkers-01-run-20261201`: iterative-deepening alpha-beta with a
transposition table, capture quiescence and a piece-square evaluation,
searching a fixed node budget per move (16,000 nodes) so play is fully
deterministic.

`main.py` is the whole engine (a `makefun compress` packing of the
readable `engine.py`, kept beside it uncommitted). It plays the house
ladder through the env at `MAKEFUN_ENV_URL`: `POST /game` serves the
game, `POST /move` plays one of the legal moves.

## Design

- 32-square array, precomputed diagonal neighbours and jump landings.
- Compulsory captures with full multi-jump generation; crowning ends
  the move, as the rules require.
- Negamax alpha-beta, TT keyed on the position bytes, capture-first
  ordering, quiescence to 10 plies, mate scores prefer faster wins.
- Evaluation: man 100 / king 260, advancement and centre piece-square
  terms; no clock, no randomness.

## Size

`main.py` is 2,589 bytes (limit 4,096); the whole snapshot is under
the 8,192-byte cap.
