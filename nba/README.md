# NBA: forecasting every game with a player-level model

**Status:** live since October 2026, on paper (no real money is staked by the system).
**Scale:** ~27k lines of production Python, ~20k lines of tests (1,104 test cases), ~150k lines of research code,
528 commits, 170 documented work orders, 70 studies, 46 paper strategies tracked in parallel.

## The approach

Every NBA game gets a win probability, a point margin and a total from a **game model that never sees betting
prices**. A separate decision layer compares those forecasts with sportsbook prices and places paper bets, each
strategy in its own ledger with its own version history. Models are judged on accuracy and log loss on games they
have never seen. Strategies are judged on their live return on money staked.

## Architecture

```mermaid
flowchart LR
  subgraph CAP["Cloud capture · runs 24/7"]
    OD["Odds feed<br/>~9 sportsbooks"] --> TAPE[("Append-only<br/>data tape")]
    INJ["Injury reports,<br/>projected lineups"] --> TAPE
    BOX["Box scores,<br/>play-by-play"] --> TAPE
  end
  TAPE -->|read-only mirror| ASOF["As-of reader<br/>sees only what was<br/>known at that moment"]
  subgraph LAB["Model lab"]
    ASOF --> FE["Feature engine"]
    FE --> GM["Game model<br/>never sees prices"]
    ASOF --> MM["Market model<br/>de-vig · fair price"]
    GM --> DE["Decision engine<br/>edge filter · ¼-Kelly · caps"]
    MM --> DE
  end
  DE --> LED[("Paper ledgers<br/>one per strategy")]
  LED --> SET["Settle results<br/>accuracy · P&L"]
  SET --> OUT["Dashboard · alerts"]
```

Each design choice blocks a known way that sports models fool their builders:

| Rule (enforced in code or tests) | Failure it prevents |
|---|---|
| Raw data is append-only; every read goes through an as-of reader | look-ahead: training or deciding on data that did not exist yet |
| The game model has no access to odds, prices or line movement | a "model" that just echoes the market back and looks accurate |
| Every number lives in one config file; each effect (rest, travel, injuries) has one owning layer | two layers double-counting the same effect, or silently cancelling each other |
| Each strategy is a separate config with its own ledger and version tag; changing one leaves the rest byte-identical | quietly rewriting history when a rule changes |
| Jobs run from frozen, tested releases, never from the working folder | an edit in progress reaching the live system |
| Studies are pre-registered and sealed by file hash before results are seen, then re-run by an independent reviewer | p-hacking, tuning until the backtest is green |

## The best models, explained

### 1. The forecaster: E2, a fitted blend, and P3, a player model

Before trusting any strategy, I ran a **model tournament**: 19 models from six families (team ratings, Elo, Kalman
filters, player-based ratings, machine learning, possession-by-possession simulators), each frozen and then scored
**once** on every game of the 2024-25 season (1,228 games), using no market data at all.

![NBA model tournament](../assets/nba_tournament.svg)

- **P3, the player model**: rates every player from the score while he is on the floor. It is a weighted ridge
  regression on possessions (offence and defence terms per player, a regularized adjusted plus-minus), shrunk toward
  a prior built from his box-score line. Older games fade with a fitted half-life, and last season counts half. A
  game forecast adds up the ratings of the players expected to play, weighted by expected minutes. The version that
  reads the morning injury list removes ruled-out players and hands their minutes to teammates.
- **E2, the blend**: non-negative weights summing to one over four models (P3, the team-rating ridge T2, an
  elastic net with player features L1p, and a possession simulator S3p). The weights are fitted separately for the
  winner (on log loss), the margin and the total (on squared error), only on games already played, and refit weekly.
- **Result**: E2 and P3 finish first and second, at **68.4 %** and **68.2 %** of winners (log loss 0.600). That is
  about 14 points above always picking the home team (54.5 %) and ahead of FiveThirtyEight-style Elo (65.0 %). A
  perfect pre-game forecast would reach only about 70–73 %, because a game's own randomness is about 12–13 points of
  margin, so the best models sit close to that ceiling. XGBoost, a neural net and the simulators did not beat the
  carefully regularized player model.

### 2. The live test: does the tournament's ranking hold up?

The forecasts feed 46 paper strategies. Each bets only when a sportsbook's price beats the model's fair price by
0.75–8 %. An edge above 8 % is treated as a sign the model is missing news, not as a bargain. Stakes are a quarter
of the Kelly fraction, capped at 2 % of the fund per bet and 6 % per day.

![Live paper results by tournament model](../assets/nba_live_paper_roi.svg)

The chart shows the ten strategies that each bet one tournament model's forecast directly. **The live ranking matches
the tournament's.** All four strategies built on P3 are up, led by **P3 with the injury list: +19.8 % on money
staked over 94 bets**. The E2 blend's main strategy is up 8.8 % over 110 bets, and seven of the ten are positive.

## What the research found (selected)

| Question | Answer |
|---|---|
| Does knowing who plays improve the forecast? | Yes. Reading the injury list improves P3's log loss by 0.004, and projected lineups add about as much again. Live, the injury-list version is the best strategy (+19.8 %). |
| Do learned models (logistic, XGBoost, random forest, SVM, neural net, stacking) beat the rating models? | No. A well-regularized player rating matches or beats them; on score-only features the choice of learner doesn't matter. |
| Do possession-by-possession simulators beat direct ratings? | No. Simulating every possession costs far more compute for no gain in accuracy. |
| A strategy's live record differed sharply from its backtest. Was it a bug? | An independent audit rebuilt every stake to the cent and found no defect: the live ledger is correct. |

## What I learned

- **Simple, well-regularized models win.** A ridge regression with a sensible prior matched or beat XGBoost, neural
  nets and full game simulators, and it is fully explainable: every forecast is a sum of player ratings.
- **Most of the engineering is protection from yourself**: point-in-time data, sealed tests, frozen releases and an
  independent reviewer are what make a number trustworthy.
- **Separate the forecast from the decision.** A game model that never sees prices can be judged on its own, and each
  betting rule can be changed without touching it.
