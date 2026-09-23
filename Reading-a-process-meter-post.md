# Reading a process-meter post

A post carries one headline number and the handful of numbers that produced it.
Here is what each of them is, and — more usefully — what each of them is not.

## The headline percent

**The share of simulated games in which the home team's play came out ahead.**

It is a verdict on the game that was played, not a forecast of a rematch. It
says nothing about which team is better, and it is not a probability that the
home team "should have" won in any causal sense — it is the share of a
distribution that sits on one side of zero.

Read it against 50:

| The number | What it means |
|---|---|
| near 50 | the game was genuinely close on the merits, whatever the scoreboard read |
| far from 50, on the winner's side | the scoreboard and the process agree |
| far from 50, on the **loser's** side | they disagree — the interesting case |

The percent is shown as a whole number. The full precision exists, but a
tenth of a point of a simulated share is not information a reader should be
asked to weigh.

## The two inputs per team

**Success rate** — the share of that team's plays that gained expected points,
with a takeaway counted as one more play. **Yards per play** — its yards plus
any takeaway return yards, over the plays it actually ran.

These are the model's inputs, not the box score. Both fold takeaways in, and
they fold them differently, so neither will exactly match a stat line you look
up elsewhere. [The takeaway fold](The-takeaway-fold) explains why.

## Likely points

What a team with that success rate and that yards per play usually scores. The
difference between the two sides' likely points is the **deserved margin**, and
the headline percent is built from it.

A side's likely points are a plug-in on the average weights, so they will not
be exactly the centre of the simulated distribution — the draws smooth a team's
rate slightly toward the middle, which is deliberate and is what makes a
45-play game less certain than a 75-play one.

## What a post never claims

- that either team is better than the other;
- that the game would go the same way again;
- that anything outside pass and run plays mattered — no field goals, no punts,
  no returns except a takeaway's, no field position, no penalties. See
  [What counts as a play](What-counts-as-a-play);
- that the number is calibrated against who actually won. It is not, and it
  should not be: a meter that predicted results perfectly would be a meter that
  had stopped removing luck.

## The luck-merchant flag

Some posts carry it. It is the poster's display rule, not the model's, and it
has its own page: [The luck-merchant line](The-luck-merchant-line).

---

*The record: [75 §1, §6](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/75-process-meter-foundations.md).*
