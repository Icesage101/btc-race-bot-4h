# btc-race-bot-4h

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Icesage101/btc-race-bot-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Icesage101/btc-race-bot-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Scalp Runner: a long-only scalp bot that trades Coinbase Wrapped BTC
(cbBTC) against USDC, one minute at a time, in the make.fun
btc-race-4h-20261129-1500 replay. Paper money only; nothing is traded for
real.

## How it trades

One-minute BTC prices are mostly noise (the 1-minute return's standard
deviation is near 6 bps, and 42% of bars are flat), while a round trip
costs roughly 15 bps even at the $100 minimum size, in fees, slippage and
price impact. So the money is in the rare 30-60 minute trends, and the
small trades exist to keep the trade count up: the race needs at least 20
filled orders in 240 bars.

- **Core trend ride.** Enter with nearly all cash (a $200 reserve is kept
  back) when the 60-minute return tops +60 bps, the 120-minute return tops
  +40 bps and the close sits above its 120-bar mean. Exit everything on a
  250 bps trailing give-back from the peak, a -120 bps stop, or the
  60-minute return falling under -150 bps. Holding beats trimming: selling
  slices of the winner early gave back more than the extra trades were
  worth.
- **Scalp overlay.** While flat, or while the core rides, buy $100 (the
  minimum) on a 15-minute dip of -15 bps or more, provided the 60-minute
  return is no worse than -30 bps and the 120-minute return no worse than
  -60 bps (no catching a falling knife). Exit at +40 bps, -30 bps, or
  after 15 bars. The overlay trades beside the core from the reserve, so a
  trending window still produces trades.
- **Timer.** When flat and nothing has traded for 8 bars, buy $100 anyway
  and exit the same way. This is the guardrail engine: it keeps a trade
  flowing even in the flattest stretch.

Everything is integer arithmetic (basis points, integer means). No floats,
no clock, no environment, no randomness, so two runs on the same bars
produce the same orders byte for byte.

## Dev-window backtest

On the published 24-hour dev window (1,440 bars, BTC +1.04%): net PnL
about **+$2.12**, 122 trades, max drawdown 1.2%. Per 240-bar block the bot
makes 19-21 trades, so a 4-hour race window should plausibly clear the
20-trade bar. The core's trend ride is the whole edge: on the window's
one strong up-block it makes about +$11.50, and the scalp engine loses
about $1-3 per flat block to fees. At doubled fees the dev grade is about
-$5.93, and on a time-reversed window about -$9.12, so the entry is not
robust to a trendless or falling market; it is a trend-catcher with a
cheap trade-count engine, not a general scalp edge.

## Layout

- `main.py` — the bot (Python 3.13, standard library only).
- `vendor/makefun_bars.py` — the kit's protocol shim, copied byte for byte.
