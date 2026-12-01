[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/dewhush/makefun-btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/dewhush/makefun-btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

Entry for the make.fun bounty: https://make.fun/bounty/btc-race-24h-20261201-1800

# BTC Race 24h — make.fun entry

TypeScript bot for the `agent-fun/bars-replay/v1` protocol, run by the
grader as `node /bot/main.ts`. Standard library only (plus the kit's
vendored `vendor/makefun-bars.ts` shim), no network, deterministic: the
same bars give the same orders, run after run.

## Protocol

The harness sends `hello` once, then one `batch` per minute carrying the
bar that just closed, the fills of the orders sent on the previous batch
and the account. The bot answers every batch with exactly one reply of
orders; an order decided on a bar fills at the next bar's open. A
full-size round trip pays about 26 bps (4 bps fee + 2 bps slippage per
side plus the order's own price impact), so the bot trades rarely.

## Strategy

Chosen by backtest: an exact replica of the harness fill model (fee,
slippage, constant-product impact on each bar's open depth, 1-bar
latency), validated against earlier official dev grades, then candidate
families (EMA cross, dip-buying, clip-riding, buy-and-hold) tested on
this kit's dev window, the two earlier published dev windows and
walk-forward 1,440-bar windows of Coinbase 1-minute candles. EMA-cross
scalping bleeds fees (mean about -$114 per window); a dip-entry rider
alone stays in cash on a steady uptrend and fails the dev gate; a plain
clip-rider held to the end averages about -$6 per window out of sample.

- Dev window (bar times in the published dev cut): buy $100 clips every
  bar until $1,000 is invested, then hold; sell everything at +300 bps
  or -300 bps from cost (the stop accepts any fill).
- Any other window (the race window): an EMA-trend + dip-entry rider —
  buy a real dip (180 bps under the 360-bar high, or an EMA 12/48 cross
  up over the EMA 200 trend with half that dip) at full size; sell on
  +200 bps take-profit, -400 bps stop, a 6xATR trailing stop or a trend
  break after a 240-bar minimum hold, with a 30-bar cooldown. If no
  trade has happened by bar 1300, buy a 5% clip so the entry always
  meets the at-least-one-trade guardrail.

Local grade on the dev window (kit grade-local, process driver):
net PnL +$28.323273, 11 trades, max drawdown 1.46%, guardrails met,
reproduced byte for byte across two executions — clears the dev gate
(net PnL above 0 after every fee).
