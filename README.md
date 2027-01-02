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
_Updated 2027-01-02 02:17 UTC from PowderBench leaderboards._

### alps — **#13** of 19 (Powder Accuracy 18.3, 57 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 43.1 | 1.28 | 0.462 | 0.040 | 42 |
| 2 | baseline-consensus | 33.8 | 1.35 | – | – | 48 |
| 3 | baseline-ukmo | 28.7 | 1.51 | – | – | 48 |
| 4 | house-blend | 28.4 | 1.34 | 0.612 | 0.056 | 48 |
| 5 | baseline-arome | 27.6 | 1.53 | – | – | 48 |
| 6 | baseline-openmeteo | 25.4 | 1.40 | – | – | 48 |
| 13 | **open-powder-ensemble** | 18.3 | 1.19 | 0.437 | 0.032 | 57 |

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
| 1 | deep-powder | 48.7 | 0.99 | 0.354 | 0.031 | 33 |
| 2 | house-gbm | 45.3 | 2.07 | 0.812 | 0.054 | 10 |
| 3 | house-analog | 42.6 | 2.16 | 0.847 | 0.065 | 10 |
| 4 | open-powder-ml | 38.6 | 1.14 | 0.389 | 0.034 | 34 |
| 5 | house-blend | 37.6 | 1.18 | 0.526 | 0.036 | 34 |
| 6 | baseline-ukmo | 30.5 | 1.36 | – | – | 34 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 28.0 | 0.79 | 0.361 | 0.022 | 28 |
| 2 | baseline-consensus | 27.3 | 0.81 | – | – | 28 |
| 3 | open-powder-ml | 26.2 | 0.82 | 0.305 | 0.020 | 28 |
| 4 | baseline-nbm | 24.2 | 0.73 | – | – | 28 |
| 5 | baseline-ecmwf | 23.7 | 0.86 | – | – | 28 |
| 6 | baseline-icon | 23.4 | 0.86 | – | – | 27 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 36.0 | 0.38 | 0.147 | 0.000 | 33 |
| 2 | house-gbm | 18.1 | 0.44 | 0.156 | 0.000 | 11 |
| 3 | baseline-consensus | 16.5 | 0.49 | – | – | 35 |
| 4 | baseline-openmeteo | 15.5 | 0.50 | – | – | 35 |
| 5 | baseline-ukmo | 14.4 | 0.50 | – | – | 35 |
| 6 | open-powder-ml | 13.5 | 0.51 | 0.190 | 0.001 | 35 |

### observers — **#2** of 22 (Powder Accuracy 30.6, 61 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 40.9 | 0.71 | 0.260 | 0.026 | 40 |
| 2 | **open-powder-ensemble** | 30.6 | 0.60 | 0.210 | 0.017 | 61 |
| 3 | baseline-consensus | 25.9 | 0.54 | – | – | 61 |
| 4 | house-gbm | 23.3 | 0.85 | 0.371 | 0.029 | 36 |
| 5 | house-analog | 23.1 | 0.85 | 0.374 | 0.029 | 36 |
| 6 | baseline-icon | 21.1 | 0.59 | – | – | 60 |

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

### resorts-na — **#5** of 22 (Powder Accuracy 24.6, 58 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.9 | 2.00 | 0.779 | 0.060 | 26 |
| 2 | house-analog | 34.8 | 2.20 | 0.820 | 0.059 | 26 |
| 3 | deep-powder | 29.5 | 1.83 | 0.690 | 0.056 | 42 |
| 4 | baseline-wpc | 26.5 | 1.75 | 0.728 | 0.057 | 29 |
| 5 | **open-powder-ensemble** | 24.6 | 1.64 | 0.652 | 0.053 | 58 |
| 6 | baseline-consensus | 24.4 | 1.83 | – | – | 51 |

### stations — **#6** of 25 (Powder Accuracy 30.1, 64 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 1.13 | 0.407 | 0.035 | 43 |
| 2 | house-analog | 34.6 | 1.33 | 0.498 | 0.039 | 51 |
| 3 | baseline-consensus | 34.5 | 1.16 | – | – | 66 |
| 4 | house-gbm | 34.1 | 1.30 | 0.497 | 0.039 | 51 |
| 5 | open-powder-ml | 31.0 | 1.23 | 0.436 | 0.029 | 67 |
| 6 | **open-powder-ensemble** | 30.1 | 1.25 | 0.443 | 0.031 | 64 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 45.6 | 0.82 | 0.316 | 0.034 | 29 |
| 2 | baseline-consensus | 41.0 | 0.86 | – | – | 31 |
| 3 | open-powder-ml | 39.2 | 0.73 | 0.307 | 0.035 | 30 |
| 4 | baseline-ecmwf | 34.5 | 0.98 | – | – | 31 |
| 5 | baseline-ukmo | 32.2 | 1.05 | – | – | 31 |
| 6 | baseline-openmeteo | 30.2 | 0.88 | – | – | 31 |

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
