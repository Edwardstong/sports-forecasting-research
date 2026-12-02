# Sports forecasting systems: NBA and MLB

Two end-to-end systems that forecast every professional game, turn the forecasts into prices and run paper betting
strategies on them, live and around the clock, on cloud capture plus a local research lab.

This repository documents their design, the best model in each and the measured results. The source code and data
stay private because of data-vendor licences and credentials.

| | [NBA](nba/README.md) | [MLB](mlb/README.md) |
|---|---|---|
| **Question** | Which model forecasts NBA games best, and does it hold up live? | Can a bottom-up plate-appearance simulator forecast MLB games? |
| **Best model** | **E2**, a fitted blend of four models, and **P3**, a player plus-minus ridge regression with a box-score prior | **Model A**: a LightGBM plate-appearance model driving a 10,000-run Monte Carlo game simulator, plus a team Elo stack |
| **Forecast accuracy** | **68.4 %** of winners (log loss 0.600) on a sealed season of 1,228 games: best of 19 models, about 14 points above always picking the home team | **57.4 %** of winners (log loss 0.675) walk-forward over 2022–25; 57.7 % with the stacker |
| **Live results (paper)** | All four strategies built on P3 are up, **+2.7 % to +19.8 %** on money staked; 7 of the 10 single-model strategies are positive | Every game simulated 10,000 times and re-run when lineups post; 2,371 paper bets settled automatically |
| **Data and scale** | 46 paper strategies, 70 documented studies, ~27k lines of production code, 1,104 test cases | 2.1 million plate appearances and 27,740 games (2015–26), 5.4 million odds rows captured, 17 cloud services |
| **Live since** | October 2026 | July 2026 |

## Why sports

Sports are a clean laboratory for forecasting. Every forecast is scored within hours, the data is plentiful and
public, and sportsbooks publish real prices to make decisions against. That makes it possible to build the whole
loop, from raw data to a forecast to a decision to a settled result, and to measure each stage separately.

## The shared design

```mermaid
flowchart LR
  subgraph D["Data"]
    A["Live capture<br/>append-only, own clock"] --> B[("Point-in-time<br/>store")]
  end
  B --> G["Game model<br/>never sees prices"]
  B --> M["Market model<br/>de-vigged fair price"]
  G --> X["Decision rule<br/>edge filter · fractional Kelly · caps"]
  M --> X
  X --> L[("Paper ledger<br/>per strategy, versioned")]
  L --> C["Settlement and scoring<br/>accuracy · log loss · return"]
```

```mermaid
flowchart LR
  Q["Question"] --> O["Work order<br/>scope + approval"] --> S["Pre-registered spec<br/>sealed by file hash"] --> R["Run once<br/>frozen code"] --> V["Independent review<br/>reproduces every number"] --> F["Findings register<br/>every result kept"]
```

| Principle | How it is enforced |
|---|---|
| No look-ahead | Append-only raw data; reads only through an as-of layer; leakage assertions in feature builds |
| The model can't copy the market | The game model is blocked from odds by import rules and tests; prices enter only at the decision |
| No silent history rewrites | Every rule change gets a new version tag; each strategy has its own ledger |
| No p-hacking | Studies are pre-registered and sealed before outcomes are read; multiple-testing correction; minimum detectable effects stated in advance |
| Nobody grades their own work | A separate reviewer role re-derives results before they are accepted |
| What runs is what was tested | Live jobs run from frozen, tested releases; 2,200+ automated tests across the two systems |

## How it was built

I designed both systems and their research process, and made the modelling and evaluation decisions: what to test,
what counts as evidence, and when to stop. Most of the code was written by AI coding agents (Claude Code and
OpenAI Codex). They worked under a governance framework I wrote: scoped work orders, pre-registration, one root-cause
fix at a time, and an independent reviewer role. In practice, the project is as much about directing and auditing
automated engineers as about sports modelling.

## Repository map

- [`nba/`](nba/README.md): the NBA system, its 19-model tournament, the best models explained, and live results
- [`mlb/`](mlb/README.md): the MLB simulator, how a game is simulated, its accuracy, and how it runs live
- [`assets/`](assets/): charts (SVG; light and dark mode)

*All results are paper trading. Figures as of 2 December 2026.*
