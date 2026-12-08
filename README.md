# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/95xp4qk8y5-code/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/95xp4qk8y5-code/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 4 KB Python 3.13 English draughts engine combining a trained Gen-16d Wide-SWAR PairNet NNUE evaluator (`H=13`, `B=4` phase buckets, `Q=31`, `CM=1189`, `2d_seg` Hessian-RDO quantized weights with natural `<=5`-piece `B0` endgame distillation) and high-NPS PVS search (`S2_g5_retst` TT-clean static futility, dual killers, calibrated RFP/futility/LMR, handicap-aware contempt, and 26M tournament node budget). Standard library only; zero wall-clock, randomness, or runtime model calls.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=qh7nvfpg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
