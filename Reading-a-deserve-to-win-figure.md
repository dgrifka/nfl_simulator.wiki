# Reading a deserve-to-win figure

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

A game's adjudication ships as a small set of figures: a distribution, a
ledger, and a verdict bucket. This page is how to read them — and, just as
important, what they do not claim.

## The distribution

![Deserved margin across 160,000 re-simulations of DEN at WAS, week 13 of 2025, with the actual margin and the expected margin marked](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/05_den_was_2025_wk13_dtw_full.png)

The histogram is the deserved margin across every re-simulation of the
game's luck events — 200 draws from the fitted rate posteriors × 800 coin
replays each, so the width carries both kinds of uncertainty, the coins and
the rates themselves. The **deserve-to-win percentage (DTW%)** is the share
of that mass on one side of zero. The actual margin is marked separately;
where it sits relative to the mass is the whole claim. A distribution
straddling zero means the game was genuinely close on the merits, however
the scoreboard read.

## The ledger

The ledger is the audit trail: one row per luck event — what happened, what
was expected, and the difference in points — plus a row for each possession
the [cap](The-possession-cap) clipped. The rows sum to the gap between the
actual margin and the deserved one. That is an identity the simulator
asserts, not a tolerance: nothing is neutralized without appearing here.

## The three buckets

A binary "flip / no flip" label breaks down exactly where games are closest.
Two reasonable flip definitions — the deserved margin's sign, and DTW% below
one half for the realized winner — disagree on 56 of 2,761 games, and every
one of those games sits in the dead-even zone (DTW% between 0.363 and
0.626). The fix is to stop asking a binary label to describe a coin flip
(doc 33 §2a). So verdicts ship in three buckets:

| Bucket | Meaning |
|---|---|
| **Clear flip** | the deserved winner is not the scoreboard winner, outside the band |
| **Too close to call** | DTW% within 0.40–0.60 — the coins do not name a winner |
| **The scoreboard holds** | everything else |

With the band in place, the two definitions' residual disagreement drops
from 56 games to 7 (doc 33 §2a).

## Degenerate games

In many games the bootstrap never moves the verdict off the scoreboard at
all — DTW% is pinned at effectively 0 or 100. Over 2016–2025 on the
fumbles-and-kicks coverage that is 44.4% of games (doc 33 §3); with the
hands-on-the-ball class priced (2022–2025) it falls to about 27%, because a
game with more coins in it has more width (doc 64 §3). Degenerate never
means "nothing happened": every game in the corpus has luck events, and a
degenerate game still has a ledger worth reading — enough happened, and none
of it was close to decisive (doc 33 §3).

## The corpus at a glance

![Deserved-win probability for the home team across all 1,139 games, 2022–2025, with the too-close-to-call band shaded](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/11_flip_distribution.png)

The shape is a U: most games pile near 0 or 1, and there is no "typical
game" — which is why no single center statistic of this distribution is ever
quoted; the histogram is the honest presentation (doc 33 §4).

## What a flip does not mean

A flipped verdict is **not** a claim that the game was wrongly decided, or
that the deserved winner would win a replay. The deserved margin is a
bookkeeping construct — the actual margin with the priced coin flips set to
their expectations — and replay questions are explicitly out of scope
(doc 33 §7). One reported diagnostic sits deliberately outside the ledger
for the same reason: the overtime coin toss is reported on the game page and
never neutralized (doc 40).

---

*The record: docs 33, 37, 38, 39, 40, 42, 51, 60. Also quoted here: doc 64.*
