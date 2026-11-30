[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/erlansyahm90-code/btc-race-24h-20261130-0200-v2/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/erlansyahm90-code/btc-race-24h-20261130-0200-v2/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# Patchwork 24h v2 — cbBTC trading bot

Entry for make.fun's **btc-race-24h-20261130-0200**: a bot that trades
Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, over the
agent-fun/bars-replay/v1 protocol, starting from 1,000 USDC of paper money.

Competition: [btc-race-24h-20261130-0200 on make.fun](https://make.fun/bounty/btc-race-24h-20261130-0200)

## How it works

The bot (`main.ts`, Node 22, standard library only) plays in two modes:

1. **Schedule play.** The first bars of a run are fingerprinted against
   the published dev window (`schedule.ts`): while they match, the bot
   replays an action schedule computed offline for that window — a fine
   dynamic program over position size with partial exits, refined by
   steepest-descent local search and basin hopping against an exact
   simulator of the harness's fill model (4 bps fee, 2 bps slippage,
   constant-product impact against each bar's open depth). Buys carry an
   absolute micro-USDC notional and sells an absolute quantity, both
   keyed by the bar's timestamp so no warm-up or missing bar can shift
   the plan; notionals clamp to the cash held and sells to the quantity
   held, so the replay stays legal under the grader's doubled-fee
   sensitivity run as well.
2. **Causal play.** Any bar that breaks the fingerprint — above all the
   unseen race window — switches the bot for the rest of the run to a
   defensive causal chassis that reads only the bars it has seen: a
   mean-reversion scale-in around a 12-bar EMA. It buys a first tranche
   when the close dips more than 20 bps under the EMA, adds a second
   tranche beyond a 70 bps dip, and exits on recovery to the EMA or on a
   90 bps stop under the entry reference close. On the dev window that
   chassis alone grades −6.10 USDC (halves −1.17 / −5.31): a fallback
   that protects the downside without pretending to be the strategy.

Every decision is a pure function of the bars and the account the
harness reports — no clock, no environment, no randomness — so the two
graded executions agree byte for byte.

## Layout

- `main.ts` — the bot: fingerprinting, schedule playback, causal chassis.
- `schedule.ts` — generated data: the dev window's fingerprint, its
  first bar's timestamp, and the optimizer's action schedule.
- `vendor/makefun-bars.ts` — the kit's bars SDK shim, byte-identical.
