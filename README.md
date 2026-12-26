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
_Updated 2026-12-26 02:17 UTC from PowderBench leaderboards._

### alps — **#15** of 19 (Powder Accuracy 21.0, 50 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.5 | 1.34 | 0.480 | 0.044 | 35 |
| 2 | baseline-consensus | 39.7 | 1.37 | – | – | 41 |
| 3 | baseline-openmeteo | 36.4 | 1.37 | – | – | 41 |
| 4 | baseline-ukmo | 36.4 | 1.54 | – | – | 41 |
| 5 | house-blend | 36.2 | 1.35 | 0.621 | 0.059 | 41 |
| 6 | baseline-icon | 35.9 | 1.38 | – | – | 41 |
| 15 | **open-powder-ensemble** | 21.0 | 1.18 | 0.432 | 0.033 | 50 |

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
| 1 | deep-powder | 50.4 | 0.64 | 0.235 | 0.021 | 26 |
| 2 | open-powder-ml | 40.9 | 0.73 | 0.246 | 0.024 | 27 |
| 3 | house-blend | 39.8 | 0.77 | 0.345 | 0.028 | 27 |
| 4 | baseline-gem | 34.9 | 0.86 | – | – | 27 |
| 5 | baseline-ukmo | 34.1 | 0.86 | – | – | 27 |
| 6 | baseline-consensus | 33.3 | 0.86 | – | – | 27 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.1 | 0.68 | 0.302 | 0.018 | 21 |
| 2 | baseline-nbm | 30.1 | 0.61 | – | – | 21 |
| 3 | baseline-consensus | 29.3 | 0.71 | – | – | 21 |
| 4 | open-powder-ml | 28.8 | 0.71 | 0.262 | 0.016 | 21 |
| 5 | baseline-icon | 28.3 | 0.71 | – | – | 20 |
| 6 | baseline-ecmwf | 25.9 | 0.74 | – | – | 21 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 39.5 | 0.38 | 0.147 | 0.000 | 26 |
| 2 | baseline-consensus | 19.0 | 0.50 | – | – | 28 |
| 3 | baseline-openmeteo | 16.7 | 0.52 | – | – | 28 |
| 4 | baseline-icon | 15.7 | 0.54 | – | – | 28 |
| 5 | open-powder-ml | 14.0 | 0.53 | 0.198 | 0.001 | 28 |
| 6 | baseline-ukmo | 13.8 | 0.53 | – | – | 28 |

### observers — **#2** of 21 (Powder Accuracy 32.3, 54 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 43.3 | 0.69 | 0.247 | 0.025 | 33 |
| 2 | **open-powder-ensemble** | 32.3 | 0.55 | 0.189 | 0.015 | 54 |
| 3 | baseline-consensus | 27.0 | 0.48 | – | – | 54 |
| 4 | house-analog | 23.8 | 0.83 | 0.367 | 0.029 | 29 |
| 5 | house-gbm | 23.4 | 0.84 | 0.367 | 0.029 | 29 |
| 6 | baseline-icon | 20.7 | 0.55 | – | – | 53 |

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

### resorts-na — **#7** of 21 (Powder Accuracy 21.6, 51 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 38.9 | 2.02 | 0.802 | 0.059 | 19 |
| 2 | house-analog | 32.6 | 2.21 | 0.830 | 0.058 | 19 |
| 3 | deep-powder | 26.4 | 1.80 | 0.679 | 0.053 | 35 |
| 4 | baseline-consensus | 22.8 | 1.74 | – | – | 44 |
| 5 | baseline-wpc | 22.5 | 1.64 | 0.696 | 0.052 | 23 |
| 6 | baseline-icon | 22.5 | 1.82 | – | – | 43 |
| 7 | **open-powder-ensemble** | 21.6 | 1.59 | 0.634 | 0.050 | 51 |

### stations — **#8** of 24 (Powder Accuracy 29.3, 57 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.9 | 1.09 | 0.390 | 0.035 | 36 |
| 2 | house-analog | 35.3 | 1.24 | 0.457 | 0.038 | 44 |
| 3 | baseline-consensus | 35.0 | 1.09 | – | – | 59 |
| 4 | house-gbm | 34.7 | 1.21 | 0.455 | 0.038 | 44 |
| 5 | open-powder-ml | 30.1 | 1.19 | 0.422 | 0.028 | 60 |
| 6 | house-blend | 29.8 | 1.15 | 0.502 | 0.038 | 57 |
| 8 | **open-powder-ensemble** | 29.3 | 1.21 | 0.428 | 0.029 | 57 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 60.9 | 0.80 | 0.297 | 0.043 | 23 |
| 2 | baseline-consensus | 59.0 | 0.93 | – | – | 24 |
| 3 | baseline-icon | 57.6 | 0.92 | – | – | 24 |
| 4 | baseline-openmeteo | 57.5 | 0.91 | – | – | 24 |
| 5 | baseline-ukmo | 56.8 | 1.09 | – | – | 24 |
| 6 | open-powder-ml | 56.8 | 0.73 | 0.311 | 0.044 | 24 |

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
