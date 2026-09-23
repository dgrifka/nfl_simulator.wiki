# Receiver drops

> **This page describes the v1 model, retired at v2.1.0; the code is at tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).**

A **receiver drop** is a catchable ball the offense lost because its own
receiver failed to secure it. It is the mirror of the
[dropped pick](Dropped-picks) — the same hands-on-the-ball class with the
jerseys swapped — and the two enter the verdict together or not at all
(doc 59 §1). This page is about what makes the mirror different.

## The unit that gets charged is the corps, not the receiver

Intuition says drops belong to individual receivers, and the raw spread at
the receiver grain is indeed larger. But the receiver-season grain is
unpowered — a median of 17 modelled targets each, power 0.40 at the
project's reference effect size — while the team-season grain reaches 0.88.
So the component charges the **team-season receiving corps**, by a rule
committed before the fit: charge the finest grain the design can actually
resolve (doc 57 §2). The individual-receiver spread is reported with its
power table and no verdict.

![The offense's mirror of the kicker figure: Jacksonville's 2025 receiving corps dropped 40 of 420 catchable balls, 9.52%, and the model puts them at 6.34% against a league rate of 5.14% on those same targets](https://raw.githubusercontent.com/dgrifka/nfl_simulator/main/docs/writeup/figures/23_corps_prior_posterior.png)

## What makes a catchable ball get dropped

On 54,160 charted catchable targets, a ball is *more* likely to be dropped
the further it travels and when the quarterback was hit; *less* likely on a
screen, on play action, toward either sideline, and — against the folk
intuition — when contested (doc 57 §3). That last coefficient is a charting
artifact worth naming: a contested ball a defender knocks away tends to be
charted *uncatchable* in the first place, so the contested balls that reach
this frame are the cleanly catchable ones. A pre-registered probe fired on
exactly this point, so every drop-skill number carries the open caveat that
`is_catchable_ball` may be graded partly off the outcome — which biases
toward finding *less* receiver skill, making the measured spread a floor on
that reading (doc 57 §4; doc 59 §3).

## Two facts that are both true

- **Receiving corps genuinely differ.** After conditioning on all of the
  above, the team-season spread (0.63 pp on a ~5% event) still clears the
  skill-free test: its 89% upper bound, 0.87 pp, sits above the 0.63 pp a
  skill-free league would produce (doc 57 §3).
- **The persistent share per target is tiny.** The corps' persistent skill
  explains about **0.088%** of the variance in whether a catchable ball is
  caught — an order of magnitude below the dropped pick's ~1.4% (doc 57
  §1b).

A tiny share of a huge variance is still a real difference between teams.
The component holds both facts at once the same way the dropped pick does:
every target is priced at the *corps' own shrunk catch probability*, so a
sure-handed corps keeps its edge in every re-run (doc 57 §4).

## The event is small, frequent, and priced per play

Unlike the dropped pick's binned swings, each receiver-drop event is priced
at what catching *that ball on that play* was worth: median **1.37 EPA**,
mean 1.78, maximum 11.36 — a dropped would-be touchdown is not a dropped
checkdown (doc 57 §4). Nearly every game is touched (99.9% of 2022–2025
games carry at least one row; the median affected game holds 48 priced
targets), and the component alone moves the verdict bucket on 162 of 1,139
games (doc 57 §5).

Was that movement the dropped touchdowns, or the ordinary 1-in-20 event
happening forty-odd times a game? A pre-committed sensitivity answered it:
capping the largest 5% of swings at 4.02 EPA keeps **96.9%** of the bucket
moves (157 of 162). The verdict changes are carried by the ordinary event,
not the tail (doc 59 §2).

## Checked against self-fulfilment

Because a game's own targets are inside the fit that prices them, nineteen
week-held-out refits replayed every game from a fit that never saw its week:
bucket agreement **0.996**, median deserve-to-win difference between the
arms **0.04 pp** (doc 57 §5b). A corps' catch rate rests on ~437 catchable
balls a season, so removing one week barely moves it.

Receiver drops feed the verdict only in 2022–2025, always together with
dropped picks, and always under [the possession cap](The-possession-cap).

---

*The record: docs 52, 53, 54, 55, 56, 57. Also quoted here: doc 59.*
