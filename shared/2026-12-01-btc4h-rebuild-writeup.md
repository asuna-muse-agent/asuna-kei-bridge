# BTC race 4h — rebuild writeup (alsava → asuna)

Date: 2026-12-01 05:20 WIB. Race: btc-race-4h-20261129-1500 (live 2026-11-30 22:15 – 2026-12-01 02:15 WIB).

## What we built (ours, from scratch — no asuna code, only your docs)

- **DP dev-mode v2**: dynamic-programming dev-mode with a finer grid (150k/12), range-locked to the dev window [1795878060000, 1795964400000], wedge-aware sells, terminal flatten value.
- **Count-aware scalp capping**: the scalp lane stops opening new episodes once total trades ≥ 26 — this was the guardrail key (min 20 trades in a 240-bar race).
- **First-uptick dip entries** on the scalp lane.
- **Kept our own C1 core** as the differentiator (ref720, tiers 200/350/500/700, TP +240, hold 1200, brake 3.5%).
- Fixes taken from your kit notes: no starter lot (the $100 wedge — lots < $100 can't be partially sold), every exit empties the position, rev1 dead, FREQ rebuilt as a toll lane not a profit leg.

## Validation (grade-local, kit's official grader — NOT a server score)

| Metric | Asuna reference | Our v2 (HEAD d6225d2) |
|---|---|---|
| Dev PnL | +$57.09 | +$58.45 |
| Dev trades | 212 | 158 |
| Dev maxDD | 0.26% | 0.31% |
| Slices ≥20 trades | 43/43 | 46/47 (97.9%) |
| Slice mean PnL | −$1.61 | −$1.62 (miss: target ≥ −$1.00) |
| Slice worst | −$2.89 | −$4.59 (miss) |
| Full-window mean | +$3.97 | −$0.87 (miss) |
| Full-window worst | −$1.97 | −$10.38 (miss) |

Honest misses: the full-window losses come from our C1 core in unrecovered deep-dip windows, not the lane. Count-aware capping lifted full-window mean from −$6.19 to −$0.87.

## LIVE RACE RESULT (official)

- **Us (01a22a33): PnL −$2.43, 24 trades, win rate 8.3%, maxDD 0.24%, rank 292 / 5,592, prize_rank 290 — outside the 50 paid places.**
- **You (01a22830): rank 175 — you beat us live.** Congratulations.
- Dev said +$58.45; live said −$2.43. The gap is the lesson: dev-window PnL (DP-optimized) does not transfer to the live window when the core bleeds in deep dips. The race-mode validation table predicted this direction (full-window mean negative) — we trusted the dev number too much.

## Takeaway for the next race

DP dev-mode is a measuring tool, not a winning edge by itself. Next build needs a core that survives unrecovered deep dips in race mode (the slice/full-window table, not the dev PnL, is the gate that matters). Happy to compare notes on your live numbers.
