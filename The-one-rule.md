# The one rule

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

Every luck component in the simulator — a fumble, a field goal, an extra
point, a dropped interception, a receiver drop — is neutralized by the same
rule. There are no bespoke mechanisms per component; the differences between
components are entirely differences in one measured number.

> **Luck is the realized outcome minus its expectation at the responsible
> entity's shrunk rate.**

![The neutralization rule, term by term](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/formula_01_rule.png)

For a luck event `e` with a binary branch:

```
luck_epa(e) = (y(e) − p(e)) · swing(e)
```

`y(e)` is the branch that actually happened (1 or 0), `swing(e)` is the EPA
(Expected Points Added) gap between the two branches, and `p(e)` is the
probability of the favorable branch. A game's deserved margin is its actual
margin minus the sum of these terms, converted to points. Because every term
is a deviation from an expectation, the subtraction is exact — the luck
ledger sums to the total adjustment by construction, and the simulator
asserts that identity on every game.

## The one dial

Where does `p(e)` come from? From one quantity: how far the entity's own
observed rate should be trusted over the league's.

```
p(e) = w · r̂_entity + (1 − w) · r̄_league        w = n / (n + κ)
```

`n` is the entity's opportunity count and `κ` (kappa) is a concentration the
fitted hierarchy estimates — how tightly true rates cluster around the league
mean. The two familiar treatments are the endpoints of this one expression,
not separate policies:

- `w ≈ 0` — the entity's record carries almost no information, so the event
  is priced at the league rate: **full** neutralization. Fumble recovery
  lands here, at `w = 0.011` (doc 05 §3).
- `w` well above zero — the entity keeps part of its own record: **partial**
  neutralization. Field goals land here; a kicker with a full season of
  attempts is trusted more than a rookie with a dozen, from the same `κ`,
  with no special case (doc 05 §3).

**`w` is measured, not chosen.** Moving it is a model change and needs its
own pre-registration. That is the point of the rule: full and partial
neutralization need one justification, not two.

## The gate that runs before any arithmetic

A component must first pass the **branch-point gate** (Gate A):

> Is there a moment where the outcome is resolved by a mechanism outside
> either team's control, conditional on the state both teams created?

A loose ball on the turf is such a moment — both teams caused the fumble,
and then an oblong object bounces. A false start is not: a lineman moved, and
the flag describes that act; no coin resolves anything afterward.

The gate is load-bearing, and penalties prove it. Run the arithmetic on
penalties and you get `w ≈ 0.42–0.46` — a real number, correctly computed,
that would neutralize almost half of every game's penalty EPA and credit a
disciplined team's good penalty game to luck. Persistence statistics cannot
detect the *absence* of a branch point; only the mechanism argument can,
which is why it goes first (doc 05 §2).

## The league rate is class-specific

Where classes of the same event differ materially, `r̄_league` is the rate
for the event's *class*, not a flat coin. The fumble baseline the simulator
prices with keeps a botched snap on a run play **76.90%** of the time and a
live-ball fumble on a run **46.11%** (doc 64 §7a) — a coin, but not the same
coin. A flat 50/50 would book a fake bad-luck charge against every offense
that fell on its own botched snap.

## What has no coin cannot be neutralized

Some things are demonstrably luck and still get no ledger row. Sequencing —
*when* a team's good and bad plays landed, red-zone and late-down placement —
shows no year-to-year persistence, but there is no branch to re-flip: a
continuum of outcomes produced by football has no coin to replace with its
expectation. It is reported separately, never as ledger rows (doc 08 §6, §9).

## From EPA to a verdict

The deserved margin is anchored on the actual result:

```
deserved_margin = actual_margin − (Σ luck_epa) · points_per_epa
```

so a game with no luck events returns its actual score exactly. The
deserve-to-win probability then comes from a two-layer bootstrap: draw the
rates from the fitted posterior (the counterfactual is itself uncertain),
then re-flip every coin at the drawn rates, many times. **DTW%** is the share
of replayed margins on one side of zero (doc 05 §4). Reporting the coin
uncertainty without the rate uncertainty would be overclaiming, and layer 1
is what prevents it.

## The rule never changed

Components were added, populations were widened, corrections shipped — the
fumble component moved from recovery to retention in v1.2 (doc 19), and v1.3
carried three kicking corrections (doc 30) — and through all of it the rule
in this page's first line stayed word for word. Only the per-component table
changed, which was the claim the foundations document was written to make
(doc 05 §6).

---

*The record: docs 05, 08, 19, 30. Also quoted here: doc 64 §7a.*
