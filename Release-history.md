# Release history

Every release is a ship record in the numbered documents, with its gates
fixed before the code was measured. This page is the short version — what
each version changed and how much actually moved. It runs newest first. All corpus counts are over
the 2,761 games of 2016–2025 unless a row says otherwise.

## v2.1.3 — the README catches up

No number moves and no code changes. The README's status names the current
release, its layout table lists every tracked directory, and its quickstart says
that the ingest command also caches FTN charting, which only the previous model
read. The publication checklist is marked as run. Every verdict is identical to
v2.1.0.

## v2.1.2 — the checks prove more

No number moves. The automated checks now build the package the way a user
installs it and confirm the committed weights load from that install, where
before they tested only the source tree. Three tests fail if any file states a
different version, and the library reads its own version from the installed
package rather than repeating it by hand. Every verdict is identical to v2.1.0.

## v2.1.1 — a lighter install

No number moves. The packages that only the previous model's research scripts
import — the sampler stack, scikit-learn, plotly and the NetCDF backends — move
out of the core dependencies into a `research` extra, so installing the library
to score games no longer installs a sampler. The package description is
rewritten for the process meter. Every verdict is identical to v2.1.0.

## v2.1.0 — the process meter (docs 75, 76)

A different model, not a new version of the old one. The event-by-event
adjudication is retired; the verdict now comes from two numbers per team — its
success rate and its yards per play, each folding a takeaway in — through
weights fit on 2016–2023 and 40,000 draws per game at a scale of 5.4528.

**v2.0.0 was never cut.** The library's version number tracks the model label
rather than the package's own history, and v2.0 was the two-week interim
definition that preceded the takeaway-fold fix: it charged a takeaway as a play
in *both* inputs, and it was posted but never released as a library.

What v2.1 changed against that interim definition is one denominator. Yards per
play credits a takeaway's return yards and divides by the team's own plays
alone, so a team is no longer charged a play in its yards per play for
intercepting the ball ([The takeaway fold](The-takeaway-fold)). The published
percent moves about 2 points on a typical game. It does not forecast the next
game better — the gap is −0.0007 log loss with an interval of [−0.0018,
+0.0004], which does not clear zero — and it describes the finished game
markedly better, Brier 0.1503 to 0.1436 and log loss 0.4554 to 0.4376. It was
adopted on the definition rather than on the numbers, and the record says so in
those words.

The scale moved with the model, 5.8741 to 5.4528, so the percents are sharper
by construction ([Why the scale is 5.4528](Why-the-scale-is-5.4528)).

---

# v1 (retired 2026-09-17)

Everything below is the previous model. Its code is at tag
[v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3).

## v1.0 — the original adjudication

The Phase 2 simulator: fumble recovery neutralized in full at class-specific
league rates, field goals partially against each kicker's shrunk make
probability, under the one rule and the two-layer bootstrap (docs 05, 05b).
Validated by a pre-registered rematch check: deserve-to-win is non-inferior
to the actual result at predicting a rematch (doc 05b §11, quoting doc 07's
−0.00159 mean paired Δ log loss).

## v1.1 — weather, and extra points

The make-probability model gains roof, wind and temperature, and extra
points become a priced component sharing the kicker effect. 7,507 of 10,731
field goals repriced by more than half a point of make probability, mean
absolute shift 2.27 pp — and systematically by roof: indoor kicks +2.8 pp,
outdoor −0.2 pp, closing a ten-season one-directional mispricing. Game
level: 47 of 2,761 deserve-to-win winners flip (doc 05b §11).

## v1.2 — the fumble widening (doc 19)

The fumble component moves from *recovery* to *retention* and runs on every
fumble with a resolved disposition — out-of-bounds fumbles included, since a
ball rolling out is a branch the fumbling team keeps. 6,505 fumbles now
priced (league retention 56.48%), 591 new ledger rows across 529 games. The
Monte Carlo floor was measured, not assumed: re-running v1.2 at a different
seed flips one game, so the 49 flips against v1.1 are the component's doing
(doc 19 §1, §4).

## v1.3 — three corrections (doc 31)

The release that fixed the kicking stack: the make-probability refit without
blocked kicks, the read side that had never applied three fitted parameters,
and the exclusion of 302 blocked kicks from the ledger (a block is not an
observation of make probability — the ball never flew). The median game with
a kick moves 0.108 points of deserved margin; 33 of 2,761 verdicts change
hands. The decomposition shows the shapes differ: the refit and read-side
fix are broad and shallow, the exclusion narrow and deep — median zero
across all games, 2.68 points on the 287 games with a blocked kick (doc 31
§1, §3).

v1.3 also made a permanent addition to the ship template: **the round trip**
— fit → artifact → production read → reprice, agreeing on every kick in the
fitted population — after that check found the read-side defect a formality
was expected to find nothing (doc 31 §7).

The adjudication v1.3 ships was later given a public name — it is the
2016–2025 fumbles-and-kicks coverage, `strict` in filenames and the
`edition` field — when the hands-on-the-ball class was enacted beside it
(doc 31 §9a; see
[What the verdict covers, by season](What-the-verdict-covers-by-season)).

## v1.4 — stadium elevation (doc 68)

The simulator now knows how high the stadium is: one term joins the
make-probability model, worth **+4.09 pp** of make probability on a 45-yard
kick in Denver. Change at the verdict level is deliberately small — 34 games
move ≥ 1 pp of deserve-to-win share, 22 of them beyond what a different
random seed can produce, and **not one clear flip is created or destroyed**;
the eight bucket moves are all band-edge arithmetic (doc 68 §1, §4). Nine of
the ten largest movers are games played in Denver, and the Denver-excluded
refit is what says the term is elevation rather than a Denver dummy (doc 68
§4c; doc 67 §4).

## v1.4.1 — row-order invariance (doc 73)

A robustness release. A fresh-clone audit — rebuilding the pipeline from
nothing but the README — turned up a tiny disagreement with the maintained
cache (1.14e-06 points of deserved margin on the checked game) and, in
diagnosing it, a real defect: the pipeline was reading meaning from row
position, in seeded draws taken before their frame was sorted. The fix is
one rule: every frame is sorted to a total order (`game_id`, `play_id`)
before any step that reads row position; no formula, prior, rate or cap rule
changed (doc 73 §1, §3). The defect is established and pinned independently
by permutation tests: with values held fixed, order alone now moves nothing
(doc 73 §1, C-1 note; §4).

The correction note matters as much as the fix. Amendment C-1 established
that the originally observed 1.14e-06-point move was **not** an order effect
at all — upstream nflverse had revised the 2020 play-by-play EPA/WP values
after the maintained cache was pulled, a data-freshness effect reaching
every margin through the fitted EPA-to-points slope (doc 73 C-1 note).

Re-shipping both coverage levels at canonical order moved 11 of 3,900
adjudications, all in the third or fourth decimal of a point; no verdict
bucket and no deserved-margin sign changed. The largest move in the whole
record is one 55–59 yd field goal (`2016_10_ATL_PHI`, 1.9e-02 points), and
the moved games are asserted on every test run from committed fixtures
(doc 74 §2).

---

*The record: docs 75, 76 for v2.1.0; docs 05b, 19, 31, 68, 73, 74 for v1. Also quoted here: docs 05, 07, 67.*
