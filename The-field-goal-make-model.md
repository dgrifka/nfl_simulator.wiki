# The field-goal make model

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

For fumbles, the league class rate is the whole answer. For kicks it cannot
be: kicker skill is real, and charging a kicker with bad luck for missing a
55-yarder at the league rate would misprice both the good kickers and the bad
ones. So the field-goal component carries an actual model: **what was the
probability that this kicker made this kick, from this distance, in these
conditions?**

![The field-goal make model, every covariate labeled — elevation included since v1.4](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/formula_03_fg.png)

## The shape

A hierarchical logistic regression on every field-goal and extra-point
attempt, 2016–2025. Make probability falls with distance on the log-odds
scale; each kicker-season gets a random intercept drawn from a common
Normal. The spread of those intercepts, `sigma_kicker`, is this model's
version of the `kappa` every other component carries — it sets how far a
kicker's own record is trusted, and therefore how much luck the simulator
books on each kick (doc 05b §1).

Kicker skill cleared its pre-registered bar decisively: the interval's
*lower* bound sits above what a skill-free league would produce (doc 05b
§9). In v1.4's fitted model, a one-standard-deviation-good kicker makes
about **+5.45 pp** more of his 45-yard attempts than an average one
(doc 64 §11b, §12).

![One kicker-season priced: E. Piñeiro's 2025 record of 31 of 32 is raw, and the colored curve is his shrunk posterior — both read as make probability from 45 yards](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/18_kicker_prior_posterior.png)

The figure above is shrinkage on one kicker: a 31-of-32 season is excellent
evidence, and still only 32 kicks — the posterior sits between his record
and the league curve.

## The gates, and two curves that failed them

The distance curve was never taken on faith. A calibration gate compares the
worst distance-bin miss against its own posterior predictive reference, and
it has failed twice — each time with the fallback named *in advance*:

- The pre-registered **linear** log-odds curve failed; the named quadratic
  fallback fixed six of eight bins (doc 05b §9).
- When weather and extra points joined, the **quadratic** failed the same
  gate; the named cubic fallback passed (doc 05b §11).

Both failed arms stay in the record — hiding a failed pre-registered arm
would defeat the point of naming a fallback in advance. One bin, 50–54
yards, over-performs every curve fitted; the standing hypothesis is attempt
selection (coaches decline those kicks in bad conditions), recorded as an
open defect (doc 05b §9, §11).

## Weather and roof

A windy 50-yarder is not a calm one, and for two versions the model priced
them the same — its largest named defect until v1.1 closed it. The measured
effects, each cleared against its own pre-registered null bound (doc 05b
§11):

| Effect | Size at 45 yards |
|---|---|
| Wind, calm → 15 mph | **−5.50 pp** of make probability |
| Roof: dome / closed retractable | **+4.53 / +4.66 pp** vs outdoors |
| Temperature, across a 40 °F swing | **+2.66 pp** (warmer is easier) |

The direction of the old error was systematic — it ran one way for every
outdoor cold-weather team and the other way for every dome team, for ten
seasons — which is exactly why the term was worth adding. Extra points enter
the same fit with their own offset, and a transfer parameter tests whether
field-goal ability carries to extra points rather than asserting it; its
interval contains 1, so one shared kicker effect is supported (doc 05b §11).

## Blocked kicks are not misses

Since v1.3 the model trains only on kicks that actually flew: a block is not
an observation of make probability. Removing 302 blocked kicks raised
`p_make` most on long kicks and *raised* the measured kicker spread — blocks
were noise diluting it (doc 05b §2, doc 27).

## Elevation, since v1.4

The thin-air term: `beta_elev = +0.0602` log-odds per 1,000 feet, worth
**+4.09 pp** of make probability on a 45-yard kick in Denver against a
stadium at the fitted mean elevation (doc 67 §2, doc 68 §3). Two honest
caveats travel with it:

- **It is elevation, not Denver.** Refit with all 680 Denver kicks removed,
  the interval still excludes zero — the pre-registered test for exactly
  this question (doc 67 §4).
- **The estimate sits near the design's resolution limit.** The study was
  powered for a 5 pp Denver effect; estimates that clear the bar near the
  limit tend to be the ones that landed high, so the true effect is more
  likely below 4.09 pp than above it (doc 67 §3).

In practice v1.4 is a Denver adjustment with an elevation justification —
nine of the ten games it moved furthest were played at Empower Field — and
the Denver-excluded refit is the evidence the justification is the right one
(doc 68 §4c).

---

*The record: docs 05b, 27, 66, 67, 68. Also quoted here: doc 64 §11b–12.*
