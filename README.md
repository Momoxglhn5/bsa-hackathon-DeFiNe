<!-- markdownlint-disable MD033 MD041 -->
<picture>
  <source media="(max-width: 520px)" srcset="./docs/assets/banner-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg">
  <img src="./docs/assets/banner-light.svg" width="100%" alt="DeFiNe, DeFi Dependency Risk Analysis. Team project from the BSA Hackathon at EPFL, October 2026. Morpho Blue, Pendle PT, STAY or EXIT decisions.">
</picture>

# DeFiNe — DeFi Dependency Risk Analysis

Team project · **BSA Hackathon at EPFL** · October 2026 · Belem Capital track: DeFi Risk Dependency Challenge

A read-only analysis tool for funds that borrow on **Morpho Blue** against **Pendle principal tokens (PTs)**. DeFiNe maps what a position depends on, measures what happens when one of those dependencies fails, and compares staying in the position with exiting it under explicit assumptions.

![Python 3.13](https://img.shields.io/badge/Python-3.13-0b1220?style=flat-square&logo=python&logoColor=7dd3fc)
![FastAPI](https://img.shields.io/badge/FastAPI-0b1220?style=flat-square&logo=fastapi&logoColor=7dd3fc)
![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-0b1220?style=flat-square&logo=pydantic&logoColor=7dd3fc)
![NumPy](https://img.shields.io/badge/NumPy-0b1220?style=flat-square&logo=numpy&logoColor=7dd3fc)
![React 19](https://img.shields.io/badge/React-19-0b1220?style=flat-square&logo=react&logoColor=7dd3fc)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-0b1220?style=flat-square&logo=typescript&logoColor=7dd3fc)
![Vite 7](https://img.shields.io/badge/Vite-7-0b1220?style=flat-square&logo=vite&logoColor=7dd3fc)
![Ethereum mainnet](https://img.shields.io/badge/Ethereum-mainnet-0b1220?style=flat-square&logo=ethereum&logoColor=7dd3fc)

[Offline jury demo](docs/demo/radar/README.md) · [Jury walkthrough](docs/demo/PARCOURS_JURY.md) · [Forecasting results](docs/demo/results/RESULTS.md) · [API contracts](CORE_ENGINES_INTEGRATION.md) · [Web app](frontend/README.md)

## Project Overview

DeFiNe follows one question: **if a dependency breaks, how much does the position lose, and should the fund exit?** The repository contains the full hackathon build:

- a **Python data pipeline** that collects Morpho, Pendle, Ethereum RPC and DefiLlama data and records the evidence behind every value;
- a **FastAPI backend** with the analytics engines: dependency graph, risk index, stress scenarios, Monte Carlo simulation and the STAY/EXIT decision engine;
- a **React web app** (Explore, Simulate, Decide, Graph) and a **static offline demo** for the jury;
- **forecasting research** with pretrained time-series models on Pendle PT prices.

Everything is read-only: the tool never signs or sends a transaction, and its outputs are conditional analyses, not investment advice.

## Problem & Solution

A fund that borrows USDC against a PT on Morpho Blue depends on a chain of components: the Morpho market, its oracle and interest-rate model, the loan token, the PT, its SY wrapper and the yield-bearing asset behind it. A failure anywhere in that chain can impair the position, and the cost of exiting depends on the position size, not on the spot price.

| Step | What DeFiNe does |
| --- | --- |
| **Discover** | Builds the position's dependency graph from API and on-chain data. Each link keeps its evidence and a verification status: confirmed, observed, hypothesis or unresolved. |
| **Quantify** | Applies an explicit failure scenario or Monte Carlo oracle paths and recomputes LTV, health factor and losses, only where they can be quantified. |
| **Decide** | Compares STAY and EXIT over a chosen horizon, using estimated carry, a size-specific exit quote and user-supplied probabilities, and reports the break-even probability. |

## Key Features

- **Evidence-backed data.** Pydantic v2 contracts with `Decimal` amounts. Assets are matched across protocols by address, never by symbol, and market, oracle and exit prices are kept as separate types. On-chain reads are proven with `eth_call` at a recorded block. Missing data stays `null` with an explicit status instead of a default value.
- **Dependency graph and exposure.** NetworkX graph of markets, oracles, PTs, SYs and tokens, with reverse propagation that lists the positions exposed to a given dependency without counting a position twice.
- **Stress scenarios.** Oracle manipulation, oracle outage, unauthorized minting and cross-chain failure, with before/after valuation, health factor and scenario losses.
- **Monte Carlo market risk.** Geometric Brownian motion paths of the Morpho oracle price over 1, 3 or 7 days: LLTV breach frequency with a Wilson 95% interval, terminal LTV quantiles, VaR and expected shortfall at 95%. Volatility can be calibrated from 30 daily log returns of RPC-proven oracle prices.
- **Risk index.** An ordinal 0–100 index over observable factors, reported with data coverage and confidence. It is masked when data is insufficient and never used as a probability.
- **STAY/EXIT decision engine.** Deterministic carry estimate, closing-plan preview (repay, withdraw, sell), exit cost from a sized quote, verdict, break-even probability and sensitivity. A Predictive mode uses a validated forecast bundle and otherwise falls back to the Normal mode.
- **Forecasting research.** Zero-shot benchmark of Chronos-2, TimesFM 2.5 and Chronos-Bolt against a no-change baseline on Pendle PT price histories, at 1, 3 and 7 days, with a prospective validation path before any forecast can reach the decision engine.

## System Architecture

<picture>
  <source media="(max-width: 520px)" srcset="./docs/assets/architecture-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/architecture-dark.svg">
  <img src="./docs/assets/architecture-light.svg" width="100%" alt="Morpho, Pendle, Ethereum RPC and DefiLlama feed an ingestion pipeline that stores DTOs, evidence and time series in SQLite and Parquet. A FastAPI backend runs the dependency graph, risk index, stress scenarios, Monte Carlo and decision engine. A React app and an offline jury demo present the results. Forecasting models reach the decision engine only through a validated bundle.">
</picture>

| Path | Contents |
| --- | --- |
| [`backend/app/adapters`](backend/app/adapters) | Morpho API, Pendle API and quotes, Ethereum RPC and DefiLlama clients |
| [`backend/app/ingestion`](backend/app/ingestion) | Collection, normalization, cross-protocol join, source verification, backfills |
| [`backend/app/models`](backend/app/models) | Data contracts: markets, positions, strategies, time series, evidence |
| [`backend/app/storage`](backend/app/storage) | SQLite store for DTOs and evidence, Parquet store for time series |
| [`backend/app/graph`](backend/app/graph), [`risk`](backend/app/risk), [`stress`](backend/app/stress), [`decision`](backend/app/decision) | Core analytics engines |
| [`backend/app/api`](backend/app/api) | FastAPI routes under `/api/v1` |
| [`frontend`](frontend) | React web app |
| [`ml`](ml) | Forecasting research: series adaptation, benchmarks, model runners, prospective validation |
| [`docs`](docs) | Demos, validation reports and implementation notes (in French) |

## Technical Approach

**Decision rule.** For a horizon *h*, the engine compares two values in USD:

```text
STAY = equity + net carry over h − Σ (probability × scenario loss)
EXIT = equity − exit cost
```

The break-even probability is the scenario probability at which the verdict flips, given the carry, the exit cost and the other scenarios. Probabilities are user inputs: the risk index is never converted into one. If the closing plan, the quote or a scenario loss is missing, the engine returns `INSUFFICIENT_DATA` instead of forcing a verdict.

**Data provenance.** Every API response is an envelope with a status, an as-of time, provenance, missing fields and warnings. Exit quotes are requested for the exact position size and expire, and a refused quote is reported as such. Synthetic (`DEMO`) and real (`REAL`) records are separated by a `data_mode`, and mixing them makes a comparison unavailable.

**Monte Carlo calibration.** The calibration takes one RPC-proven oracle price at each UTC midnight over 31 days, checks that each value matches its raw `eth_call` result at the same block, and annualizes the standard deviation of the daily log returns. Drift is fixed at zero. Any missing point makes the calibration unavailable rather than interpolated.

**Forecasting policy.** Pretrained weights are used without fine-tuning and compared on rolling windows against the no-change forecast. A forecast can only enter the Predictive mode as a validated bundle; otherwise the decision runs in Normal mode with unchanged values.

## Technical Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python 3.13, FastAPI, Pydantic v2, `Decimal`, NetworkX, NumPy, Uvicorn |
| Data | Morpho API, Pendle API, Ethereum JSON-RPC, DefiLlama, SQLite, Parquet (pandas, PyArrow) |
| Frontend | React 19, TypeScript 5.9, Vite 7, three.js, canvas force-directed graph |
| Forecasting | Chronos-2, Chronos-Bolt, TimesFM 2.5, Jupyter notebook for Colab |
| Quality | pytest, Vitest, GitHub Actions, markdownlint, actionlint, Gitleaks |

## Installation & Quick Start

Prerequisites: **Python 3.13** and **Node.js 22+**. No API key is needed for the demos. From the repository root:

```bash
python3.13 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements-analytics.txt
scripts/radar-dev.sh
```

Open <http://localhost:5173>. The script installs the frontend dependencies if needed and starts three processes:

| Process | Port | Data |
| --- | --- | --- |
| Backend, “Demo” dataset | 8001 | Synthetic dataset regenerated at each launch: 5 PT markets on Morpho Blue, 7 positions held by 4 simulated funds, 90 days of history |
| Backend, “Live market” replay | 8000 | Morpho and Pendle market recorded on 10 October 2026, with simulated funds |
| React app (Vite) | 5173 | The **DEMO / LIVE MARKET** chip in the top bar opens the Data drawer to switch datasets |

**Offline jury demo**, with no backend:

```bash
python3 -m http.server 8766 --bind 127.0.0.1 --directory docs/demo
```

Then open <http://127.0.0.1:8766/radar/> for the risk walkthrough and <http://127.0.0.1:8766/> for the forecasting demo.

**API only.** Start the backend and open the OpenAPI documentation at <http://127.0.0.1:8000/docs>:

```bash
backend/.venv/bin/python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000
```

**Real data collection** (network reads only). An Ethereum RPC URL is optional in `backend/.env`, see [`backend/.env.example`](backend/.env.example); a public RPC is used otherwise. The stores are written to `backend/data/`, which Git ignores.

```bash
backend/.venv/bin/python backend/scripts/finish_data.py --days 180
```

**Tests**, as run in CI:

```bash
backend/.venv/bin/python -m pytest -c backend/pytest.ini backend/app/tests -q
npm --prefix frontend ci
npm --prefix frontend test
npm --prefix frontend run build
```

The forecasting tests run in a separate CI job with their own environment: `pip install -r ml/requirements-dev.txt`, then `python -m pytest tests/ml -q`.

## Results & Demonstration

<img src="./docs/assets/demo-dependencies.png" width="100%" alt="Offline jury demo, step 1: dependency graph of a simulated 2 million dollar fund on a real Morpho market with a Pendle PT-siUSD collateral, each link labelled confirmed, observed, hypothesis or unresolved.">

*Offline jury demo (French UI), step 1: dependencies of a simulated USD 2M fund on a real Morpho × Pendle market, replayed from 10 October 2026.*

<img src="./docs/assets/demo-shock.png" width="100%" alt="Offline jury demo, step 3: an explicit 20 percent PT haircut produces a 400,000 dollar loss and reduces equity from 600,000 to 200,000 dollars, while the oracle health factor stays at 1.211.">

*Step 3: an explicit 20% haircut on the PT price costs USD 400,000 and leaves USD 200,000 of equity. The oracle price, and therefore the health factor, is unchanged.*

What the team measured during the hackathon:

- **Exit by size.** On the recorded real market, Pendle returned quotes for selling the PTs of simulated USD 1M and 2M funds and refused the USD 5M quote on that route. On this replay, the decision step reports `INSUFFICIENT_DATA` because closing feasibility is not proven, and the verdict is only explored once the user supplies closing assumptions.
- **Decision walkthrough on the synthetic Demo dataset.** A −15% oracle manipulation takes the Atlas Fund position from 80% to 94.1% LTV and makes it liquidatable. An unauthorized-mint scenario with a 20% haircut costs USD 800,000. With the computed carry and exit cost, the verdict flips from STAY to EXIT above a 4.14% weekly probability. See the [jury walkthrough](docs/demo/PARCOURS_JURY.md).
- **Monte Carlo on real oracle data.** Eleven daily oracle prices were collected and proven by RPC. Historical `eth_getCode` checks show that the oracle contract did not exist before 30 September 2026, so the 31-point window could not be filled yet and the calibration correctly returns `UNAVAILABLE`. Runs under an assumed volatility pass at 1, 3 and 7 days and are reproducible with a fixed seed. See the [validation report](docs/validation/monte_carlo_20261011/README.md).
- **Forecasting, exploratory.** On four PT histories, TimesFM 2.5 reduced the 7-day MAE by 13.2% against Chronos-2 and by 4.7% against the no-change forecast on a test set that had already been consulted. At 7 days, the 80% intervals covered 50% of the outcomes. None of these forecasts was validated or drives a decision. See the [comparison](docs/demo/results/RESULTS.md).

<img src="./docs/assets/forecast-demo.png" width="100%" alt="Offline forecasting demo: summary cards with the 7-day error comparisons and interval coverage, and a chart of 123 daily PT-reUSD closes with the TimesFM 2.5 median forecast and its q10 to q90 interval.">

*Offline forecasting demo (French UI), with recorded TimesFM 2.5 forecasts from a snapshot taken on 10 October 2026.*

## Team & Acknowledgements

Built by four contributors during the BSA Hackathon at EPFL, October 2026, for the Belem Capital DeFi Risk Dependency Challenge. Main areas, as recorded in the Git history:

| Contributor | Main areas |
| --- | --- |
| [Momoxglhn5](https://github.com/Momoxglhn5) | Repository and CI setup, core analytics engines (graph, risk, stress, decision, carry, closing plans), React web app, Demo dataset and jury walkthrough |
| [adamoujlouq179](https://github.com/adamoujlouq179) | Forecasting research and prospective validation, real data collection with sized quotes, dependency discovery, Monte Carlo validation on real oracle data, offline jury demo |
| [ZyadTajeddine](https://github.com/ZyadTajeddine) | Data pipeline foundations (contracts, Morpho and Pendle adapters, normalization, cross-protocol join, stores), Monte Carlo market-risk module and oracle-volatility calibration |
| [idk558](https://github.com/idk558) | Ethereum RPC adapter with on-chain verification of Morpho and Pendle, Pendle PT exit-price adapter, data API, source verification and regression tests |

Data comes from the public Morpho, Pendle and DefiLlama APIs and from Ethereum mainnet through JSON-RPC. The forecasting research uses the pretrained Chronos-2 and Chronos-Bolt models from Amazon and TimesFM 2.5 from Google.
