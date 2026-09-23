# Why 40,000 draws

The published number is an average over random draws. A number that changes
when you re-run it is not publishable, so two things had to be settled before
the draws could be the number of record: **which random seed**, and **how
many draws**.

## The seed: one generator per game

The lazy implementation runs one random-number generator down a whole batch of
games. That makes a game's draws depend on its position in the batch and on
which games sit beside it — so a game scored on the night it finished and the
same game scored again inside a full week's run come out differently. For a
published verdict that is not acceptable.

The rule is **one generator per game**, seeded from a constant and a stable
hash of the game id:

    seed for a game = the first 8 bytes of sha256("0:2025_01_CIN_CLE")

SHA-256 and never Python's built-in `hash()`, which is scrambled differently in
every process and so gives a different answer every run.

What this buys: five games scored alone, scored together in a batch, and scored
in the reversed batch agree to **0.0e+00** — bit for bit. A game's percent
depends on the game and nothing else.

## The draw count: a rule written before the answer

The draw count was chosen by a rule fixed in advance, not picked after looking.
The candidates were 4,000, 16,000 and 40,000, and the rule was: take the
**smallest** count that meets all three conditions on the 543 check games.

| Condition | What it asks |
|---|---|
| **Fidelity** | the draws do not cost accuracy against the closed-form percent they replace |
| **Seed stability** | over ten different seeds, a game's largest minus smallest percent has a median at or below 0.50 points and a largest at or below 1.50 |
| **Flag stability** | the count of flagged games moves by at most 3 of 543 across those seeds |

## What it returned

| draws | median seed move | largest move | fidelity | seed stability | flag stability |
|---|---|---|---|---|---|
| 4,000 | 1.142 | 2.908 | pass | **fail** | pass |
| 16,000 | 0.553 | 1.669 | pass | **fail** | pass |
| 40,000 | 0.358 | 0.910 | pass | pass | pass |

Fidelity and flag stability were met at every count — at 40,000 the accuracy gap
against the closed-form percent is −0.0001 with an interval of [−0.0013,
+0.0009], so the draws cost nothing. Seed stability is what separates them, and
16,000 missed **both** halves rather than only the median.

40,000 is therefore the smallest count that earns the publication, and the rule
picked it rather than a preference did.

## The wobble really is just Monte Carlo noise

Worth checking, because if the movement across seeds came from something
structural in how the draws are taken, more draws would not fix it. Monte Carlo
error — the randomness of drawing a finite sample — falls as one over the
square root of the count. From 1.142 at 4,000 that predicts 0.571 at 16,000 and
0.361 at 40,000. Measured: 0.553 and 0.358.

That is the mechanism confirmed, not just the outcome.

50,000 was considered and declined: another tenth of a point off the median
move is not a reason to reopen a rule that was written down in advance.

---

*The record: [76 §2, §3](https://github.com/dgrifka/nfl_simulator/blob/main/docs/research/76-sampler-of-record.md).*
