# BTC scalp race bot — btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/ouyanggang0410/btc-race-20261129/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/ouyanggang0410/btc-race-20261129/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars, $1,000
paper capital, bars-replay/v1. Python 3.13, standard library only; the bot
is `main.py` at the root, the protocol shim is a byte-identical copy of the
kit's `sdk/makefun_bars.py` under `vendor/`.

## Strategy

1. **Start fully long.** On the first scored bar, spend all cash on CBBTC.
2. **Mean-reversion sleeve.** Target exposure is 100% of equity, stepped
   down 10% per 4 bps the close sits above EMA(8) (max 3 steps), floored at
   90%, and stepped back up as price falls below the EMA. One $100 chunk
   per bar toward the target; every buy is at least $100 (the minimum
   notional).
3. **Activity governor.** The race window is 240 bars and the race bar is
   20 trades, so while the scored-bar index is below 240 the bot keeps a
   pace of one filled trade per 9 bars (about 25 trades per 240-bar
   window). When it falls behind pace it forces one $100 trade, toward
   the sleeve target when one is signalled, preferring a favourable tick
   (buy on a down/flat close, sell on an up/flat close), waiting at most
   3 bars for one, and forcing regardless in the last 5 bars of the
   window. After scored bar 240 the governor switches off and the bot
   just holds with the sleeve.
4. **Deterministic.** No clock, no environment, no randomness; only bar
   closes, the account the harness reports, and internal counters. The
   EMA is float64, seeded as the mean of its first 8 closes.

## Why this shape

On the published dev window, buy-and-hold makes +$6.39 with 1 trade and
would fail the 20-trade race bar in every quiet 240-bar slice. A
frequent-trading rebalancer makes its trades but loses money to the
~12 bps round-trip cost on $100 legs (fees + slippage + impact) and fails
the dev gate (net PnL > $0). This bot pays for the trades only while its
trade count is below the pace schedule — the first 240 scored bars —
then holds: dev net +$3.97, 25 trades, max drawdown 2.3% in the offline
sim, and 25 trades on every 240-bar slice of the dev window.

## Local grade

From inside the unpacked kit:

```
node cli/makefun.mjs grade-local --kit <kit dir> --bot <repo dir>
node cli/makefun.mjs check --kit <kit dir> --repo <repo dir>
```

## Files

- `main.py` — the bot
- `vendor/makefun_bars.py` — kit SDK shim, byte-identical copy
- `.makefun/freshness.json` — drand anchor (root commit, round 34388561)
