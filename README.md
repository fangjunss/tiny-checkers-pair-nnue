# tiny-checkers-pair-nnue

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fangjunss/tiny-checkers-pair-nnue/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4 KB Python 3.13 English checkers engine combining a 36-bit ghost-square bitboard, SWAR big-int 4-phase dual-perspective Pair-NNUE (quantized from 3 generations of self-play), and a full PVS alpha-beta search with transposition table, aspiration windows, safe ProbCut, reverse futility pruning, razoring, history malus with gravity, LMR, and deterministic node-bank management.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=9ybr0amg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
