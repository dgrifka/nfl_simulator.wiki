# The possession cap

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

The hands-on-the-ball class prices dozens of events per game, and events on
the same drive are not independent: had the biggest one gone the other way,
the smaller ones after it might never have happened. Adding them up as
though each would still have occurred lets one possession book more luck
than a possession can hold. The cap is the bound that stops it.

## The rule

Per bootstrap replicate, each possession's summed luck is clipped to the
magnitude of its own largest single swing:

```
A_d = clip( Σ a_i , −C_d , +C_d )      C_d = max |swing_i| on drive d
```

If the biggest event on a drive had flipped, the drive's outcome would have
changed by at most that event's swing; everything smaller on the same drive
is contingent on it. The clip is applied proportionally across the
possession's events, never grows a replicate, and never flips its sign
(doc 62 §3). The cap is a **bound, not a drive simulation** — the project
deliberately does not model play calling or drive continuation, and the
ledger's bars remain a sum, not a sequence (doc 62 §1).

Every clip is visible: a `possession_cap` row lands in the ledger naming the
drive, the play that set its bound, and the EPA handed back, so the ledger
still sums exactly and a waterfall can draw it (doc 62 §3).

## Why it is needed almost everywhere

Of the 69,419 events priced across the 2022–2025 games with full charting
coverage, **93.1% share a possession with another event**; a median
event-carrying possession holds 3.25 events (doc 62 §2). In the bootstrap —
where an event contributes either nothing or its whole swing — the clip
engages on 69.3% of possessions (doc 62 §2).

## What it changes

The shape of the effect is the finding: the cap touches nearly every
possession and does almost nothing to nearly all of them, then does
something large a few dozen times. Across 1,139 games it books 14,747 cap
rows — a **median of 0.012 EPA per row**, and a maximum of 5.67 (doc 62 §4).

| With the added class, 2022–2025 | Uncapped | **Capped** |
|---|---|---|
| Games changing verdict bucket | 200 of 1,139 | **190 of 1,139 (16.7%)** |
| Median DTW% move on affected games | 3.85 pp | **3.39 pp** |
| Mean 89% interval width, affected games | 0.0516 | **0.0495** |

The interval narrowing is the other half of the defect being fixed: an
uncapped sum produced distributions wider than any single possession could
have caused (doc 62 §4). The largest single reduction is `2023_11_PHI_KC`,
where one Kansas City possession had booked more than five points of luck
beyond its own biggest play (doc 62 §4).

## The case that motivated it — and what the cap cannot reach

The proposal came from `2024_19_LAC_HOU`, the corpus's largest swing — the
ledger below. Two would-be-touchdown drops looked like one possession
booking about fourteen points. The measurement found otherwise: they sit on
*consecutive* possessions, each the largest event of its own drive, so the
cap correctly leaves both alone and moves the game seven points through
thirteen smaller clips instead (doc 62 §1, §4). Cross-drive dependence — a
turnover ends one drive and starts the next — is out of scope for any
per-possession bound, and the register says so plainly (doc 62 §5).

![The luck ledger for LAC at HOU, wild-card round 2024 — the article's drops showcase, and the corpus's largest swing at 19.03 points](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/04_lac_hou_2024_wk19_ledger_full.png)

The cap applies wherever the hands-on-the-ball class is priced — the
2022–2025 games — and nowhere else. Capping the 2016–2025 baseline ledger
was measured before being declined: it would touch 4.8% of possessions for a
median of 0.029 EPA and at most 1.84 points, and it is deliberately not
applied, so the shipped baseline numbers stay untouched (doc 62 §2).

---

*The record: docs 61, 62, 63.*
