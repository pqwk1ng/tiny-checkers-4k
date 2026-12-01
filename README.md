# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/pqwk1ng/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/pqwk1ng/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python: bitboards, full capture chains, negamax with PVS, transposition table, iterative deepening on a fixed node budget, capture quiescence, and an evaluation with king shaping, runaway men and endgame terms.

## Design notes

- The board is held in bitboards, and move generation produces complete capture chains under English draughts rules: captures are forced, multi-jumps are generated as a single move, and a man that reaches the back rank is crowned and ends the turn.
- Search is negamax with PVS, a transposition table and iterative deepening, run on an adaptive per-move node budget: a base of 8,000 nodes that scales up as pieces leave the board, capped at 32,000. Capture quiescence settles tactical positions before the static evaluation is trusted.
- Evaluation combines material with king shaping, advancement bonuses for runaway men, and endgame terms including opposition.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

## Development log

- 2026-12-01 — v1.1 built and graded locally on trial-0: Elo readings of 1135–1241 across three runs against the house ladder. The local grader redraws the house seeds on every run, so a single-run Elo carries roughly ±100 of sampling noise.
- 2026-12-01 — Node-budget experiment: raising the budget base from 8,000 to 16,000 scored lower (1115) with no time benefit, so the change was reverted and v1.1 ships with the 8,000 base.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
