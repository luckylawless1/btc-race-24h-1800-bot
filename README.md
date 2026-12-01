[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/luckylawless1/btc-race-24h-1800-bot/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/luckylawless1/btc-race-24h-1800-bot/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# Trend-Core + Dip-Sleeve Bot — 24h BTC Race

A bot for make.fun's ["Race a BTC trading bot live for 24 hours"](https://make.fun/bounty/btc-race-24h-20261201-1800) bounty ($100 USDC, 50 paid places). It trades Coinbase Wrapped BTC (cbBTC) on 1-minute bars with $1,000 of paper money.

## Strategy

The dev window trends up after an early dip, so the bot rides the trend with a trailing exit instead of churning on crosses, and keeps a small dip sleeve for choppy stretches:

- **Core (100% of equity)**: EMA 10/30 cross-up buys with all cash; exit all when the close falls 200 bps from the peak close since entry. On the dev window this buys once, just after the early dip bottoms, and holds through the day-long grind up.
- **Sleeve ($130 tranches)**: buys when the close stretches 20 bps or more below the fast EMA; sells when the close returns to within 5 bps of the fast EMA, when the tranche gains 35 bps, when it loses 50 bps, or after 60 bars.
- **No new buys after bar 1380**: the final hour leaves no time for a move to develop.

Fully deterministic: no clock, no randomness, no environment, no network.

## Run

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout via the vendored shim in `vendor/makefun-bars.ts` (byte copy of the kit's `sdk/makefun-bars.ts`, excluded from authorship counts per the kit RULES).

## Local results (kit grade-local, `--driver process`, run twice)

- **Net PnL: +$36.79** (36,785,826 quote units) — dev gate passed (PnL > 0)
- **7 trades filled, 0 rejected**, win rate 0.50, fees $1.13, max drawdown 1.94%, net PnL at 2x fees +$35.64
- Deterministic: two runs, byte-identical action logs (sha256 `7ce24d4e07fc504edecc0a4b035eb09aa2e451e41aca4dcf227e16775cffd6f5`)
- The bare grade-local `prize_eligible: false` is solely for transcript reasons (`no_transcripts` / `coverage_below_gate` / `cost_unpriced`) — resolved by the submission bundle.
- Kit baselines on the same dev window: buy-and-hold +$25.26, momentum +$29.67, ema-cross −$107.37, rsi-bollinger −$14.90, adx-momentum −$40.00, hold-cash $0.00.
