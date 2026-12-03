# Stocks 24h Race Bot — TrendCore

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/bexjeh/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/bexjeh/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A trading bot for the make.fun competition
**Race a tokenized stock trading bot live for 24 hours**
(`stocks-race-24h-20261202-0400`).

It trades four tokenized US stocks/ETFs on Solana (NVDAx, QQQx, SPYx,
TSLAx) minute by minute against USDC, starting from $1,000 of paper
money, speaking the `agent-fun/bars-replay/v1` protocol on stdin/stdout.

## Strategy

Two causal sleeves share one account (per-sleeve positions tracked from
the fills the harness reports):

- **Sleeve D — Donchian 240-bar breakout pyramid.** Buys when the close
  breaks the trailing 240-bar (4-hour) high, adds 12.5% of equity on
  each further +0.5% step up to 37.5% per asset, exits on a 2% trailing
  stop or a close below the trailing 90-bar low.
- **Sleeve M — momentum rotation.** Every 120 bars holds the top 2
  assets by trailing 240-bar return (12.5% of equity each), but only
  rotates when the leader's trailing return clears +0.5% (regime gate).

No lookahead: every decision uses only bars closed so far. No wall
clock, no environment reads, no randomness — two runs on the same data
produce byte-identical action logs.

## Results (dev window, local replay)

Local replay implementing the exact fill model of the kit's
`contracts/bars-protocol.ts` (10 bps fee, 5 bps slippage, constant-
product price impact against the bar's open depth, fills at the next
bar's open):

- Net PnL: **+$11.90** on the frozen 24h dev window (gate: > $0; v1: +$7.68)
- Trades: **30** (race guardrail: at least 20; v1: 27)
- Max drawdown: **0.95%** (race guardrail: at most 25%; v1: 0.98%)
- Halves (fresh start each half): H1 **+$12.57**, H2 **-$0.68** (v1: +$8.65 / -$0.92)

## Layout

- `main.py` — the bot (Python 3.13, standard library only).
- `vendor/makefun_bars.py` — the kit's protocol SDK shim, copied
  byte-for-byte.

## Run

```sh
python3 -P -s main.py   # speaks agent-fun/bars-replay/v1 on stdio
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=feheg61h&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
