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
_Updated 2026-12-28 02:53 UTC from PowderBench leaderboards._

### alps — **#15** of 19 (Powder Accuracy 21.1, 52 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.9 | 1.33 | 0.480 | 0.041 | 37 |
| 2 | baseline-consensus | 39.0 | 1.38 | – | – | 43 |
| 3 | house-blend | 36.8 | 1.34 | 0.614 | 0.056 | 43 |
| 4 | baseline-openmeteo | 36.3 | 1.38 | – | – | 43 |
| 5 | baseline-icon | 35.8 | 1.39 | – | – | 43 |
| 6 | baseline-ukmo | 35.2 | 1.55 | – | – | 43 |
| 15 | **open-powder-ensemble** | 21.1 | 1.20 | 0.440 | 0.032 | 52 |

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
| 1 | house-gbm | 62.9 | 1.11 | 0.431 | 0.028 | 5 |
| 2 | house-analog | 57.2 | 1.28 | 0.485 | 0.042 | 5 |
| 3 | deep-powder | 51.0 | 0.65 | 0.236 | 0.020 | 27 |
| 4 | open-powder-ml | 41.4 | 0.74 | 0.249 | 0.023 | 28 |
| 5 | house-blend | 39.8 | 0.84 | 0.376 | 0.026 | 29 |
| 6 | baseline-ukmo | 34.2 | 0.94 | – | – | 29 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.9 | 0.72 | 0.326 | 0.021 | 23 |
| 2 | baseline-nbm | 30.6 | 0.63 | – | – | 23 |
| 3 | baseline-consensus | 29.3 | 0.78 | – | – | 23 |
| 4 | open-powder-ml | 28.7 | 0.77 | 0.284 | 0.020 | 23 |
| 5 | baseline-icon | 27.8 | 0.79 | – | – | 22 |
| 6 | baseline-ecmwf | 25.7 | 0.81 | – | – | 23 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 39.2 | 0.38 | 0.148 | 0.000 | 27 |
| 2 | baseline-consensus | 18.9 | 0.50 | – | – | 30 |
| 3 | house-gbm | 17.7 | 0.48 | 0.170 | 0.000 | 6 |
| 4 | baseline-openmeteo | 16.6 | 0.51 | – | – | 30 |
| 5 | baseline-icon | 16.1 | 0.53 | – | – | 30 |
| 6 | baseline-ukmo | 14.2 | 0.52 | – | – | 30 |

### observers — **#2** of 21 (Powder Accuracy 31.2, 56 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 41.3 | 0.72 | 0.258 | 0.028 | 35 |
| 2 | **open-powder-ensemble** | 31.2 | 0.58 | 0.199 | 0.018 | 56 |
| 3 | baseline-consensus | 26.6 | 0.51 | – | – | 56 |
| 4 | house-analog | 23.0 | 0.86 | 0.379 | 0.033 | 31 |
| 5 | house-gbm | 22.8 | 0.87 | 0.377 | 0.033 | 31 |
| 6 | baseline-icon | 21.1 | 0.57 | – | – | 55 |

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

### resorts-na — **#7** of 21 (Powder Accuracy 22.8, 53 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.3 | 1.97 | 0.777 | 0.056 | 21 |
| 2 | house-analog | 34.0 | 2.17 | 0.809 | 0.055 | 21 |
| 3 | deep-powder | 27.3 | 1.80 | 0.676 | 0.052 | 37 |
| 4 | baseline-consensus | 23.3 | 1.75 | – | – | 46 |
| 5 | baseline-wpc | 23.2 | 1.65 | 0.696 | 0.051 | 24 |
| 6 | baseline-icon | 22.9 | 1.84 | – | – | 45 |
| 7 | **open-powder-ensemble** | 22.8 | 1.59 | 0.632 | 0.050 | 53 |

### stations — **#8** of 24 (Powder Accuracy 28.6, 59 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.2 | 1.09 | 0.393 | 0.034 | 38 |
| 2 | house-analog | 34.8 | 1.25 | 0.460 | 0.038 | 46 |
| 3 | baseline-consensus | 34.1 | 1.10 | – | – | 61 |
| 4 | house-gbm | 34.1 | 1.22 | 0.459 | 0.038 | 46 |
| 5 | open-powder-ml | 29.8 | 1.19 | 0.424 | 0.028 | 62 |
| 6 | baseline-wpc | 29.8 | 0.88 | 0.339 | 0.016 | 25 |
| 8 | **open-powder-ensemble** | 28.6 | 1.23 | 0.434 | 0.029 | 59 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.0 | 0.78 | 0.289 | 0.039 | 25 |
| 2 | baseline-consensus | 57.4 | 0.89 | – | – | 26 |
| 3 | baseline-icon | 56.0 | 0.88 | – | – | 26 |
| 4 | baseline-openmeteo | 55.9 | 0.88 | – | – | 26 |
| 5 | open-powder-ml | 55.2 | 0.71 | 0.302 | 0.041 | 26 |
| 6 | baseline-ukmo | 54.0 | 1.04 | – | – | 26 |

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
