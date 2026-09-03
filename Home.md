# Home

**nfl_simulator** re-adjudicates one NFL game by neutralizing luck, not by
replaying plays. Most single-game outcomes mix what a team *did* (skill, and
the choices that flow from it) with what *happened to it* — which way a loose
ball bounced, whether a 48-yard field goal drifted inside the upright. For
each play whose outcome contains a coin flip, the simulator replaces the
realized Expected Points Added with its expectation, then re-flips every coin
many times. The result is a distribution over deserved margins and a
**deserve-to-win probability** for the game that actually got played —
plus a luck ledger showing exactly which events moved it.

This wiki explains the method one idea at a time, for a reader who wants the
explanation rather than the dated record. The numbered documents in
[`docs/research/`](https://github.com/dgrifka/nfl_simulator/tree/main/docs/research)
remain the record — every page here links its sources at the bottom.

## The pages

| Page | What it explains |
|---|---|
| [The one rule](The-one-rule) | The single neutralization rule every component follows, and the one dial that sets full versus partial |
| [What counts as luck, and what was refused](What-counts-as-luck) | Every candidate component, and why most were turned away |
| [Shrinkage](Shrinkage) | Why a team that recovered 10 of 12 fumbles is not an 83% team |
| [The field-goal make model](The-field-goal-make-model) | The kicker-hierarchical make-probability model: distance, weather, roof, elevation |
| [Dropped picks](Dropped-picks) | Interceptable throws that escaped — the defense's hands, priced |
| [Receiver drops](Receiver-drops) | The offense's mirror: catchable balls that hit the ground |
| [The possession cap](The-possession-cap) | Why one drive can book at most its largest single "what if" |
| [What the verdict covers, by season](What-the-verdict-covers-by-season) | One verdict per game; which luck components feed it depends on the season |
| [Reading a deserve-to-win figure](Reading-a-deserve-to-win-figure) | How to read the distribution, the ledger, and the three verdict buckets |
| [Release history](Release-history) | What each version changed, v1.0 through v1.4.1 |
| [Glossary](Glossary) | Every term used on these pages, defined once |

## Links

- **The repository:** [github.com/dgrifka/nfl_simulator](https://github.com/dgrifka/nfl_simulator)
- **The write-up for a general reader:** [Who Deserved to Win? Pricing Luck in NFL Games](https://medium.com/@dmgrifka_64770/who-deserved-to-win-pricing-luck-in-nfl-games-02d5ae4ced91) (Medium)
- **Data:** everything comes from the [nflverse](https://github.com/nflverse) project via [`nflreadpy`](https://github.com/nflverse/nflreadpy); the dropped-pick and receiver-drop charting is [FTN Data](https://ftndata.com)'s, delivered through nflverse.
