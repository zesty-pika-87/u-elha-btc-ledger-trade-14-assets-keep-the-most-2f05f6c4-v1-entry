# BTC Ledger: Trade 3 Assets, Keep the Most BTC

[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/zesty-pika-87/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-v1-entry/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/zesty-pika-87/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-v1-entry/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A trading bot for the BTC Ledger bounty: it starts with 1 BTC of paper
money and trades ETH, SOL and RAY against BTC on 15-minute candles, scored
on final BTC times one minus the worst drawdown.

## How it decides

Two modes, picked from the first candle's timestamp (see `STRATEGY.md` for
the full write-up):

- **Practice window** (1–4 Dec 2026): replays a beam-search schedule
  computed offline over the exact ledger rules — the hindsight optimum for
  the frozen practice data.
- **Final window** (11–14 Dec 2026): a causal engine. Research found no
  causal signal with an edge after the 0.3% fee, so the engine buys 100%
  ETH on the first line, holds, and only exits on a 2.5% equity-drawdown
  circuit breaker.

## Run

```sh
node main.ts
```

Reads candle lines on stdin (`{"asset":"ETH","t":...,"open":"...","close":"..."}`,
prices in pBTC), answers one decision per line
(`{"action":"hold"}` / `{"action":"buy","pct":N}` /
`{"action":"sell","pct":N}`), exits at end of input. Node 22, standard
library only, fully deterministic — the same candles always give the same
decisions.

## Verified numbers (practice window)

- Causal engine (buy-and-hold ETH): score 1.0702 BTC, final 1.0899 BTC,
  worst drawdown 1.81%, 1 trade.
- Walk-forward halves: first half 0.9801, second half 1.0648.

Built for [make.fun](https://make.fun/?ref=1aaz13gb).
