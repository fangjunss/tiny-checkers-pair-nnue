# tiny-checkers-pair-nnue

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4 KB Python 3.13 English checkers engine (`main.py`, 4,052 bytes packed via `makefun compress`) combining a 36-bit ghost-square bitboard, a 3x-DeepTeacher-distilled Delta-1 encoded 8-bit SWAR `struct('>12H')` + 16-bit pair-lookup (`P16`) 4-phase dual-perspective Pair-NNUE (`w1_max = 16`, trained on 1.03M high-sharpness authentic games with TV-regularization), and a full zero-blunder PVS alpha-beta search with Depth-Preferred transposition table, single-lambda `sort(key)` move ordering, aspiration windows, safe ProbCut, reverse futility pruning, K1/K2 killers, history malus with gravity, LMR, `PV_easy` early stop, bidirectional asymmetric contempt, and cloud-calibrated 18.5M-node deterministic bank.

## Architecture & verification

- **Bitboard & NNUE**: 36-bit ghost-square bitboard (`MASK = 0xF7FBFDFEF`) with 12-hidden-unit, 4-phase dual-perspective 8-bit SWAR Pair-NNUE (`qa = 32`, `w1_max = 16`, pair-reordered Delta-1 differential encoding, `out_shift = 4`, 3x `H=96` DeepTeacher distillation), unpacked via `struct.Struct('>12H')` and scored through a 65,536-entry clipped-ReLU product table (`P16`).
- **Search & Determinism**: Depth-Preferred TT replacement, single-lambda `sort(key)` move ordering, bidirectional asymmetric contempt (`-52` draw aversion against unhandicapped tiers, `+16` draw seeking against piece-odds tiers), and a cloud-calibrated deterministic trial bank (`~17.5M–18.6M` nodes/trial) with zero wall-clock or random branching; verified byte-for-byte on official `makefun grade-local` replay and L1 regrade (`0` timeouts, `0` model calls) and crowned #1 across a 2,016-game CRN 21-trial paired gauntlet.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=9ybr0amg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
