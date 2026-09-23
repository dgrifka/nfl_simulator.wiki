# Why the scale is 5.4528

The meter turns a distribution of deserved margins into a single share. Doing
that needs a **residual** — an allowance for the scoreboard wandering away from
the process for reasons the model does not carry. That allowance is one number,
5.4528 points, and how it was arrived at is worth spelling out.

## The number you would reach for is wrong

The obvious candidate is the residual standard deviation of a regression of the
actual home margin on the two teams' input differences. On the model of record
that is **8.875 points**.

Use it directly and you count the same noise twice.

That regression was fit to **realised** rates — the success rate a team actually
posted in a game, over its 50-odd plays. Some of the gap between the fitted
margin and the actual one is exactly the sampling wobble in those rates. So
8.875 already contains it. Then the meter's draws add that same wobble a second
time, deliberately, by drawing each team's true rate from a Beta.

A meter that used 8.875 would be saying the play counts are uncertain, and then
charging for that uncertainty twice.

## Counting it once

Take it back out. Measure how much variance the draws themselves carry, and
subtract it:

    scale = sqrt(8.875^2 - the median per-game variance of the margin draws)
          = sqrt(78.766 - 49.032)
          = 5.4528

The median is taken over the 543 decided regular-season games of 2024–2025 —
the window the model is checked on, held out of the fit.

## Pooled, not per game

Two forms were measured. The **pooled** form, above, takes the median over the
window and gives one scale for every game. A **per-game** form subtracts each
game's own draw variance, so a game whose draws are already wide gets a smaller
residual; it needs a floor, because for some games the subtraction runs toward
zero.

The per-game form floored on 151 of the 543 games, and on the games it did not
floor it landed on the pooled number anyway. The pooled form is the one of
record, and the question is closed.

## The last decimal, stated honestly

The scale is measured from the **published, three-decimal** residual SD, 8.875,
which gives 5.4528136269. The full unrounded value, 8.8753920693, would give
5.4534517357 instead — a difference of about six ten-thousandths.

The published value is the convention, for two reasons. Every other constant
that was checked alongside it was computed at 5.4528136269, so changing the
convention now would mean re-checking all of them. And the rounded value is the
one the weights artifact carries, so anyone holding the artifact can recompute
the scale from it.

This is written down rather than left implicit because an earlier version's
scale *was* measured from the unrounded residual SD, so the convention changed
between rounds without anyone saying so. The fit script prints both readings
every time it runs, and the test suite pins both.

## It moves with the model

The previous definition's scale was 5.8741, measured the same way on the same
543 games. A smaller residual means sharper percents, so a version change has
to re-measure and re-pin the scale rather than inherit it. The fit refuses to
write a weights file if the scale has moved, which is what stops an old
constant shipping on new weights.

---

*The record: [76 §4](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/76-sampler-of-record.md), [75 §4e](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/75-process-meter-foundations.md).*
