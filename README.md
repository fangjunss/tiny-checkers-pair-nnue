# tiny-checkers-pair-nnue

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4 KB Python 3.13 English checkers engine (`main.py`, 4,094 bytes packed via `makefun compress`) combining a 36-bit ghost-square bitboard, an 8-bit SWAR `struct('>12H')` + 16-bit pair-lookup (`P16`) 4-phase dual-perspective Pair-NNUE (quantized from 4 generations of self-play with EGTB distillation), and a full PVS alpha-beta search with transposition table, aspiration windows, safe ProbCut, reverse futility pruning, razoring, K1/K2 killers, history malus with gravity, LMR, `PV_easy` early stop, and deterministic cloud-safe node-bank management.

## Architecture & verification

- **Bitboard & NNUE**: 36-bit ghost-square bitboard (`MASK = 0xF7FBFDFEF`) with 12-hidden-unit, 4-phase dual-perspective 8-bit SWAR Pair-NNUE (`qa = 32`, `w1_max = 12`, `out_shift = 4`), unpacked via `struct.Struct('>12H')` and scored through a 65,536-entry clipped-ReLU product table (`P16`).
- **Determinism**: Fixed 10.8M-node cloud-safe trial bank with zero wall-clock or random branching; verified byte-for-byte on official `makefun grade-local` replay (~89s local think time, 0 timeouts, 0 model calls).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=9ybr0amg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
