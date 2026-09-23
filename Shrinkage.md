# Shrinkage: why a 10-of-12 season is not an 83% team

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

A team that recovered 10 of its own 12 fumbles looks like a great
fumble-recovery team. It is not — it is a lucky one — and the machinery that
says so with a number, rather than a shrug, is the hierarchical rate model.
Its per-entity outputs, the *shrunk* rates, are what the simulator prices
every luck event at.

## The model, in one paragraph

Each component gets a beta-binomial hierarchy. A league-wide mean rate `mu`
and a concentration `kappa` define a distribution over *true* team rates;
each team draws its true rate from that distribution; the team's observed
successes are binomial draws on its own rate. Large `kappa` means every team
is essentially the league average — nothing to find. Small `kappa` means
teams genuinely differ. The readable summary is the **population SD** of
true rates in percentage points, always reported with an 89% interval and
always read against a *simulated null bound* — what the same design produces
when the truth is exactly zero — never against zero itself (doc 03 §1, §4).

Shrinkage is the deliverable, not a side effect: each team's posterior sits
between its observed rate and the league mean, pulled toward the league in
proportion to how little evidence the team supplies (doc 03 §1).

## The worked case

Fumble recovery is the calibration case — the component the public
literature already calls a coin — and the model agrees emphatically. The
population SD of true recovery rates is 2.39 pp on a 46.8% league rate, 5.1%
relative, roughly a third of any other component's spread (doc 04).

![Five team-seasons' fumble own-recovery rate and where the beta-binomial puts it. Buffalo's 10 of 12 in 2024 shrinks to 48.0%.](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/09_shrinkage.png)

- **Buffalo, 2024:** recovered 10 of 12 — an observed 83%. The model puts
  their true rate at **48.0%**.
- **Minnesota, 2018:** recovered 1 of 9 — an observed 11%. The model says
  **45.9%**.

Across all 320 team-seasons the posterior estimates span 45.6% to 48.3% —
under three points — against observed rates spanning 11% to 83%. There is no
such thing as a good fumble-recovery team; any season rate away from ~47% is
the season's noise (doc 04).

## The honesty the interval forces

The pre-registered calibration gate actually *failed*: it asked the 89%
upper bound to sit below 4 pp and it came in at 4.38 pp. The lesson was not
that fumble recovery is a skill — every other statistic says it is not — but
that ten seasons of fumbles, a median of 15 per team-season, cannot *prove* a
small effect absent. The honest statement is "at most small, plausibly zero,"
and the corrective became a standing law of the project: a power calculation
before any threshold is committed (doc 04).

## The same idea, with covariates

Where an event's difficulty varies play to play, the beta-binomial becomes a
hierarchical logistic regression — same shrinkage, plus conditioning. The
dropped-pick model conditions an interceptable throw's catch probability on
its context and gives each defense-season a random effect. Round 3 of that
study added a *game-level* effect to ask whether "some defenses finish more
chances" was really "some games are ball-hawking games." The game effect
turned out real and large — **8.53 pp**, the largest variance component in
the model — and the defense-season spread survived it anyway, moving only
from 6.35 pp to **5.83 pp** (doc 48 §1). That is shrinkage machinery doing
its second job: not just damping small samples, but keeping a finding honest
against a named alternative.

## Why this matters to the verdict

The neutralization rule prices every event at `p(e) = w·r̂_entity +
(1−w)·r̄_league` with `w = n/(n+κ)` — see [The one rule](The-one-rule). The
`κ` in that formula is this page's `kappa`, and the two-layer bootstrap
draws from these posteriors rather than from point estimates, so the
uncertainty in a rate estimated from 15 fumbles survives into the final
deserve-to-win interval instead of being ignored.

---

*The record: docs 03, 04, 44, 46, 48.*
