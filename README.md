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
_Updated 2026-12-02 17:01 UTC from PowderBench leaderboards._

### alps — **#14** of 16 (Powder Accuracy -1.6, 26 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.5 | 1.99 | 0.689 | 0.066 | 11 |
| 2 | baseline-openmeteo | 24.0 | 1.67 | – | – | 17 |
| 3 | baseline-ukmo | 23.9 | 1.86 | – | – | 17 |
| 4 | baseline-consensus | 23.6 | 1.75 | – | – | 17 |
| 5 | baseline-icon | 23.0 | 1.69 | – | – | 17 |
| 6 | house-blend | 22.2 | 1.68 | 0.737 | 0.074 | 17 |
| 14 | **open-powder-ensemble** | -1.6 | 1.26 | 0.475 | 0.035 | 26 |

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
| None | open-powder-ml | 24.2 | 0.82 | 0.273 | 0.001 | 3 |
| None | house-blend | 23.0 | 0.82 | 0.346 | 0.000 | 3 |
| None | baseline-openmeteo | 19.3 | 0.84 | – | – | 3 |
| None | deep-powder | 18.4 | 1.03 | 0.351 | 0.000 | 2 |
| None | baseline-gfs | 17.6 | 0.89 | – | – | 3 |
| None | baseline-gem | 17.0 | 0.89 | – | – | 3 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | baseline-zeros | 16.7 | 0.22 | 0.111 | 0.000 | 4 |
| None | baseline-icon | 16.4 | 0.20 | – | – | 4 |
| None | baseline-gfs | 15.8 | 0.21 | – | – | 4 |
| None | baseline-consensus | 9.2 | 0.22 | – | – | 4 |
| None | baseline-persistence | 6.8 | 0.24 | – | – | 4 |
| None | open-powder-ml | 6.3 | 0.23 | 0.089 | 0.001 | 4 |

### observers — **#4** of 20 (Powder Accuracy 45.2, 30 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 79.8 | 0.33 | 0.136 | 0.009 | 9 |
| 2 | house-gbm | 61.7 | 0.56 | 0.253 | 0.000 | 5 |
| 3 | house-analog | 60.2 | 0.59 | 0.259 | 0.000 | 5 |
| 4 | **open-powder-ensemble** | 45.2 | 0.25 | 0.094 | 0.003 | 30 |
| 5 | baseline-consensus | 31.2 | 0.25 | – | – | 30 |
| 6 | baseline-icon | 26.0 | 0.31 | – | – | 30 |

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

### resorts-na — **#8** of 18 (Powder Accuracy 8.2, 27 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 19.6 | 1.29 | – | – | 20 |
| 2 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 3 | deep-powder | 17.4 | 1.38 | 0.546 | 0.054 | 11 |
| 4 | baseline-ecmwf | 16.9 | 1.15 | – | – | 13 |
| 5 | baseline-consensus | 16.3 | 1.28 | – | – | 20 |
| 6 | baseline-aifs | 15.0 | 1.34 | – | – | 20 |
| 8 | **open-powder-ensemble** | 8.2 | 1.42 | 0.593 | 0.047 | 27 |

### stations — **#12** of 20 (Powder Accuracy 20.9, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.0 | 0.96 | 0.343 | 0.030 | 12 |
| 2 | house-analog | 36.8 | 1.04 | 0.379 | 0.024 | 20 |
| 3 | baseline-consensus | 36.4 | 0.86 | – | – | 35 |
| 4 | house-gbm | 34.8 | 0.98 | 0.371 | 0.021 | 20 |
| 5 | house-blend | 32.3 | 0.89 | 0.395 | 0.026 | 33 |
| 6 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 12 | **open-powder-ensemble** | 20.9 | 1.16 | 0.420 | 0.022 | 33 |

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
