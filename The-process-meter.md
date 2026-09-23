# The process meter

**One number per game: how often the home side's play wins.**

The meter asks a narrow question. Given the plays each team ran in one game,
how many points does play like that usually score, and how often does the home
side's play come out ahead? It is a verdict on a game already played, not a
prediction about the next one.

## The two inputs

Each team gets two numbers from its own plays, and only two.

**Its success rate** — the share of its plays that gained expected points. A
play is a success when its expected points added (EPA) is *above zero*: the
offense is better off after it than before. That is nflverse's own `success`
flag, and the meter never recounts it.

**Its yards per play** — the yards it gained, divided by the plays it ran.

Both fold a takeaway in, and they fold it differently. That asymmetry has its
own page: [The takeaway fold](The-takeaway-fold).

## From two numbers to a verdict

A straight-line regression fit on the 4,190 team-games of 2016–2023 turns the
two inputs into **likely points**:

    likely points = -16.829 + 35.126 x success rate + 4.178 x yards per play

About a third of a point per percentage point of success rate, and about four
points per extra yard per play. The intercept is an extrapolation to a team
that gained nothing and succeeded at nothing, so it means nothing on its own.

A team's likely points *allowed* are simply the opponent's likely points
scored — the meter has no separate defensive model. The **deserved margin** is
the home team's likely points minus the away team's.

## Why it is a distribution and not a number

A team's success rate in one game is measured over 50-odd plays, so it is an
estimate, not a fact. Two teams with the same rate over 45 plays and over 75
plays are not equally well known, and a verdict that treated them as if they
were would be claiming more than it has.

So the meter draws, 40,000 times per game:

- the **weights**, from a Normal built on the regression's own uncertainty;
- each team's **true success rate**, from a Beta on its counts, which narrows
  as the team ran more plays;
- each team's **true yards per play**, from a Normal that narrows the same way.

Each draw gives a deserved margin. The meter is the share of those margins
that sit above zero, after allowing for the scoreboard wandering away from the
process — see [Why the scale is 5.4528](Why-the-scale-is-5.4528).

Every one of those distributions is *closed form*: each is written down
directly rather than searched for, so there is no sampler to run and nothing
to check for convergence. The whole thing scores a game in well under a
second.

## What it is not

It is not a ranking, and it is not a forecast. Stripping luck out of a game
was tested against predicting the next one and does not help. It is also not a
replay: nothing re-runs the game play by play, and nothing models play calling,
drive continuation or the clock.

---

*The record: [75 — The process meter: foundations](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/75-process-meter-foundations.md), [76 — The sampler of record](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/76-sampler-of-record.md).*
