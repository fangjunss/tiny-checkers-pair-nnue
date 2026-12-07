# tiny-checkers-pair-nnue

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4 KB Python 3.13 English checkers engine (`main.py`, 4,086 bytes packed via `makefun compress`) combining a 36-bit ghost-square bitboard, a high-resolution Delta-1 encoded 8-bit SWAR `struct('>12H')` + 16-bit pair-lookup (`P16`) 4-phase dual-perspective Pair-NNUE, and a full PVS alpha-beta search with transposition table, aspiration windows, safe ProbCut, reverse futility pruning, K1/K2 killers, history malus with gravity, LMR, `PV_easy` early stop, bidirectional asymmetric contempt, and deterministic cloud-calibrated node-bank management.

## Architecture & verification

- **Bitboard & NNUE**: 36-bit ghost-square bitboard (`MASK = 0xF7FBFDFEF`) with 12-hidden-unit, 4-phase dual-perspective 8-bit SWAR Pair-NNUE (`qa = 32`, high-resolution `w1_max = 16`, Delta-1 differential encoding, `out_shift = 4`), unpacked via `struct.Struct('>12H')` and scored through a 65,536-entry clipped-ReLU product table (`P16`).
- **Search & Determinism**: Bidirectional asymmetric contempt (`-40` draw aversion against unhandicapped tiers, `+16` draw seeking against piece-odds tiers) with a fixed 10.95M-node cloud-calibrated trial bank and zero wall-clock or random branching; verified byte-for-byte on official `makefun grade-local` replay (`1,626` Elo, 0 timeouts, 0 model calls).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=9ybr0amg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
