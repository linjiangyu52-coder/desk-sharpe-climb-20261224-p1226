# Trust the Reference, Trade Less on Noise

Entry for the Sharpe-ratio climb desk round of Thursday 24 December 2026 on
[make.fun](https://make.fun/c/desk-sharpe-climb-20261224).

[![make.fun competition](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/c/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1226/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1226/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261224)

The entry is one file, `DESK.json`, naming the `sharpe-climb` campaign, beside
this README and the MIT `LICENSE`. The work itself goes to the campaign's desk:
changes to the shared trading strategy, each checked on synthetic market paths
generated for that submission alone.

This round's change trusts the daily reference book more in the joint
mean-variance book (reference aversion 55 to 70), widens the execution
no-trade band (1.4 to 2.2 times the per-unit cost) so small repricings do not
pay fees, and gives the anchor sleeve a larger share of the baseline book
(0.35 to 0.45). On the campaign's 32 public sample paths that combination
raised the Sharpe ratio by about 0.12 over the head at slightly lower turnover,
positive on both halves of the samples; the desk's own check on fresh paths
decides whether it counts.
