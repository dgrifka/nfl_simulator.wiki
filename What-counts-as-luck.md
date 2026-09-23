# What counts as luck, and what was refused

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

The simulator neutralizes far fewer things than a casual "luck adjustment"
would. Every candidate component was put through the same two gates, in a
fixed order, and most were turned away. This page is the tour of the
verdicts; the arithmetic behind each one lives in the numbered documents.

## The two gates, in order

1. **Gate A — the branch point.** Is there a moment where the outcome is
   resolved by a mechanism outside either team's control, conditional on the
   state both teams created? This is a mechanism argument, not a statistic,
   and it runs first because no persistence statistic can detect the
   *absence* of a branch point (doc 05 §2).
2. **Gate B — the measurement.** For survivors, a fitted hierarchy sizes the
   entity spread against a simulated null, with the power to detect a real
   effect computed *before* the threshold is committed (doc 09 §4–5).

## What is in the ledger

- **Fumble recovery** — the cleanest coin in football. A loose ball, nobody
  controls the bounce; priced at the league rate for the fumble's class
  (doc 05 §3).
- **Field goals and extra points** — a ball in flight, partly outside the
  kicker. Kickers genuinely differ (extra-point spread 2.42 pp against a
  1.84 pp skill-free bound, doc 09 §8), so both are neutralized *partially*,
  against that kicker's shrunk make probability. See
  [The field-goal make model](The-field-goal-make-model).
- **Dropped picks and receiver drops** (2022–2025, where FTN charting
  exists) — admitted later through amendment A-3, a second, narrower door
  beside Gate A. See [Dropped picks](Dropped-picks) and
  [Receiver drops](Receiver-drops), and the coverage story in
  [What the verdict covers, by season](What-the-verdict-covers-by-season).

## Refused: no branch point

- **Penalties.** No post-hoc branch, and the measurement agrees: penalty
  discipline is a repeatable team trait in both the pre-snap and judgment
  classes, and officiating discretion does not measurably wash it out
  (doc 05 §3). Even the best remaining hypothesis — that offensive holding
  specifically is random sampling of a constant behavior — was tested with
  99.3% power and rejected decisively (doc 05 §8).
- **Drops, at Gate A.** A receiver's hands failing on a catchable ball is
  the offense playing, not a coin (doc 09 §2). The measurement produced the
  round's genuine surprise: drop rates *persist* — a 14.4% relative
  team-season spread, against the folk claim that drops are noise (doc 09
  §8). That finding is exactly why redrawing drops naively would erase real
  skill; the door they eventually entered through prices every event at the
  unit's own shrunk rate, so a good unit keeps its edge.
- **Fourth-down and two-point conversions.** Played-out sequences of
  blocking, running and tackling — no branch (doc 09 §2).
- **Return yardage.** A played-out sequence, and no measurable persistence
  either (doc 05 §8).
- **Sequencing** — red-zone placement, late-down placement. Demonstrably
  luck, but a continuum with no coin to replace; reported separately, never
  as ledger rows (doc 05 §3, doc 08).

## Refused: a real branch, but no measurable dial

**Onside kicks** pass Gate A — a loose oblong ball in a scrum, structurally
the fumble case. But with a median of two onside kicks per team-season, the
design's power is flat at 0.115 across a tenfold range of true spread: the
data cannot supply the `w` the rule requires, and `w` is measured, never
chosen. Denied by default, with the honest label "a coin flip this dataset
cannot size" (doc 09 §5, §8). Interceptions at the team grain sit in the same
family: a real branch, but the crossed quarterback/defense design could not
say whose skill the spread is (doc 05 §8).

## Refused: real, and too small to matter

Some components passed the mechanism test and fell under a **materiality
floor** committed before their effect was computed — the overtime coin toss,
kickoff muffs, and the blocked-kick aftermath (docs 16, 24, 25, via doc 64
§9). The floors exist so that a component is refused by a pre-registered
standard rather than by taste, and each refusal ships with its arithmetic
attached so a reader can disagree with the argument, not the numbers.

![Three components that passed the mechanism test and failed on size, each against the floor committed before its effect was computed](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/14_refused_floors.png)

Two candidates could not even be identified cleanly: deflected-pass
interceptions lack a visible denominator (doc 17), and only a bound could be
put on them afterward (doc 22).

## Why the order of the gates matters

Had the measurement run first, the drop finding — a 14.4% relative spread,
larger than pooled judgment penalties — would have looked like an obvious
skill finding, and drops would have been left alone for the right reason by
accident. The mirror case is the dangerous one: had drops come back near
zero, the arithmetic would have said "neutralize", and the simulator would
have started crediting teams for their receivers' hands. **The mechanism
argument protects against both errors; the statistic protects against
neither** (doc 09 §8).

---

*The record: docs 09, 12, 13, 14, 16, 17, 18, 20, 22, 24, 25, 26, 32. Also
quoted here: docs 05, 08, 64.*
