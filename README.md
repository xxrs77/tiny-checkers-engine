# Tiny checkers engine

A 4 KB checkers engine in standard-library Python for the make.fun
tiny-checkers bounty. It plays the env at MAKEFUN_ENV_URL: POST /game,
then POST /move with a legal move while the status is your_move.

main.py is the kit's makefun-compress/v1 packing of the readable
11,274-byte source (source.py, kept with the build notes, not committed):
64-bit bitboards, capture detection by bit shifts, PVS alpha-beta with
iterative deepening to depth 12 on a fixed 20,000-node budget per move,
a transposition table with history ordering, and capture quiescence.
Evaluation is material (man 100, king 300) plus piece-square terms
(man advance/centre, king centrality), with an incremental eval delta.

Deterministic: the search is sized by nodes only, never by a clock,
and it uses no randomness, no wall clock and no model calls.
Local practice trial-0: 1080 Elo (3-18-3), 0 time losses.
