# Home

**nfl_simulator** gives one deserve-to-win number per NFL game, from the plays
each team ran. Each team gets two numbers from its own plays — its success rate
and its yards per play, each folding a takeaway in — and weights fit on
2016–2023 turn those into likely points. Forty thousand draws per game turn the
two teams' uncertainty into a single share: **how often the home side's play
wins**. It is a verdict on a game already played, not a forecast.

This wiki explains the model one idea at a time, for a reader who wants the
explanation rather than the dated record. The numbered documents in
[`docs/research/`](https://github.com/dgrifka/nfl_simulator/tree/main/docs/research)
remain the record — every page here links its sources at the bottom.

## The pages

| Page | What it explains |
|---|---|
| [The process meter](The-process-meter) | The two inputs, the weights, and why the verdict is a distribution rather than a number |
| [What counts as a play](What-counts-as-a-play) | The one filter, and the long list of things deliberately left out |
| [The takeaway fold](The-takeaway-fold) | Why an interception is a play in one input and not in the other |
| [Why 40,000 draws](Why-40000-draws) | The per-game seed, and the rule that picked the draw count before the answer was known |
| [Why the scale is 5.4528](Why-the-scale-is-5.4528) | Counting the same noise once instead of twice, and the convention behind the last decimal |
| [Reading a process-meter post](Reading-a-process-meter-post) | What each number on a post is, and what none of them claims |
| [The luck-merchant line](The-luck-merchant-line) | The poster's display rule, which is not in the library |
| [Release history](Release-history) | What each version changed, v1.0 through v2.1.0 |
| [Glossary](Glossary) | Every term used on these pages, defined once |

## The previous model (v1, retired 2026-09-17)

Version 1 answered the same question a different way: it re-adjudicated a game
event by event, replacing each coin flip's realized Expected Points Added with
its expectation and bootstrapping the flips into a distribution. Its code is at
tag [v1.4.3](https://github.com/dgrifka/nfl_simulator/tree/v1.4.3); its pages
are grouped in the sidebar under *v1*, unchanged apart from a banner saying so.

## Links

- **The repository:** [github.com/dgrifka/nfl_simulator](https://github.com/dgrifka/nfl_simulator)
- **The write-up of the previous model for a general reader:** [Who Deserved to Win? Pricing Luck in NFL Games](https://medium.com/@dmgrifka_64770/who-deserved-to-win-pricing-luck-in-nfl-games-02d5ae4ced91) (Medium)
- **Data:** everything comes from the [nflverse](https://github.com/nflverse) project via [`nflreadpy`](https://github.com/nflverse/nflreadpy). The process meter reads play-by-play only; v1's dropped-pick and receiver-drop components read [FTN Data](https://ftndata.com)'s charting, delivered through nflverse.
