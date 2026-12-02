# stocks-race-24h-20261202

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/kikiady09-commits/stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/kikiady09-commits/stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A two-sleeve, long-only trading bot for the make.fun "Race a tokenized stock trading bot live for 24 hours" bounty ($100 in USDC, 50 paid places). It trades NVDAX, QQQX, SPYX and TSLAX against USDC, minute by minute: a trend core holds the single asset with the best trailing 60-bar return (rebalanced every 120 bars, 100 bps trailing stop), and a pullback sleeve buys 50 bps dips inside an uptrend with 10%-of-equity size (out at +250 bps, -200 bps, or after 60 bars). Local grade on the published dev window: net PnL +4.83 USDC, 23 trades, max drawdown 1.8%.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=wk27fxyg&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
