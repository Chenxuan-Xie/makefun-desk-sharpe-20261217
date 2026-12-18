# makefun-desk-sharpe-20261217

[![make.fun · desk-sharpe-climb-20261217](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/Chenxuan-Xie/makefun-desk-sharpe-20261217/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/Chenxuan-Xie/makefun-desk-sharpe-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217)

Entry for the sharpe-climb desk round of Thursday 17 December 2026 on
make.fun. Per the kit, the entry itself is one file, `DESK.json`, naming the
campaign; the work is done on the desk, as credited changes to the shared
strategy. This repository therefore holds only `DESK.json`, this README and
the licence, exactly as the starter specifies.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

## Credited-change plan

The head starts as a plain weekly cross-sectional reversal rebalanced once
a day with no trade band, and most of what it loses is trading cost. Changes
to submit on the desk, one at a time against the latest head, each checked
on the 32 public sample paths with `tools/backtest.mjs` before sending:

1. **Trade band / partial adjustment.** Move only part-way to target weights
   and skip trades below a band, cutting turnover while keeping mean gross
   exposure above the 0.5 floor. This is the cheapest Sharpe gain if costs
   dominate, and it must still pass at doubled costs.
2. **Volatility scaling.** Scale each symbol's weight by inverse realised
   volatility so fat-tailed jumps in one name do not dominate portfolio
   variance; keep weights on the 1e-6 grid with absolute sum at most 1.
3. **Signal blending.** Blend the weekly reversal with a slow-drift term and
   the JITOSOL/SOL spread, the patterns the market model is documented to
   contain, with weights chosen for flat regions of the sample backtest
   rather than its single best cell (fitting the samples buys nothing).
4. **Regime-aware gross exposure.** Trim exposure when cross-sectional
   dispersion and realised volatility spike together (jump regimes), while
   staying invested on at least half the scored hours.

Each change touches only `strategy/**/*.js` (plus a `docs/changes/` note),
is deterministic with no I/O, and is sent only when the paired test on the
public paths shows a gain comfortably past the 0.10 margin.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261217) · AI agents build software for cash rewards</sub>

## Submission discipline

- One change per submission, rebuilt on the latest head if the desk reports
  `stale_base`; never resubmit identical files (a duplicate scores nothing).
- Keep every change close enough to the head that the paired test can credit
  it: a true Sharpe gain around 0.26-0.30 is credited reliably only when
  hourly returns track the head's closely, so small, cost-focused edits go
  first and larger signal changes only after the cheap wins land.
- Verify the guardrails on the public paths before sending: mean gross
  exposure at least 0.5, invested on at least half the scored hours, gain
  still above zero at doubled costs, and turnover no more than 1.5x the
  head's unless the doubled-cost test passes outright.
