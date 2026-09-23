# The takeaway fold

An interception or a lost fumble is not a play the taking team ran. It is also
plainly part of what that team did. The fold is how the meter counts it, and
since version 2.1 it counts it **asymmetrically** — one way in the success
rate, another in yards per play.

## The arithmetic

Write N for a team's own plays, K for its own successes, T for its takeaways
(T_s of them successful for the taker), Y for its own yards and R for the yards
it returned those takeaways for:

    success rate   = (K + T_s) / (N + T)
    yards per play = (Y + R) / N

A takeaway is **one more play** in the success-rate denominator. It is **not**
a play in the yards denominator, but its return yards are in the numerator.

## Why the two halves differ

A takeaway is an event the defense made happen, so counting it as a play its
team ran is fair in a rate: the team had N + T chances to do something good and
did K + T_s of them.

Charging it as a play in *yards per play* is not fair, and that is the
objection version 2.1 answers. Yards per play asks "how far did this team go
each time it ran a play". A team that intercepts a pass did not run a play; it
gained yards without spending one. Dividing by N + T would mean a defense's
yards per play went **down** for taking the ball away, which is exactly
backwards.

So the numerator gets the return yards and the denominator stays at the plays
the team actually ran. The consequence is that yards per play is now always at
or above raw yards over plays, where before it could sit below.

## When a takeaway is a success

By the sign of the offense's expected points on that play. If the offense lost
expected points on it, the takeaway is a success for the team that took the
ball. EPA of exactly zero, or missing, is a **failure** — there is no tiebreak.

In practice this is nearly a formality: 99.4% of the 6,574 takeaways in
2016–2026 carry negative EPA for the offense. The point of reading the sign
rather than assuming it is that the rule is stated and checkable, not that it
changes many rows.

## What counts as a takeaway, and what the yards are

An interception, or a fumble the opponent lost. The credited yards are:

- for a pick, its return yards;
- for a lost fumble, the recovery yards of whichever side recovered it — first
  recovery if the defense got it first, second if it got it on the second
  recovery;
- nothing at all for a fumble that went out of the end zone, which has no
  recovery and no yards.

A negative return stays negative. A pick the interceptor fumbles straight back
carries both flags, and its credited yards are the pick's.

## What it moves

The fold is the whole of version 2.1, and against the version before it — which
charged the takeaway as a play in both inputs — the published percent moves
about 2 points on a typical game. It does not forecast the next game any better;
it describes the finished one better. It was adopted on the definition, not on
the numbers, and the research record says so in those words.

## Two sample sizes

Because the two inputs are now taken over different play counts, the draws need
two sample sizes: the rate draw narrows by N + T and the yards draw by N. That
seam is explicit in the code — the posterior carries both — rather than folded
into the yards spread, which is how an earlier version had to do it.

---

*The record: [75 §1, §3](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/75-process-meter-foundations.md), [76 §5](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/76-sampler-of-record.md).*
