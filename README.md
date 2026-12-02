# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/upinhuy/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/upinhuy/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Drift Rider Stocks: a two-tier momentum bot that trades the tokenized US stocks NVDAX, QQQX, SPYX and TSLAx on 1-minute on-chain prices, with $1,000 of paper money, for the highest net PnL on the 24-hour race window.

## Strategy

One-minute moves in these pools are tiny (1–9 bps stdev) while a full round trip costs ~36–42 bps (10 bps fee + 5 bps slippage each way, plus pool impact), so the bot never scalps. It rides multi-hour trends instead:

- **Strong tier** — 60-minute return above +100 bps: buy 25% of equity in two tranches (12.5% on the signal, 12.5% more one bar later if the 60-minute return is still above +100 bps). The add has to be immediate: the 60-minute window rolls on, so a 20-bar delay usually finds the signal already faded.
- **Medium tier** — 60-minute return above +50 bps while the 240-minute return is also above +50 bps: buy 12.5% of equity. The longer trend has to agree, so the bot trades steadier grinds instead of chasing one-hour noise.
- **Three-stage scale-out exit** — on trend reversal (60-min return below −20 bps) or a 250 bps pullback from the position's peak, sell a third; sell the next third when the 15-minute return confirms the reversal (below −10 bps), the 60-minute return falls below −60 bps, or 30 minutes pass; sell the rest on the same confirmation.
- **Cooldown** — after a position is fully sold, the bot waits 60 bars before re-entering the same symbol, so it cannot buy the top, get stopped out, and buy the top again in a loop.
- **Guards** — no new entries while equity is more than 3% below its peak, and no fresh entries in the last 60 bars (a position opened that late has no time to earn back its round-trip cost before the final flatten). Long only, at most one position per symbol, never more than 50% of equity in one asset.

Local dev-window grade (frozen 24h window in the kit): net PnL about +$6.5, 26 trades, max drawdown about 0.8% — comfortably through the dev gate (net PnL > $0) and the 20-trade / 25%-drawdown guardrails. Parameters were chosen in the middle of a robust plateau (sensitivity check: varying each key parameter ±25% keeps the dev grade profitable with 20+ trades in 24 of 24 variants), not tuned to a single best dev number.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (NDJSON: hello, one batch per minute, then done) via the vendored SDK shim in `vendor/makefun-bars.ts`. It is fully deterministic: every decision comes from the bars already seen — no network, no wall clock, no randomness, no files outside the repository. Node 22 standard library only.

---

<sub>Entered on [make.fun](https://make.fun/?ref=hv9zk8y5&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
