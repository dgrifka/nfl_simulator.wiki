# What the verdict covers, by season

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

Every game gets **one** deserve-to-win verdict. Which luck components feed
it depends on the season, because the data does:

| Seasons | In the ledger |
|---|---|
| 2016–2025 | fumbles, field goals, extra points |
| 2022–2025 | the above **plus** dropped picks and receiver drops, under the possession cap |

The two extra components need FTN charting's `is_interception_worthy` and
`is_catchable_ball` fields, which begin in 2022 — earlier seasons simply
have no charting to read. There is no judgment call hiding in the split:
where the class can be priced, it is; where it cannot, the verdict says so
and prices what it can.

Internally — in filenames and the API's `edition` field — the two coverage
levels are labeled `strict` and `full`. Those are identifiers, not two
products: a 2019 game and a 2024 game each get one verdict, at the coverage
its season supports.

## What the added class changes

The hands-on-the-ball class prices dozens of events per game where the
baseline prices about a dozen, so 2022–2025 verdicts carry more width and
move more often. Enacting the class (with the
[possession cap](The-possession-cap)) changes the verdict bucket on **190 of
1,139 games (16.7%)**, with a median move of 3.39 pp of deserve-to-win share
on the games it touches (doc 62 §4).

The walk-through game shows what that means. Denver at Washington, week 13
of 2025 — Denver won by one in overtime. On fumbles and kicks alone,
Denver's deserved-win share is **85%**; with the hands-on-the-ball rows
priced, it falls to **59%** (doc 68 §7c). The verdict did not flip — Denver
deserved to win under both readings — but it stopped being a verdict: 59% is
inside the too-close-to-call band and 85% is not.

![One game with and without the hands-on-the-ball rows, on one axis. Denver's share falls from 85% to 59%; the verdict did not flip, it stopped being a verdict.](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/16_den_was_with_without.png)

## What the full-coverage verdict says, corpus-wide

Across the 1,139 games of 2022–2025 under v1.4 (docs 64 §12, 68 §6):

- The deserved winner differs from the scoreboard in **168 games (14.75%)**
  — about one in seven.
- The three buckets the product labels: **127 clear flips, 97 too close to
  call, 915 where the scoreboard holds** (doc 64 §12a).
- **309 games (27.13%)** are degenerate — decided beyond luck's reach, with
  essentially no bootstrap mass on the other side (doc 68 §6).

These are statements about that window and coverage only. The 2016–2025
fumbles-and-kicks adjudication over 2,761 games flips 9.24% and is
degenerate in 44.4% — different coverage, different seasons, not comparable
numbers (doc 33 §1, §3; doc 64 §9).

## What "luck" means under the wider coverage

Admitting the hands-on-the-ball class redefined the word slightly, and the
record says so out loud: the class covers events *whose outcome the entity's
persistent skill explains only a small, measured share of* — about 1.4% of
per-throw variance for a defense's dropped picks, 0.088% per target for a
receiving corps' drops (doc 59 §1, §4). So "luck" on a 2022–2025 game page
includes things players did. What protects a good unit is the pricing:
every event is priced at that unit's own shrunk rate, so a ball-hawking
defense or a sure-handed corps keeps its measured edge in every re-run
(doc 59 §1).

The seasons differ in coverage, not in philosophy: one rule, one verdict,
priced on everything the season's data can support.

---

*The record: docs 52, 58, 59, 60, 64. Also quoted here: docs 33, 62, 68.*
