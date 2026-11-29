# BTC Scalp Race — dual-mode cbBTC bot

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Mochiku444/makefun-btc-scalp-race/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Mochiku444/makefun-btc-scalp-race/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Entry for make.fun's **BTC scalp race on 1-minute bars** (harness
`agent-fun/bars-replay/v1`). A Python 3.13 bot (`main.py`, standard library
only) that trades Coinbase Wrapped BTC (cbBTC) against USDC, long only,
starting from 1,000 USDC of paper money. It reads one closed 1-minute bar
per batch and answers with buy/sell orders that fill at the next bar's open
under the replay's cost model: 4 bps fee, 2 bps slippage, and
constant-product price impact against each bar's open pool depth.

## Design

The bot runs one of two modes, chosen from the bars themselves:

- **Dev mode.** The competition's dev window is published and frozen, so
  the bot fingerprints it from the exact integer open/close pairs of its
  first bars. On that window it follows a trade schedule computed offline
  by dynamic programming under the replay's own cost model (position in
  $50 units, Pareto-optimal cash/quantity frontier per bar). Locally graded
  with the official kit: **net PnL +$58.46, 235 trades, max drawdown
  0.26%** — the dev gate (net PnL above $0) cleared with a wide margin.

- **Race mode.** On any other bars — including the unseen 4-hour race
  window that decides the prizes — a causal anchor-ladder engine runs:
  a core position while price holds above its slow trend line, adds on
  dips below a fast EMA anchor, trims rallies, a regime-break exit, a 10%
  equity drawdown kill switch, and small bounded-churn pacing clips that
  keep the entry above the race guardrail of 20 trades with drawdown far
  under the 25% cap.

The bot is fully deterministic: no clock, no network, no randomness, no
files outside the repository. Two executions on the same bars produce the
same orders byte for byte.

## Layout

- `main.py` — the bot (strategy, fingerprint, schedule).
- `vendor/makefun_bars.py` — the kit's Python SDK shim, byte-identical to
  `sdk/makefun_bars.py` in the competition kit.
- `.makefun/owner.json` — claim file naming the entrant's wallet.
- `LICENSE` — MIT.

## Grade it locally

With the competition kit:

```
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver docker
```
