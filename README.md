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
_Updated 2026-12-27 01:26 UTC from PowderBench leaderboards._

### alps — **#15** of 19 (Powder Accuracy 20.7, 51 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.8 | 1.33 | 0.478 | 0.042 | 36 |
| 2 | baseline-consensus | 39.0 | 1.37 | – | – | 42 |
| 3 | baseline-openmeteo | 36.4 | 1.36 | – | – | 42 |
| 4 | house-blend | 36.3 | 1.34 | 0.615 | 0.057 | 42 |
| 5 | baseline-icon | 35.9 | 1.37 | – | – | 42 |
| 6 | baseline-ukmo | 35.4 | 1.53 | – | – | 42 |
| 15 | **open-powder-ensemble** | 20.7 | 1.18 | 0.434 | 0.033 | 51 |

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
| 1 | deep-powder | 51.0 | 0.65 | 0.236 | 0.020 | 27 |
| 2 | open-powder-ml | 41.4 | 0.74 | 0.249 | 0.023 | 28 |
| 3 | house-blend | 40.4 | 0.77 | 0.347 | 0.027 | 28 |
| 4 | baseline-gem | 35.2 | 0.88 | – | – | 28 |
| 5 | baseline-ukmo | 34.8 | 0.87 | – | – | 28 |
| 6 | baseline-consensus | 33.7 | 0.87 | – | – | 28 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.5 | 0.71 | 0.319 | 0.020 | 22 |
| 2 | baseline-nbm | 30.2 | 0.63 | – | – | 22 |
| 3 | baseline-consensus | 29.5 | 0.75 | – | – | 22 |
| 4 | open-powder-ml | 29.0 | 0.75 | 0.275 | 0.017 | 22 |
| 5 | baseline-icon | 28.4 | 0.76 | – | – | 21 |
| 6 | baseline-ecmwf | 26.2 | 0.78 | – | – | 22 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 39.2 | 0.38 | 0.148 | 0.000 | 27 |
| 2 | baseline-consensus | 18.7 | 0.50 | – | – | 29 |
| 3 | baseline-openmeteo | 16.5 | 0.52 | – | – | 29 |
| 4 | house-gbm | 16.2 | 0.52 | 0.182 | 0.000 | 5 |
| 5 | baseline-icon | 15.7 | 0.53 | – | – | 29 |
| 6 | open-powder-ml | 13.9 | 0.53 | 0.198 | 0.001 | 29 |

### observers — **#2** of 21 (Powder Accuracy 32.1, 55 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 42.4 | 0.69 | 0.249 | 0.025 | 34 |
| 2 | **open-powder-ensemble** | 32.1 | 0.55 | 0.190 | 0.015 | 55 |
| 3 | baseline-consensus | 26.9 | 0.49 | – | – | 55 |
| 4 | house-analog | 23.6 | 0.83 | 0.367 | 0.030 | 30 |
| 5 | house-gbm | 23.3 | 0.84 | 0.366 | 0.030 | 30 |
| 6 | baseline-icon | 21.0 | 0.56 | – | – | 54 |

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

### resorts-na — **#7** of 21 (Powder Accuracy 22.2, 52 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 39.6 | 1.99 | 0.787 | 0.058 | 20 |
| 2 | house-analog | 33.4 | 2.18 | 0.816 | 0.057 | 20 |
| 3 | deep-powder | 26.8 | 1.80 | 0.676 | 0.053 | 36 |
| 4 | baseline-wpc | 23.2 | 1.65 | 0.696 | 0.051 | 24 |
| 5 | baseline-consensus | 23.1 | 1.74 | – | – | 45 |
| 6 | baseline-icon | 22.8 | 1.82 | – | – | 44 |
| 7 | **open-powder-ensemble** | 22.2 | 1.59 | 0.632 | 0.050 | 52 |

### stations — **#8** of 24 (Powder Accuracy 28.4, 58 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.2 | 1.08 | 0.389 | 0.034 | 37 |
| 2 | house-analog | 34.6 | 1.24 | 0.456 | 0.038 | 45 |
| 3 | baseline-consensus | 34.0 | 1.09 | – | – | 60 |
| 4 | house-gbm | 33.9 | 1.21 | 0.454 | 0.038 | 45 |
| 5 | baseline-wpc | 29.8 | 0.88 | 0.339 | 0.016 | 25 |
| 6 | open-powder-ml | 29.5 | 1.19 | 0.422 | 0.028 | 61 |
| 8 | **open-powder-ensemble** | 28.4 | 1.21 | 0.429 | 0.029 | 58 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 62.6 | 0.77 | 0.285 | 0.041 | 24 |
| 2 | baseline-consensus | 60.8 | 0.89 | – | – | 25 |
| 3 | baseline-icon | 59.4 | 0.88 | – | – | 25 |
| 4 | baseline-openmeteo | 59.3 | 0.87 | – | – | 25 |
| 5 | open-powder-ml | 58.1 | 0.70 | 0.300 | 0.043 | 25 |
| 6 | baseline-ukmo | 57.4 | 1.05 | – | – | 25 |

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
