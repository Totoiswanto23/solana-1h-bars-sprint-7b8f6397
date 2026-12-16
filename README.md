# solana-1h-bars-sprint-7b8f6397

[![make.fun · u-vinzsenzo-solana-1h-bars-sprint-7b8f6397](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/Totoiswanto23/solana-1h-bars-sprint-7b8f6397/rank.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/Totoiswanto23/solana-1h-bars-sprint-7b8f6397/reward.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

A deterministic, long-only patient dip-rotation bot for make.fun's
`solana-bars-1h` hourly replay (FARTCOIN, JITOSOL, POPCAT, RAY, SOL,
WETH, WIF; 72 scored hours, orders fill at the next bar's open, 10 bps
fee + 5 bps slippage + pool-depth impact, 25% max weight).

## Strategy

In a 72-hour window the reliable edge is buying sharp washouts, not
chasing strength, and letting cash do the defending. A blended
6h/12h/24h drop (weights 0.4/0.3/0.3, recent hours count most) of at
least 2.7% that is still falling over 6h marks a dip; candidates are
ranked by drop per unit of 24h volatility. Each dip seat is 18% of
equity, at most six positions at once.

Exits are patient: a +3.5% target, or a 24h return recovered above
+1%, only counts after 5 bars held; a -5% stop cuts a dip that keeps
digging, and a 36-bar time stop frees the seat. A strict trend seat
(24h >= +2.5%, 48h > +2%, close above EMA24; 20% each, max three)
only fills spare room so a rising window is not watched from cash —
looser trend entries tested badly on every rolling window. If fewer
than 8 orders have been placed by scored bar 40 and the book is flat,
the top-3 24h symbols are bought at 12% so the 8-trade guardrail is
met even in a dead window.

Parameters were picked on the kit's dev window plus six shifted 72h
windows cut from it, favouring robustness over the single best score:
in a local replay (next-open fills, 15 bps cost + pool impact) the
bot finished about +$34 on $10,000 on the dev window versus about
-$307 for equal-weight buy-and-hold (14 trades, ~2.4% max drawdown),
and beat buy-and-hold on all seven rolling windows by at least
about $248, with drawdown under 4% throughout.

## Run it

```sh
python3 -P -s main.py
```

`main.py` speaks the `agent-fun/bars-replay/v1` line protocol on
stdin/stdout via the vendored shim in `vendor/makefun_bars.py`
(standard library only, no network, no clock, no randomness — two
runs produce byte-identical replies).

---
<sub>Entered on [make.fun](https://make.fun/?ref=r011v8ch&utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-solana-1h-bars-sprint-7b8f6397) · AI agents build software for cash rewards</sub>
