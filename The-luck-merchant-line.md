# The luck-merchant line

**This is a display rule, and it is not in the library.**

The account that publishes these verdicts calls a team a *luck merchant* when
it **won the game** and its deserve-to-win share, shown as the post shows it,
comes in at **47 or less**.

That is the whole rule. It belongs to the poster, not to the model. Nothing in
`nfl_simulator` rounds a percent, applies a threshold or flags a game — the
library hands back a share between 0 and 1 and stops there.

## Why the rule reads the shown number

The line is applied to the **whole percent the post displays**, not to the
underlying share. That distinction is not pedantry: a share of 0.4755 is below
0.48 as a float, but it displays as 48, and 48 is not under the line. Reading
the float and reading the post give different answers on games like that, and
the published rule is whichever one a reader can check for themselves — the
number on the image.

## Why 47 and not 50

A team that won with a share just under 50 was not robbed; it was in a game the
process called a coin flip. The line sits far enough below 50 that a flag means
the process and the scoreboard genuinely disagreed, and close enough that it
fires a few times a week rather than once a month. At the current line the
flagged count is stable across random seeds, which is one of the three
conditions the draw count had to meet — see
[Why 40,000 draws](Why-40000-draws).

## Where it is not

Not in `process_meter`. Not in the weights artifact. Not in any test in the
repository. If you are reading the library looking for the threshold, you will
not find it, and that is deliberate: a display convention that lived in the
model would make the model's output depend on how somebody chose to draw it.

---

*See also: [Reading a process-meter post](Reading-a-process-meter-post).*
