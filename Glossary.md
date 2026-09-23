# Glossary

Every term these pages lean on, defined once. Where a definition carries a
number, the number's source document is named. The first block is the model of
record; the second holds the terms only the retired v1 pages use.

## The process meter

**Success rate** — the share of a team's plays that gained expected points: a
play whose EPA is *above zero*. nflverse's own `success` flag, never recounted.
A takeaway counts as one more play (doc 75 §1).

**Yards per play** — a team's own yards plus the yards it returned a takeaway
for, over the plays it actually ran. The takeaway is in the numerator and not
the denominator. See [The takeaway fold](The-takeaway-fold).

**Takeaway** — an interception or a fumble the opponent lost, credited to the
team that took the ball. Successful for that team when the offense lost expected
points on the play; EPA of exactly zero, or missing, is a failure (doc 75 §2).

**Likely points** — what a team with that success rate and that yards per play
usually scores, from a straight-line fit on the 4,190 team-games of 2016–2023:
`-16.829 + 35.126 x success rate + 4.178 x yards per play` (doc 75 §4a).

**Deserved margin** (process meter) — the home team's likely points minus the
away team's. Note this is *not* v1's deserved margin, which was the actual
margin with priced luck removed.

**Closed form** — a distribution written down directly rather than searched for
by a sampler. All three of the meter's posteriors are closed form, so there is
no chain to run and nothing to check for convergence (doc 75 §1).

**sigma_once (the scale)** — **5.4528** points: the residual allowance for the
scoreboard wandering away from the process, with the sampling noise the draws
already carry taken back out, so it is counted once rather than twice. See
[Why the scale is 5.4528](Why-the-scale-is-5.4528).

**n_y** — the number of plays a team's yards mean was taken over, carried
separately from `n`, the plays its rate was taken over. The two differ by the
team's takeaways (doc 76 §5).

**Per-game seed** — one random generator per game, seeded from a SHA-256 hash of
its game id, so a game's percent depends on the game and nothing else. See
[Why 40,000 draws](Why-40000-draws).

**Luck merchant** — the poster's display rule, not the model's: a team that won
the game with a shown share of 47 or less. See
[The luck-merchant line](The-luck-merchant-line).

## v1 (retired 2026-09-17)

**EPA (Expected Points Added)** — the change in expected points a play
produced, from nflverse's play-by-play model. The simulator's accounting
unit: luck is measured in EPA, then converted to points.

**EPA differential** — a game's total EPA, home minus away. Nearly the same
quantity as the points margin: r² = 0.992, so a game's margin is almost
entirely visible to EPA (doc 64 §10, from doc 01's stored correlation).

**points_per_epa** — the fitted slope converting EPA to points of margin,
**0.8389** (doc 64 §7, from doc 01). How a ledger's EPA column becomes
points.

**Luck event** — a play whose outcome contains a coin flip: a live-ball
fumble, a kick in flight, an interceptable throw, a catchable target. Each
becomes one ledger row.

**Branch point** — a moment where the outcome is resolved by a mechanism
outside either team's control, conditional on the state both teams created.
The qualitative test (Gate A) every component faces before any arithmetic
runs (doc 05 §2).

**Swing** — the EPA gap between an event's two branches; what the coin was
playing for.

**Neutralization** — replacing an event's realized EPA with its expectation:
`luck = (y − p) · swing`, subtracted from the game. See
[The one rule](The-one-rule).

**Shrinkage** — pulling an entity's observed rate toward the league mean in
proportion to how little evidence it supplies. The shrunk rate is what
events are priced at. See [Shrinkage](Shrinkage).

**kappa (κ) / concentration** — the fitted parameter saying how tightly true
entity rates cluster around the league mean; large κ means entities are
effectively identical (doc 03 §1).

**w (trust weight)** — `w = n/(n+κ)`: how much of an entity's own record its
shrunk rate keeps. The one dial separating full from partial neutralization;
measured, never chosen (doc 05 §1).

**Population SD** — the standard deviation of the distribution of *true*
entity rates, in percentage points: "how much skill could hide here." Always
read against a simulated null bound, never against zero (doc 03 §4).

**Split-half persistence** — the Phase 1 skill test: correlate a team's rate
in one random half of its games with the other half. Fumble-recovery luck
lands at r = +0.055 (a coin); interceptions at +0.164 (real skill inside the
noise) (doc 02).

**Deserved margin** — the actual margin minus the priced luck, in points.
Anchored on the actual result: a game with no luck events returns its score
exactly (doc 05 §4).

**DTW% (deserve-to-win probability)** — the share of bootstrap-replayed
margins on one side of zero (doc 05 §4). The headline number. See
[Reading a deserve-to-win figure](Reading-a-deserve-to-win-figure).

**Two-layer bootstrap** — layer 1 draws the rates from their fitted
posteriors (the counterfactual is itself uncertain); layer 2 re-flips every
coin at the drawn rates (doc 05 §4).

**Luck ledger** — one row per luck event (plus cap rows): what happened,
what was expected, and the signed difference. Sums exactly to the gap
between actual and deserved margin — an identity the simulator asserts
(doc 05 §4).

**Possession cap** — the bound keeping one drive from booking more luck than
its largest single event is worth. See
[The possession cap](The-possession-cap).

**Verdict bucket** — the three-way label: clear flip, too close to call
(DTW% 0.40–0.60), or the scoreboard holds (doc 33 §2a).

**Degenerate game** — DTW% outside (0.001, 0.999): the bootstrap put
essentially no mass on the other side, so there is nothing left to
adjudicate — which never means nothing happened (doc 33 §3).

**Coverage** — which components a season's data lets the verdict price:
fumbles, field goals and extra points for 2016–2025; dropped picks and
receiver drops join for 2022–2025, where FTN charting exists. Labeled
`strict` / `full` as internal identifiers in filenames and the `edition`
field. See
[What the verdict covers, by season](What-the-verdict-covers-by-season).

**FTN charting** — per-play human charting (interception-worthy, catchable,
contested, and similar judgments) from FTN Data, delivered through nflverse,
2022 onward. Human judgments, not measurements — the direction of that bias
is stated wherever it matters (doc 03 §2).

**nflverse** — the open community project supplying the play-by-play,
schedules and team data, via `nflreadpy`. Every figure carries a data credit
for that reason.

**Pre-registration** — the project's standing rule: every gate is written
down and committed before the model that has to pass it is fit, so a
document is a decision record rather than a write-up of results that already
happened (doc 00; doc 03 §1).

**Materiality floor** — a pre-committed minimum effect size a component must
clear to enter the ledger, with the power to detect it computed before the
threshold is set. See
[What counts as luck, and what was refused](What-counts-as-luck).

---

*The record: docs 75, 76 for the process meter; docs 00, 01, 02, 05 for v1.
Also quoted here: docs 03, 33, 64.*
