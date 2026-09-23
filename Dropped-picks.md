# Dropped picks

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

A **dropped pick** is an interception-worthy throw the quarterback got away
with because the defender failed to secure the ball. It is the most common
"luck adjustment" a reader of any public analysis asks about, and it is the
component this project refused, studied for four rounds, and finally admitted
through a narrower door than the one it first knocked on.

## The scale of the event

FTN charts `is_interception_worthy` on every pass, so identification is
clean. Over 2022–2025 (doc 32 §3):

| Quantity | Value |
|---|---|
| Interception-worthy throws | 2,997 (3.7% of charted passes) |
| … intercepted | 1,454 — **p(INT \| worthy) = 48.5%** |
| … escaped ("dropped picks") | 1,543 |
| Mean EPA, escaped vs picked | −0.83 vs −4.37 — a ~3.5 EPA swing |

Roughly a coin-flip rate on an event worth about three and a half points of
expected scoring — several times a game.

## Why it was first refused

A ball in a defender's hands is football, not a coin: securing or failing to
secure the throw is the defense playing, so the branch-point gate denies it,
the same way it denies receiver drops with the jerseys swapped (doc 32 §2).
And the empirical warning bites: defensive conversion of interceptable
throws persists (split-half r = +0.140), so redrawing dropped picks naively
would erase real ball-hawking skill (doc 32 §3).

## The study that changed the terms

Four pre-registered rounds asked what an interceptable throw's fate is
actually made of (docs 43–48). The pivotal result: even after adding a
game-level effect — which turned out to be the *largest* variance component
in the model (σ_game 8.53 pp; some games really are ball-hawking games) —
the defense-season spread survived at **σ_d = 5.83 pp** (doc 48 §1). Yet the
skill is thin at the grain that matters: a defense's persistent skill
explains only about **1.4%** of the per-throw variance (doc 48, via doc 52
§2; doc 59 §4). Almost all of what happens after the ball leaves the
quarterback's hand, on any single throw, is fortune.

That pairing — a real, measurable unit difference and a tiny persistent
share per event — is what amendment A-3 was written for: a second door
beside the branch-point gate, for events whose outcome the entity's
persistent skill explains only a small, measured share of. Every event is
priced at the *defense-season's own shrunk catch probability*, so a strong
unit keeps its edge in every re-run (doc 50 §2; doc 59 §1).

![Five defense-seasons' interception catch rate on interceptable throws, and where the model puts each — a logistic regression, not the beta-binomial the shrinkage page draws](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/15_defense_shrinkage.png)

## What the model reads on every throw

The catch probability is conditioned on the throw's context — depth, whether
the quarterback was hit, whether the ball was catchable or contested —
because a deep ball under pressure is not a screen pass:

![Pick rates on interceptable throws rise from 40% behind the line to 57% deep, and a throw made while the QB is hit is picked more often — the context the model reads on every throw](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/24_interceptable_context.png)

A quarterback-season effect is fitted and deliberately **never read**: a
passer's own tendency to throw catchable interceptions belongs to the
offense, and paying it here would credit him for it (doc 50 §2).

## What it does to a verdict

The component is loud by construction — an event priced near 50/50, worth
~2 EPA per escape, happening about three times a game. Across the 1,139
charted games of 2022–2025, 90.7% carry at least one dropped-pick row, and
the median affected game moves 1.62 pp of deserve-to-win share — with a long
tail: the largest single-game move exceeds 13 points of deserved margin
(doc 50 §4). The worked extreme is `2022_07_PIT_MIA`: Miami threw five
interceptable passes and escaped all five, Pittsburgh threw three and was
picked on all three, and a six-point Miami win becomes an eight-point
deserved loss (doc 50 §4).

Dropped picks feed the verdict only in 2022–2025 — the seasons FTN charting
exists — always together with [receiver drops](Receiver-drops) (the two are
one class and enter together or not at all, doc 59 §1), and always under
[the possession cap](The-possession-cap). See
[What the verdict covers, by season](What-the-verdict-covers-by-season).

---

*The record: docs 32, 43, 44, 45, 46, 47, 48, 49, 50. Also quoted here:
docs 52, 59.*
