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
_Updated 2026-12-30 02:14 UTC from PowderBench leaderboards._

### alps — **#15** of 19 (Powder Accuracy 20.3, 54 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.9 | 1.32 | 0.479 | 0.042 | 38 |
| 2 | baseline-consensus | 37.2 | 1.41 | – | – | 45 |
| 3 | house-blend | 33.9 | 1.38 | 0.634 | 0.059 | 45 |
| 4 | baseline-ukmo | 33.5 | 1.58 | – | – | 45 |
| 5 | baseline-openmeteo | 32.5 | 1.44 | – | – | 45 |
| 6 | baseline-icon | 31.8 | 1.46 | – | – | 45 |
| 15 | **open-powder-ensemble** | 20.3 | 1.23 | 0.451 | 0.033 | 54 |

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
| 1 | house-gbm | 59.1 | 1.75 | 0.711 | 0.040 | 7 |
| 2 | house-analog | 54.7 | 1.89 | 0.756 | 0.050 | 7 |
| 3 | deep-powder | 51.2 | 0.81 | 0.293 | 0.025 | 29 |
| 4 | open-powder-ml | 41.9 | 0.92 | 0.309 | 0.028 | 30 |
| 5 | house-blend | 40.4 | 1.00 | 0.448 | 0.030 | 31 |
| 6 | baseline-ukmo | 34.4 | 1.14 | – | – | 31 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 29.0 | 0.74 | 0.335 | 0.020 | 25 |
| 2 | baseline-consensus | 26.9 | 0.78 | – | – | 25 |
| 3 | open-powder-ml | 26.3 | 0.78 | 0.287 | 0.019 | 25 |
| 4 | baseline-nbm | 25.2 | 0.67 | – | – | 25 |
| 5 | baseline-icon | 24.7 | 0.80 | – | – | 24 |
| 6 | baseline-ecmwf | 23.6 | 0.81 | – | – | 25 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 37.3 | 0.38 | 0.148 | 0.000 | 29 |
| 2 | house-gbm | 21.1 | 0.44 | 0.155 | 0.000 | 8 |
| 3 | baseline-consensus | 19.7 | 0.48 | – | – | 32 |
| 4 | baseline-openmeteo | 17.7 | 0.50 | – | – | 32 |
| 5 | baseline-icon | 16.2 | 0.52 | – | – | 32 |
| 6 | open-powder-ml | 15.5 | 0.51 | 0.191 | 0.001 | 32 |

### observers — **#2** of 21 (Powder Accuracy 31.6, 58 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 41.7 | 0.71 | 0.254 | 0.027 | 37 |
| 2 | **open-powder-ensemble** | 31.6 | 0.58 | 0.200 | 0.017 | 58 |
| 3 | baseline-consensus | 25.8 | 0.52 | – | – | 58 |
| 4 | house-analog | 22.9 | 0.85 | 0.375 | 0.031 | 33 |
| 5 | house-gbm | 22.7 | 0.86 | 0.373 | 0.031 | 33 |
| 6 | baseline-icon | 20.7 | 0.58 | – | – | 57 |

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

### resorts-na — **#6** of 22 (Powder Accuracy 23.5, 55 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.4 | 2.01 | 0.785 | 0.060 | 23 |
| 2 | house-analog | 34.0 | 2.22 | 0.823 | 0.059 | 23 |
| 3 | deep-powder | 28.0 | 1.84 | 0.688 | 0.055 | 39 |
| 4 | baseline-wpc | 24.7 | 1.71 | 0.717 | 0.056 | 26 |
| 5 | baseline-consensus | 23.7 | 1.80 | – | – | 48 |
| 6 | **open-powder-ensemble** | 23.5 | 1.62 | 0.645 | 0.052 | 55 |

### stations — **#7** of 25 (Powder Accuracy 29.4, 61 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.6 | 1.12 | 0.402 | 0.036 | 40 |
| 2 | house-analog | 35.0 | 1.28 | 0.472 | 0.039 | 48 |
| 3 | house-gbm | 34.5 | 1.25 | 0.470 | 0.039 | 48 |
| 4 | baseline-consensus | 34.3 | 1.14 | – | – | 63 |
| 5 | open-powder-ml | 30.5 | 1.21 | 0.430 | 0.029 | 64 |
| 6 | baseline-wpc | 30.0 | 0.93 | 0.355 | 0.018 | 26 |
| 7 | **open-powder-ensemble** | 29.4 | 1.24 | 0.439 | 0.031 | 61 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-consensus | 56.1 | 0.91 | – | – | 28 |
| 2 | baseline-icon | 55.5 | 0.89 | – | – | 28 |
| 3 | baseline-openmeteo | 55.4 | 0.88 | – | – | 28 |
| 4 | deep-powder | 54.4 | 0.86 | 0.332 | 0.036 | 27 |
| 5 | open-powder-ml | 53.5 | 0.75 | 0.318 | 0.038 | 28 |
| 6 | baseline-ecmwf | 52.3 | 1.02 | – | – | 28 |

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
