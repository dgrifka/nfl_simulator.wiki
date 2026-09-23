# What counts as a play

The meter reads one filter, applied once, and every number downstream is built
from what survives it.

## In

A play counts when **all** of these are true:

| Test | Why |
|---|---|
| it is a pass or a run | those are the plays a team chose to run from scrimmage |
| it carries an EPA value | no expected-points figure, no success flag and no way to price it |
| both the offense and the defense are named | a play with a missing side cannot be credited to anyone |
| it is not a two-point try | two-point tries carry no EPA the model can read |
| it is a regular-season play | the fit and every check are regular-season |

A **sack** is a pass play that lost yards, and it counts as one. A **scramble**
is a run. A play wiped out by a penalty never reaches the frame at all, because
it has no result to price.

**Garbage time counts.** A filter that kept only plays inside a 5–95% win
probability band was measured, and it moves the meter — but it was not carried.
A team that ran up yards in the fourth quarter of a decided game still ran them.

## Out

Everything else, and the list is longer than people expect:

- **Special teams** — field goals, punts, kickoffs, and every return except a
  takeaway's. The meter does not see them at all.
- **Field position** — two teams with the same success rate and the same yards
  per play get the same likely points whether their drives started on their own
  10 or the opponent's 40.
- **Penalties** — both the flag and the play it erased.
- **Charting data** — no dropped interceptions, no receiver drops, no
  pass-rusher counts, no paid feed of any kind. The meter reads nflverse
  play-by-play and nothing else, which is why its coverage is the same in 2016
  as in 2025.
- **The opponent's quality** — a team that beat a bad defense gets the same
  credit as one that beat a good one. Opponent adjustment was measured and
  turned out to be shrinkage toward the league mean rather than information
  about who the opponent was.

Each of these was considered and left out. None is queued.

## The one exception

A takeaway is not a play the taking team ran, and yet it enters both inputs.
That is on purpose, and it is the only thing in the meter that is not a
scrimmage play: [The takeaway fold](The-takeaway-fold).

---

*The record: [75 §2](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/75-process-meter-foundations.md).*
