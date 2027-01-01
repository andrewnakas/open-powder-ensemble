# open-powder-ensemble

An open-source machine-learning **research entry** in [PowderBench](https://powderbench.com), the
live mountain-snowfall benchmark. Every day, on GitHub Actions only, it forecasts every open round
of every in-season league for the **full station networks**, and submits through the same public
pull-request contract as every other player.

Research entries are declared in PowderBench's
[RULES.md](https://github.com/andrewnakas/powderbench/blob/main/docs/RULES.md). They:
- are maintainer-run and open-source
- follow the same cutoff and rules as everyone else
- never use other competitors' submissions

Its sibling [open-powder-ml](https://github.com/andrewnakas/open-powder-ml) is the deterministic
baseline this entry builds on.

## Standing

<!-- scoreboard:start -->
_Updated 2027-01-01 02:30 UTC from PowderBench leaderboards._

### alps — **#13** of 19 (Powder Accuracy 18.3, 56 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 43.8 | 1.30 | 0.469 | 0.041 | 41 |
| 2 | baseline-consensus | 34.4 | 1.37 | – | – | 47 |
| 3 | house-blend | 29.2 | 1.36 | 0.620 | 0.057 | 47 |
| 4 | baseline-ukmo | 29.0 | 1.54 | – | – | 47 |
| 5 | baseline-arome | 28.1 | 1.55 | – | – | 47 |
| 6 | baseline-openmeteo | 26.4 | 1.42 | – | – | 47 |
| 13 | **open-powder-ensemble** | 18.3 | 1.20 | 0.442 | 0.032 | 56 |

### era5 — **#None** of 17 (Powder Accuracy 48.8, 4 rounds, not yet ranked)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | open-powder-ml | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |
| None | **open-powder-ensemble** | 48.8 | 0.03 | 0.016 | 0.000 | 4 |

### japan — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.4 | 0.94 | 0.336 | 0.026 | 32 |
| 2 | house-gbm | 48.7 | 1.96 | 0.769 | 0.042 | 9 |
| 3 | house-analog | 46.2 | 2.04 | 0.802 | 0.049 | 9 |
| 4 | open-powder-ml | 39.6 | 1.08 | 0.366 | 0.028 | 33 |
| 5 | house-blend | 38.6 | 1.11 | 0.495 | 0.030 | 33 |
| 6 | baseline-ukmo | 31.8 | 1.27 | – | – | 33 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 27.5 | 0.78 | 0.353 | 0.022 | 27 |
| 2 | baseline-consensus | 26.8 | 0.80 | – | – | 27 |
| 3 | open-powder-ml | 25.6 | 0.81 | 0.299 | 0.019 | 27 |
| 4 | baseline-nbm | 23.4 | 0.72 | – | – | 27 |
| 5 | baseline-icon | 23.3 | 0.84 | – | – | 26 |
| 6 | baseline-ecmwf | 23.2 | 0.84 | – | – | 27 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 36.6 | 0.38 | 0.147 | 0.000 | 32 |
| 2 | house-gbm | 21.4 | 0.43 | 0.155 | 0.000 | 10 |
| 3 | baseline-consensus | 18.3 | 0.49 | – | – | 34 |
| 4 | baseline-openmeteo | 17.7 | 0.49 | – | – | 34 |
| 5 | baseline-ukmo | 15.5 | 0.50 | – | – | 34 |
| 6 | open-powder-ml | 15.3 | 0.51 | 0.189 | 0.001 | 34 |

### observers — **#2** of 22 (Powder Accuracy 30.9, 60 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 41.4 | 0.71 | 0.257 | 0.026 | 39 |
| 2 | **open-powder-ensemble** | 30.9 | 0.59 | 0.206 | 0.017 | 60 |
| 3 | baseline-consensus | 26.1 | 0.53 | – | – | 60 |
| 4 | house-gbm | 23.6 | 0.85 | 0.368 | 0.029 | 35 |
| 5 | house-analog | 23.3 | 0.85 | 0.371 | 0.030 | 35 |
| 6 | baseline-icon | 21.2 | 0.58 | – | – | 59 |

### resorts — **#None** of 17 (Powder Accuracy -5240.6, 4 rounds, not yet ranked)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 23.4 | 0.15 | – | – | 10 |
| 2 | baseline-zeros | 4.1 | 4.37 | 2.185 | 0.127 | 111 |
| 3 | baseline-climatology | 0.0 | 4.47 | 2.027 | 0.126 | 107 |
| 4 | baseline-openmeteo | -80.2 | 3.76 | – | – | 111 |
| 5 | baseline-gfs | -82.2 | 3.65 | – | – | 111 |
| 6 | baseline-persistence | -113.5 | 4.00 | – | – | 111 |
| None | **open-powder-ensemble** | -5240.6 | 1.09 | 0.398 | 0.061 | 4 |

### resorts-na — **#5** of 22 (Powder Accuracy 24.2, 57 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.5 | 2.00 | 0.781 | 0.061 | 25 |
| 2 | house-analog | 34.6 | 2.19 | 0.817 | 0.059 | 25 |
| 3 | deep-powder | 28.9 | 1.83 | 0.690 | 0.056 | 41 |
| 4 | baseline-wpc | 26.0 | 1.73 | 0.721 | 0.058 | 28 |
| 5 | **open-powder-ensemble** | 24.2 | 1.63 | 0.649 | 0.053 | 57 |
| 6 | baseline-consensus | 24.1 | 1.81 | – | – | 50 |

### stations — **#7** of 25 (Powder Accuracy 29.6, 63 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.3 | 1.12 | 0.402 | 0.034 | 42 |
| 2 | house-analog | 34.8 | 1.29 | 0.475 | 0.038 | 50 |
| 3 | baseline-consensus | 34.3 | 1.14 | – | – | 65 |
| 4 | house-gbm | 34.3 | 1.26 | 0.474 | 0.038 | 50 |
| 5 | open-powder-ml | 30.7 | 1.21 | 0.430 | 0.029 | 66 |
| 6 | baseline-wpc | 30.0 | 0.93 | 0.355 | 0.018 | 26 |
| 7 | **open-powder-ensemble** | 29.6 | 1.24 | 0.438 | 0.030 | 63 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 51.6 | 0.84 | 0.322 | 0.035 | 28 |
| 2 | open-powder-ml | 50.1 | 0.73 | 0.309 | 0.036 | 29 |
| 3 | baseline-consensus | 43.6 | 0.89 | – | – | 30 |
| 4 | baseline-ukmo | 40.5 | 1.07 | – | – | 30 |
| 5 | baseline-aifs | 37.4 | 1.21 | – | – | 30 |
| 6 | baseline-ecmwf | 36.9 | 1.00 | – | – | 30 |

<!-- scoreboard:end -->

## What's better than open-powder-ml

| | open-powder-ml | **open-powder-ensemble** |
|---|---|---|
| Inputs | 10 deterministic NWP models (Open-Meteo) | the same, **plus six lead-correct archives from [dynamical.org](https://dynamical.org)**: GEFS (31 members, 2020–), ECMWF ENS (51, 2024–), GFS (2021–), **HRRR 3 km with its own snowfall** (2018–), ECMWF **AIFS** (AI, 2024–) and **AIFS ENS** (51, 2025–) |
| Network stations | 2 models, quota-limited, partial | ensembles at **every** station (no API quota) |
| Snow physics | 2 m temperature rain/snow split and snow ratio | GEFS percent-frozen; **wet-bulb** rain/snow split and **850 hPa** snow ratio for ECMWF |
| Uncertainty | quantile GBM on model spread | quantile GBM on **82-member** predictive distributions, P(≥6″) from members |
| Training history | Open-Meteo archive from late 2024 | GEFS from **2020** (6 winters) + ECMWF ENS from 2024 |
| Post-processing | online bias | online bias + **stacking on the public baselines**: NBM, WPC percentiles, NDFD, consensus |

See [docs/METHOD.md](docs/METHOD.md).

## How it runs

The submission machinery is the same as open-powder-ml.

**`forecast.yml` (keeper):** a self-chaining job that loops for about 5.5 h.
- It submits a round as soon as it opens, updates it on newer 00Z/12Z cycles, and resubmits
  anything that never merged.
- It never acts within 45 min of a cutoff.
- It only competes in a league once a trained model exists for it, because raw ensembles are not
  worth a season score.

**`backfill.yml`:** harvests the ensemble archive.
- It runs one parallel job per league, time-boxed and resumable.
- Finished units go to the `ens-store` releases: the original one plus one per year (`ens-store-2026`, ...), because GitHub caps a release at 1000 files.

**`train.yml`:** retrains daily.
- It trains on the ensemble archive plus open-powder-ml's public deterministic feature store, with
  PowderBench truth.
- It promotes a model only through the backtest gate, into the `models` release.

**`watchdog.yml`** and **`scoreboard.yml`** work as in open-powder-ml.

## Local use

```bash
scripts/checkout_powderbench.sh
pip install -e '.[dev]' ./work/powderbench
ope rounds
ope run --dry-run --force -l stations     # full network: ensembles + featured multi-model
ope backfill -l alps --minutes 20         # harvest ensemble archive units
ope train --bundle nh --no-promote
```

## Data and licences
- Ensemble data: dynamical.org Zarr archives of NOAA GEFS and ECMWF IFS ENS, CC BY 4.0.
- Deterministic models: [Open-Meteo](https://open-meteo.com), CC BY 4.0.
- Truth: PowderBench and its sources.
- Code: MIT.
