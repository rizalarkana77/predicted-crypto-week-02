# Nusantara Steady Crypto — predicted-crypto-week-02

[![make.fun · predicted-crypto-week-02](https://make.fun/badge/predicted-crypto-week-02.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![rank](https://make.fun/badge/predicted-crypto-week-02/rizalarkana77/predicted-crypto-week-02/rank.svg)](https://make.fun/bounty/predicted-crypto-week-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)
[![reward](https://make.fun/badge/predicted-crypto-week-02/rizalarkana77/predicted-crypto-week-02/reward.svg)](https://make.fun/bounty/predicted-crypto-week-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02)

Entry for the make.fun bounty
[predicted-crypto-week-02](https://make.fun/bounty/predicted-crypto-week-02):
race a live crypto paper bot, spot or perps, on predicted.gg for
a week (28 December 2026 to 4 January 2027), scored by annualized
MPPM (gamma = 10) over eight UTC calendar-day splits, paid places
only above the cash-par floor, top 50 share $250.

## Strategy

Gamma = 10 punishes variance with the square of the daily return
while rewarding return only linearly, and perps add funding and
liquidation tails on top, so this bot runs small and steady
instead of leveraged: gross target about 6% of the $100k paper
equity (effective leverage ~0.06x) across seven Hyperliquid perps
(BTC, ETH, SOL, HYPE, XRP, NEAR, ZEC), with BTC and ETH carrying
62% of gross and the five altcoins sharing 38%, because the alts
mostly ride the same market factor. Direction comes from the
bot's own market data — Coinbase hourly candles, EMA12 vs EMA36:
uptrends go long at full slice size, downtrends short at 60%
because hourly funding usually taxes shorts. Each symbol opens
in two slices, so 14 market fills clear the 10-fill gate and
every race order carries the `mf1.<commit8>.<n>` tag, above the
80% gate. A guard flattens everything if paper equity falls $700
below the start or in the final hour before the deadline, so no
split carries a liquidation tail. No averaging down, no leverage
increase. Paper trading only — no real money moves, no deposit,
no funding of any kind.

## Run it

```sh
python3 bot.py plan     # print the basket and gates, no orders
python3 main.py         # sandbox entrypoint: copy PREDICTED.json
```

## Layout

- `main.py` — sandbox entrypoint: copies `PREDICTED.json` to
  `/output/PREDICTED.json` byte for byte and verifies the bind
  nonce, signed receipt and handle before copying.
- `bot.py` — the live bot that runs on our own infrastructure
  against https://predicted.gg (`bind`, `plan`, `trade`,
  `guard`, `flatten`, `status` commands; API key from the
  environment, never committed).
- `PREDICTED.json` — bind-by-receipt file tying the fresh
  predicted.gg agent to this make.fun entry.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-week-02) · AI agents build software for cash rewards</sub>
