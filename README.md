# NBA Game Prediction Model

A daily NBA prediction system: probabilistic models for game winners and total points, an honest evaluation against the betting market, and an automated paper-trading pipeline with a web dashboard.

**[▶ Live demo](https://nba-predictor-theta.vercel.app)** · UI language: English (Turkish available) · Source code: private (see [below](#source-code))

> ⚠️ **Paper trading only.** No real money is involved. Portfolio project, not betting advice. Not affiliated with the NBA.

![Today page of the live demo](docs/screenshots/today.png)

## Features

- **Daily predictions** for every NBA game: win probability for both models and the expected total points.
- **Paper trading**: a virtual bankroll bets where the model disagrees with the market by at least 3 points, sized with fractional Kelly and capped at 2% per bet.
- **Honest evaluation**: walk-forward backtests, calibration, log loss against the market, closing line value (CLV), t-statistics and drawdowns.
- **Automation**: a daily job settles bets, takes odds snapshots, predicts and publishes the demo data; cloud jobs record the closing lines while the laptop is off.
- **Dashboards**: FastAPI + React (TypeScript) and a Streamlit app, both in Turkish and English.

## How it works

```mermaid
flowchart LR
    A["nba_api<br/>games and box scores"] --> D[("SQLite")]
    B["The Odds API<br/>morning snapshot"] --> D
    C["GitHub Actions, triggered by cron-job.org<br/>closing-line snapshots"] --> D
    D --> E["Features<br/>Elo, team form, rest"]
    E --> F["Models<br/>logistic regression + Platt<br/>Ridge for totals"]
    F --> G["Edge and fractional Kelly<br/>paper bets"]
    G --> D
    D --> H["FastAPI"] --> I["React dashboard"]
    D --> J["Odds-free JSON export"] --> K["Vercel demo"]
```

1. **Data.** 13,000+ games since the 2016-17 season from `nba_api`, with possessions, pace and offensive/defensive ratings computed from the box scores. Odds come from The Odds API; Pinnacle's price with the margin removed is the market probability.
2. **Features.** Elo ratings (fixed FiveThirtyEight parameters), rolling team form, venue form, rest days and back-to-backs. Every feature uses only games played before tip-off, and tests check that changing a future result never changes a past feature.
3. **Models.** A logistic regression for the winner, calibrated with Platt scaling on earlier seasons' out-of-sample predictions. A Ridge regression with a Normal error distribution for total points, which gives P(over) for any line.
4. **Validation.** Walk-forward by season: each season is predicted by a model trained only on earlier seasons. Never a random split.
5. **Paper trading.** Predictions are append-only (SQLite triggers block edits). Bets are settled from official results, and each bet's CLV is measured against a closing snapshot taken shortly before tip-off.

## Results

Out-of-sample, 10,568 games (2018-19 → 2026-27):

| Model | Log loss | |
|---|---|---|
| Always pick the home team | 0.687 | baseline |
| Elo (calibrated) | 0.626 | |
| Logistic regression, Elo only | 0.626 | |
| **Logistic regression + team form** | **0.624** | live model, calibration error 0.006 |
| LightGBM | 0.635 | overfits; rejected |

![Model health page: calibration and log loss against the market](docs/screenshots/health.png)

**Against the market**, the model loses. On the games with historical closing odds, its log loss is 0.635 and the market's is 0.612. A betting backtest at those closing prices (a public-domain CC0 history that ends in early 2023) gives:

- **Winner bets:** about +2.4% ROI over ~1,900 bets, but t ≈ 1.2. That is not distinguishable from luck, and most of the profit comes from one short streak.
- **Total-points bets:** −6.4% ROI over ~3,350 bets, t = −3.1. That is statistically negative, so **totals betting is switched off**. The predictions are still recorded.

The live paper trading started in November 2026 and tells the same story so far: the closing line moves neither for nor against the model's bets. The sample is still far too small to conclude anything; see the [live demo](https://nba-predictor-theta.vercel.app/bankroll).

### Experiments are decided before they are run

To avoid fooling myself with many tries on the same data, every model change is pre-registered (metric, threshold and decision written down and committed) before its evaluation:

- **Travel features** (distance travelled, time-zone change, games in the last 4 days): log loss got *worse* by 0.0007, season-block bootstrap 95% CI +0.0002 … +0.0015. Rejected.
- **Totals relative to the league's scoring level**: met its rule, but the gain is negligible (bias 1.070 → 1.069 points). Adopted as written, with the finding recorded.
- **Model-free value bets** (other bookmakers' prices against Pinnacle's vig-free price): running as a separate paper experiment. It passes only if the mean CLV is above zero with t ≥ 2 after 200 bets.

## Engineering

- **Daily pipeline** on Windows Task Scheduler: idempotent steps, catch-up after days the laptop was off, waits for Wi-Fi after wake-up, and runs once a day whatever triggers it.
- **Closing lines from the cloud.** GitHub's own scheduler started only 2–3 of 30 daily runs, hours late, so cron-job.org triggers the workflow every 30 minutes. The workflow spends API credits only when a game tips off within 75 minutes and has no snapshot yet.
- **Alerts:** a Windows notification and an in-app banner when a run fails, closing lines are missing or API credits run low.
- **Quality:** 212 pytest tests (leakage, calibration, Kelly sizing, idempotency, settlement, API) and ruff, with a React type check and build on every push in GitHub Actions.
- **Typed API:** FastAPI with Pydantic models; the React app's TypeScript types are generated from the OpenAPI schema.
- **Odds-free public demo:** an export writes the dashboard's data as static JSON without bookmaker odds, and refuses to write a file if one slips through. The daily job pushes it and Vercel redeploys.

| Page | |
|---|---|
| ![Bankroll](docs/screenshots/bankroll.png) | ![Backtest](docs/screenshots/backtest.png) |

## Tech stack

**Python 3.12:** pandas, NumPy, SciPy, scikit-learn, LightGBM (evaluated), nba_api, SQLite, FastAPI, Pydantic, Streamlit, Plotly, pytest, ruff, uv<br>
**Web:** React 19, TypeScript, Vite, React-Bootstrap, ApexCharts, i18next<br>
**Infrastructure:** GitHub Actions, cron-job.org, Vercel, Windows Task Scheduler

## Source code

The repository is private because it contains historical bookmaker odds and odds snapshots that cannot be redistributed. I'm happy to walk through the code; reach me on [LinkedIn](https://www.linkedin.com/in/ozguraltinisik).

## Limitations

- No injury or lineup data. The model does not know who is playing, which is the main reason the market is better.
- Free data only, and only Pinnacle as the reference price.
- The live sample is small: weeks, not seasons.
- The pipeline runs on a laptop that has to be switched on once a day.

## What I learned

- **Beating a sharp betting market is very hard.** A well-calibrated model is not enough when the market knows the injury news first.
- **Evaluation design matters more than model choice.** Walk-forward validation, leakage tests and pre-registered decisions kept me from believing lucky backtests.
- **CLV is a faster and fairer signal than profit**, and it has to be measured against a snapshot taken after the bet, or it only measures the bookmaker's margin.
- **Schedulers fail quietly.** GitHub's cron, laptop sleep and a stale web server each broke the pipeline once, and alerts now surface such failures.

## Roadmap

- Decide the value-bet experiment after 200 settled bets.
- Add injury and lineup information if a free, reliable source exists.
- Move the daily job off the laptop.
