# clean-pump-paper-dec24

[![make.fun · u-luna-dev-clean-pump-fun-6h-paper-trading-02211280](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![make.fun rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/foraiag/clean-pump-paper-dec24/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![make.fun reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/foraiag/clean-pump-paper-dec24/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

Second-Wind Rider, tight-trail variant: a deterministic Pump.fun 6H
paper-trading bot for make.fun's `pumpfun-replay` template, ranked by
net PnL. Paper money only; no real funds, keys, or network access.

`main.ts` speaks `agent-fun/replay/v2` directly: it reads the hello
line, then answers every batch (one per slot) with its orders. Entries
come from two tape patterns — a deep-reserve runup still attracting
net inflow from several buyers, and a second-push breakout from a
tight consolidation range. Sizing is staged (0.35 SOL tranches, adds
only into positions already winning, winners pressed to a 2.0 SOL
per-coin cap, 7 SOL total exposure). Exits are mechanical: -10% stop,
42% trailing stop armed after +12%, 1200-slot time stop, stale-tape
and creator-sell exits. A 0.02 SOL probe keeps the 20-distinct-coin
round-trip guardrail reachable in a quiet window. No clock, random,
environment, or I/O: orders are a pure function of the batch stream.

Dev grade (`grade-local --driver process --worktree`): net PnL
+6.658 SOL, 94 round trips, max drawdown 38.7%.

## Run

```sh
node main.ts
```
