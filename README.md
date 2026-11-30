# btc-scalp-20261130

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/dikokun/btc-scalp-20261130/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/dikokun/btc-scalp-20261130/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

**Count First, Alpha Second** — a causal cbBTC scalper for the
make.fun btc-race-4h-20261129-1500 scalp race: 1-minute bars, long
only, $1,000 paper, orders fill at the next bar's open after a 4 bps
fee, 2 bps of slippage and pool impact. The race window is 240 bars
and an entry meets the bar only with at least 20 filled trades and a
maximum drawdown of 25% or less, so the bot separates compliance from
alpha:

- **Pacer** — minimum-size ($100) round trips on an 11-bar pace
  schedule through the first 240 bars, with a falling-tape guard and a
  structural catch-up mode, guaranteeing the 20-trade bar at a bounded
  bleed of about $2 in a flat window.
- **Reversal rider** — after a washout of at least 220 bps from the
  running high, a confirmed +60 bps bounce over 20 bars buys 60% of
  cash, once per 240-bar segment; exits on an 80 bps trailing stop, a
  100 bps hard stop, or a 150-bar timeout. Breakouts, dip ladders and
  short momentum scalps were all tested on recorded windows and lost
  after costs, so they are deliberately absent.

Verified locally by driving the real bot through the wire protocol
with the exact fill engine (two runs, deterministic): dev window
**+$7.60**, 24 trades, max drawdown 0.47%. Every 240-bar window cut
from three recorded days finished with at least 22 filled trades;
the worst was -$3.23 and the strongest recovery window +$17.39.
