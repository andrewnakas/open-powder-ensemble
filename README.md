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
_Updated 2026-12-29 04:00 UTC from PowderBench leaderboards._

### alps — **#15** of 19 (Powder Accuracy 21.7, 53 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.9 | 1.33 | 0.480 | 0.041 | 37 |
| 2 | baseline-consensus | 39.4 | 1.39 | – | – | 44 |
| 3 | house-blend | 37.2 | 1.36 | 0.622 | 0.056 | 44 |
| 4 | baseline-openmeteo | 36.4 | 1.41 | – | – | 44 |
| 5 | baseline-icon | 35.7 | 1.43 | – | – | 44 |
| 6 | baseline-ukmo | 35.5 | 1.57 | – | – | 44 |
| 15 | **open-powder-ensemble** | 21.7 | 1.22 | 0.448 | 0.033 | 53 |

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
| 1 | house-gbm | 61.0 | 1.39 | 0.549 | 0.036 | 6 |
| 2 | house-analog | 55.9 | 1.55 | 0.597 | 0.047 | 6 |
| 3 | deep-powder | 51.3 | 0.71 | 0.259 | 0.022 | 28 |
| 4 | open-powder-ml | 41.7 | 0.81 | 0.275 | 0.025 | 29 |
| 5 | house-blend | 40.2 | 0.91 | 0.405 | 0.028 | 30 |
| 6 | baseline-ukmo | 34.4 | 1.02 | – | – | 30 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.2 | 0.73 | 0.328 | 0.021 | 24 |
| 2 | baseline-consensus | 28.7 | 0.78 | – | – | 24 |
| 3 | baseline-nbm | 28.7 | 0.65 | – | – | 24 |
| 4 | open-powder-ml | 27.9 | 0.78 | 0.286 | 0.019 | 24 |
| 5 | baseline-icon | 26.7 | 0.80 | – | – | 23 |
| 6 | baseline-ecmwf | 25.0 | 0.82 | – | – | 24 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 38.3 | 0.39 | 0.148 | 0.000 | 28 |
| 2 | baseline-consensus | 19.4 | 0.49 | – | – | 31 |
| 3 | house-gbm | 19.2 | 0.47 | 0.164 | 0.000 | 7 |
| 4 | baseline-openmeteo | 17.2 | 0.51 | – | – | 31 |
| 5 | baseline-icon | 16.2 | 0.52 | – | – | 31 |
| 6 | open-powder-ml | 14.9 | 0.52 | 0.194 | 0.001 | 31 |

### observers — **#2** of 21 (Powder Accuracy 31.3, 57 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 41.5 | 0.71 | 0.256 | 0.027 | 36 |
| 2 | **open-powder-ensemble** | 31.3 | 0.58 | 0.199 | 0.017 | 57 |
| 3 | baseline-consensus | 25.8 | 0.52 | – | – | 57 |
| 4 | house-analog | 22.6 | 0.85 | 0.375 | 0.032 | 32 |
| 5 | house-gbm | 22.2 | 0.86 | 0.373 | 0.032 | 32 |
| 6 | baseline-icon | 20.7 | 0.57 | – | – | 56 |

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

### resorts-na — **#6** of 21 (Powder Accuracy 23.2, 54 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.9 | 1.99 | 0.777 | 0.057 | 22 |
| 2 | house-analog | 34.4 | 2.19 | 0.814 | 0.057 | 22 |
| 3 | deep-powder | 27.9 | 1.82 | 0.681 | 0.054 | 38 |
| 4 | baseline-wpc | 24.2 | 1.69 | 0.707 | 0.053 | 25 |
| 5 | baseline-consensus | 23.6 | 1.78 | – | – | 47 |
| 6 | **open-powder-ensemble** | 23.2 | 1.61 | 0.640 | 0.050 | 54 |

### stations — **#8** of 25 (Powder Accuracy 29.0, 60 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.5 | 1.10 | 0.397 | 0.034 | 39 |
| 2 | house-analog | 34.9 | 1.27 | 0.466 | 0.038 | 47 |
| 3 | house-gbm | 34.3 | 1.24 | 0.465 | 0.039 | 47 |
| 4 | baseline-consensus | 34.2 | 1.12 | – | – | 62 |
| 5 | open-powder-ml | 30.1 | 1.20 | 0.428 | 0.029 | 63 |
| 6 | baseline-wpc | 29.8 | 0.88 | 0.339 | 0.016 | 25 |
| 8 | **open-powder-ensemble** | 29.0 | 1.23 | 0.437 | 0.030 | 60 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-consensus | 56.4 | 0.90 | – | – | 27 |
| 2 | deep-powder | 56.2 | 0.82 | 0.312 | 0.038 | 26 |
| 3 | baseline-icon | 55.5 | 0.89 | – | – | 27 |
| 4 | baseline-openmeteo | 55.4 | 0.88 | – | – | 27 |
| 5 | open-powder-ml | 53.7 | 0.74 | 0.313 | 0.039 | 27 |
| 6 | baseline-ecmwf | 52.3 | 1.02 | – | – | 27 |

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
