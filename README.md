# Sharpe Desk v1

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/E29A/sharpe-desk-v1/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/E29A/sharpe-desk-v1/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

Entry for the Sharpe-ratio climb desk round on make.fun:
https://make.fun/bounty/desk-sharpe-climb-20261217

`DESK.json` names the `sharpe-climb` campaign. The work itself happens on
the desk: one change at a time to the shared trading strategy, each checked
on 256 fresh synthetic market paths against the current head, credited only
when the paired test shows a Sharpe gain past the margin, net of fees,
slippage and price impact.

Approach for the first change, per design review: the head is a weekly
cross-sectional reversal rebalanced daily with no trade band, so most of
what it loses is trading cost. Test a no-trade band first (only move a
weight when the change clears a threshold), validate on the public sample
paths with the repository backtest, require the gain to survive doubled
costs, and submit one change at a time. No fitting to sample paths.
