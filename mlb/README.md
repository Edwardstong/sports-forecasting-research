# MLB: a plate-appearance simulator for every game

**Status:** ran live for the 2026 season from late July, on paper, and is now in the off-season ahead of 2027.
**Scale:** ~89k lines of core Python plus research code, ~1,100 test cases, 2.1 million plate appearances
(2015–2026, 27,740 games) for training, and 5.4 million odds rows captured live.

## The approach

A baseball game decomposes into discrete, well-measured events: plate appearances. Instead of predicting the winner
directly from 27,740 games, the model learns what happens in **one plate appearance** from about 1.9 million of them,
then plays the game out thousands of times. Every forecast can be traced back to the matchup probabilities that
produced it.

## Architecture

```mermaid
flowchart TB
  subgraph CAP["Capture · cloud VM, 17 services"]
    ODDS["Odds: 8 sportsbooks<br/>every 15 min, 5 min near game time"] --> TAPE[("Append-only tapes<br/>stamped by our own clock")]
    PM["Prediction-market<br/>order books"] --> TAPE
    LU["Lineups · results ·<br/>weather"] --> TAPE
  end
  TAPE --> ING["Daily ingest +<br/>12-check audit"]
  ING --> FEAT["Feature build<br/>leakage assert"]
  FEAT --> SIM["Model A · simulator<br/>(diagram below)"]
  SIM --> STK["Stacker<br/>+ team Elo"]
  TAPE --> MB["Model B · market<br/>de-vig: Shin / multiplicative"]
  STK --> DEC["Decision<br/>gates · blend · ¼-Kelly"]
  MB --> DEC
  DEC --> LED[("Paper ledgers")]
  LED --> SET["Settle every 15 min<br/>accuracy · P&L"]
  SET --> MON["Dashboard · digests ·<br/>dead-man heartbeat · backups"]
```

The cloud VM runs capture and live decisions (systemd: 17 services, 12 timers); a separate machine is the research
lab. Data flows down to the lab, and results flow back up through tested releases.

### Model A: how one game is simulated

```mermaid
flowchart TB
  F["146 features per plate appearance<br/>game state · batter & pitcher outcome rates<br/>(4 windows, shrunk) · park · weather · log5 priors"] --> PA["LightGBM multiclass model<br/>10 outcomes: K, BB, HBP, 1B, 2B, 3B, HR,<br/>ground-ball out, fly-ball out, error<br/>trained on ~1.9M plate appearances"]
  PA --> LOOP{"Simulate the game<br/>one plate appearance at a time"}
  TR["Base-out transition table<br/>240 empirical cells,<br/>by runner sprint speed"] --> LOOP
  BP["Starter leash +<br/>bullpen tiers"] --> LOOP
  LOOP -->|"10,000 games ·<br/>re-run ~75 min before first pitch<br/>when lineups post"| OUT["Win probability ·<br/>run distributions · totals"]
```

Each simulated plate appearance draws an outcome from the model's 10-way probability. The transition table moves
the runners, and the bullpen model decides when the starter leaves. A logistic **stacker** then combines the
simulator's win probability with 42 game-level features, and a team Elo rating was later added to that stack.

## The best model, and how good it is

- **Accuracy:** in walk-forward tests over the 2022–2025 seasons (each game forecast using only earlier data), the
  simulator picks **57.4 %** of winners (log loss 0.675), and the stacker on top of it **57.7 %**. Baseball games are
  close to coin flips (a coin scores log loss 0.693), so even a strong model lives in a narrow band above 50 %.
- **A measured gain from team Elo:** adding a results-only team Elo rating to the stack improved walk-forward log
  loss by 0.0024, with a 95 % interval of 0.0014–0.0034 that is clear of zero.
- **Accuracy that can be trusted:** an earlier recipe had reported 59.7 %. I traced the extra two points to a leak
  (each game's *end-of-game* lineup, substitutions included, was being used as the pregame lineup), fixed it at the
  source, and re-ran every comparison. Every figure above is from the corrected data.

## Running it live

From late July 2026, every MLB game was forecast automatically:

- odds from 8 sportsbooks and prediction-market order books captured every 15 minutes, every 5 near game time:
  **5.4 million odds rows** in one season;
- each game simulated **10,000 times**, then re-simulated about 75 minutes before first pitch, when lineups post;
- paper bets settled every 15 minutes, with a daily 12-check data audit, a dead-man heartbeat and automatic backups;
- **2,371 paper bets** across the strategies, each with its own versioned ledger.

## What the research found (selected)

| Question | Answer |
|---|---|
| Does a team Elo rating add information to the simulator? | Yes: log loss −0.0024, interval clear of zero. It was added to the live stack. |
| Do weather, catcher framing, bullpen availability or minor-league priors improve the simulator? | No detectable gain in walk-forward tests, so they were removed to keep the model lean. |
| Do fielding range (outs above average) or batted-ball quality improve the plate-appearance model? | No: both scored worse on held-out data, so neither was adopted. Every change must pass a plate-appearance-level test first. |

## Rigor built into the system

- **Point-in-time features**: every rate is shifted to data captured before the decision, and a leakage assertion
  runs inside the feature build.
- **Market-blind game model**, enforced by import rules: odds enter only in the market model and the decision layer.
- **Walk-forward evaluation only**; standard errors clustered by slate date.
- **Sealed backtests**: code-freeze hashes, sealed outcome folders read once, Holm correction for multiple tests,
  minimum detectable effects stated in advance.
- **Version tags on every rule change**, one home per tunable number, and independent review roles: nobody grades
  their own work.

## What I learned

- **Decompose the problem.** Modelling the plate appearance instead of the game turned 27,740 training examples into
  about 1.9 million, and made every forecast explainable.
- **Re-derive before you believe.** The lineup leak surfaced when the same recipe was re-run on a rebuilt lineup
  table; a leakage assertion now runs inside every feature build.
