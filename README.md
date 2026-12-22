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
_Updated 2026-12-22 03:18 UTC from PowderBench leaderboards._

### alps — **#16** of 19 (Powder Accuracy 14.8, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.8 | 1.27 | 0.445 | 0.042 | 18 |
| 2 | baseline-consensus | 39.8 | 1.25 | – | – | 37 |
| 3 | baseline-ukmo | 38.3 | 1.34 | – | – | 37 |
| 4 | baseline-openmeteo | 36.5 | 1.24 | – | – | 37 |
| 5 | baseline-icon | 36.0 | 1.25 | – | – | 37 |
| 6 | house-blend | 36.0 | 1.23 | 0.575 | 0.051 | 37 |
| 16 | **open-powder-ensemble** | 14.8 | 1.02 | 0.387 | 0.028 | 33 |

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
| 1 | house-blend | 38.1 | 0.67 | 0.302 | 0.021 | 23 |
| 2 | deep-powder | 37.3 | 0.78 | 0.270 | 0.037 | 8 |
| 3 | baseline-gem | 35.0 | 0.71 | – | – | 23 |
| 4 | baseline-ukmo | 33.0 | 0.74 | – | – | 23 |
| 5 | baseline-aifs | 31.6 | 0.78 | – | – | 23 |
| 6 | baseline-consensus | 31.5 | 0.75 | – | – | 23 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.4 | 0.59 | 0.257 | 0.014 | 17 |
| 2 | baseline-nbm | 31.6 | 0.53 | – | – | 17 |
| 3 | baseline-consensus | 30.4 | 0.61 | – | – | 17 |
| 4 | baseline-icon | 29.2 | 0.59 | – | – | 16 |
| 5 | baseline-ecmwf | 26.8 | 0.64 | – | – | 17 |
| 6 | baseline-ukmo | 25.7 | 0.66 | – | – | 17 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 32.7 | 0.30 | 0.117 | 0.000 | 8 |
| 2 | baseline-consensus | 19.8 | 0.50 | – | – | 24 |
| 3 | baseline-icon | 17.3 | 0.53 | – | – | 24 |
| 4 | baseline-openmeteo | 15.7 | 0.52 | – | – | 24 |
| 5 | baseline-ukmo | 12.8 | 0.53 | – | – | 24 |
| 6 | open-powder-ml | 12.0 | 0.36 | 0.138 | 0.001 | 10 |

### observers — **#2** of 21 (Powder Accuracy 35.1, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.2 | 0.43 | 0.164 | 0.008 | 17 |
| 2 | **open-powder-ensemble** | 35.1 | 0.34 | 0.129 | 0.004 | 38 |
| 3 | baseline-consensus | 26.1 | 0.45 | – | – | 50 |
| 4 | house-analog | 24.1 | 0.78 | 0.345 | 0.021 | 25 |
| 5 | house-gbm | 23.9 | 0.78 | 0.343 | 0.020 | 25 |
| 6 | baseline-icon | 20.2 | 0.50 | – | – | 49 |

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

### resorts-na — **#11** of 21 (Powder Accuracy 11.4, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 36.1 | 1.69 | 0.667 | 0.058 | 15 |
| 2 | house-analog | 28.8 | 1.88 | 0.697 | 0.053 | 15 |
| 3 | baseline-icon | 21.2 | 1.56 | – | – | 39 |
| 4 | baseline-consensus | 21.1 | 1.52 | – | – | 40 |
| 5 | baseline-ecmwf | 20.3 | 1.56 | – | – | 33 |
| 6 | baseline-aifs | 18.6 | 1.61 | – | – | 40 |
| 11 | **open-powder-ensemble** | 11.4 | 1.38 | 0.567 | 0.043 | 33 |

### stations — **#12** of 21 (Powder Accuracy 22.8, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 0.97 | 0.347 | 0.024 | 17 |
| 2 | house-analog | 34.6 | 1.15 | 0.423 | 0.033 | 40 |
| 3 | baseline-consensus | 34.4 | 1.01 | – | – | 55 |
| 4 | house-gbm | 33.9 | 1.12 | 0.419 | 0.033 | 40 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 29.0 | 1.07 | 0.469 | 0.034 | 53 |
| 12 | **open-powder-ensemble** | 22.8 | 1.16 | 0.417 | 0.022 | 38 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-consensus | 49.9 | 1.13 | – | – | 20 |
| 2 | baseline-icon | 48.2 | 1.12 | – | – | 20 |
| 3 | baseline-openmeteo | 48.0 | 1.11 | – | – | 20 |
| 4 | baseline-ukmo | 47.2 | 1.33 | – | – | 20 |
| 5 | deep-powder | 45.7 | 0.32 | 0.151 | 0.000 | 8 |
| 6 | open-powder-ml | 45.6 | 0.32 | 0.153 | 0.001 | 9 |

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
