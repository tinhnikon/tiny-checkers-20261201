# Tiny Checkers 4KB Engine (`tiny-checkers-01-run-20261201`)

A deterministic, 32-bit bitboard English Draughts (8x8 checkers) engine written in pure Python 3.13 standard library, packed cleanly within the 4,096-byte single-file limit (`main.py`).

## Technical Architecture
- **32-bit Bitboard State `(bp, wp, k)`** with O(1) bitwise shift capture-mover detection (`get_cap_bits`), exact multi-jump recursion, and immediate crowning termination.
- **Deterministic Fixed-Node Search** (never reads wall clock; 100% replay-identical):
  - Iterative Deepening + Principal Variation Search (PVS) + Alpha-Beta Pruning
  - Late Move Reductions (LMR), Depth-1 Futility Pruning, Forced-Move Extension
  - Compulsory-Capture Quiescence Search (eliminates tactical horizon blunders)
  - Exact Transposition Table + Killer Move & History Heuristics
- **Domain Evaluation**:
  - Dynamic midgame/endgame King valuation, piece-square tables, back-row bridge guard, center control, bitwise mobility
  - Trade-down & endgame King Mop-Up Manhattan distance when ahead; double-corner defense & 40-ply no-capture draw seeking when playing down material (handicap odds levels)
- **Zero-Overhead Persistent HTTP Keep-Alive** via `http.client.HTTPConnection`.

## License
MIT
