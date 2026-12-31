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
_Updated 2026-12-31 02:05 UTC from PowderBench leaderboards._

### alps — **#13** of 19 (Powder Accuracy 18.5, 55 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 45.6 | 1.31 | 0.475 | 0.042 | 40 |
| 2 | baseline-consensus | 35.2 | 1.39 | – | – | 46 |
| 3 | house-blend | 30.7 | 1.37 | 0.627 | 0.058 | 46 |
| 4 | baseline-ukmo | 29.8 | 1.56 | – | – | 46 |
| 5 | baseline-openmeteo | 29.0 | 1.43 | – | – | 46 |
| 6 | baseline-arome | 28.6 | 1.57 | – | – | 46 |
| 13 | **open-powder-ensemble** | 18.5 | 1.22 | 0.447 | 0.033 | 55 |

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
| 1 | house-gbm | 54.7 | 1.80 | 0.718 | 0.039 | 8 |
| 2 | house-analog | 51.5 | 1.91 | 0.754 | 0.048 | 8 |
| 3 | deep-powder | 50.3 | 0.89 | 0.319 | 0.025 | 31 |
| 4 | open-powder-ml | 40.8 | 1.01 | 0.341 | 0.027 | 32 |
| 5 | house-blend | 39.8 | 1.04 | 0.465 | 0.030 | 32 |
| 6 | baseline-ukmo | 33.4 | 1.20 | – | – | 32 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 27.5 | 0.76 | 0.344 | 0.021 | 26 |
| 2 | baseline-consensus | 26.5 | 0.79 | – | – | 26 |
| 3 | open-powder-ml | 25.6 | 0.79 | 0.291 | 0.019 | 26 |
| 4 | baseline-nbm | 23.9 | 0.69 | – | – | 26 |
| 5 | baseline-icon | 23.5 | 0.81 | – | – | 25 |
| 6 | baseline-ecmwf | 23.1 | 0.82 | – | – | 26 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 37.0 | 0.38 | 0.147 | 0.000 | 31 |
| 2 | house-gbm | 20.9 | 0.43 | 0.154 | 0.000 | 9 |
| 3 | baseline-consensus | 18.6 | 0.49 | – | – | 33 |
| 4 | baseline-openmeteo | 17.3 | 0.50 | – | – | 33 |
| 5 | house-analog | 15.6 | 0.46 | 0.162 | 0.000 | 9 |
| 6 | baseline-ukmo | 15.4 | 0.50 | – | – | 33 |

### observers — **#2** of 21 (Powder Accuracy 31.6, 59 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 42.5 | 0.70 | 0.254 | 0.026 | 38 |
| 2 | **open-powder-ensemble** | 31.6 | 0.59 | 0.202 | 0.017 | 59 |
| 3 | baseline-consensus | 26.4 | 0.52 | – | – | 59 |
| 4 | house-gbm | 24.2 | 0.84 | 0.367 | 0.030 | 34 |
| 5 | house-analog | 23.9 | 0.85 | 0.370 | 0.031 | 34 |
| 6 | baseline-icon | 21.2 | 0.58 | – | – | 58 |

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

### resorts-na — **#5** of 22 (Powder Accuracy 24.0, 56 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.9 | 2.00 | 0.783 | 0.060 | 24 |
| 2 | house-analog | 34.6 | 2.21 | 0.820 | 0.059 | 24 |
| 3 | deep-powder | 28.7 | 1.83 | 0.689 | 0.056 | 40 |
| 4 | baseline-wpc | 25.8 | 1.72 | 0.719 | 0.057 | 27 |
| 5 | **open-powder-ensemble** | 24.0 | 1.62 | 0.647 | 0.052 | 56 |
| 6 | baseline-consensus | 24.0 | 1.81 | – | – | 49 |

### stations — **#7** of 25 (Powder Accuracy 29.4, 62 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.4 | 1.11 | 0.400 | 0.035 | 41 |
| 2 | house-analog | 35.0 | 1.28 | 0.469 | 0.039 | 49 |
| 3 | house-gbm | 34.5 | 1.25 | 0.467 | 0.039 | 49 |
| 4 | baseline-consensus | 34.2 | 1.14 | – | – | 64 |
| 5 | open-powder-ml | 30.8 | 1.20 | 0.428 | 0.029 | 65 |
| 6 | baseline-wpc | 30.0 | 0.93 | 0.355 | 0.018 | 26 |
| 7 | **open-powder-ensemble** | 29.4 | 1.24 | 0.438 | 0.030 | 62 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.4 | 0.86 | 0.332 | 0.036 | 27 |
| 2 | open-powder-ml | 53.5 | 0.75 | 0.318 | 0.038 | 28 |
| 3 | baseline-consensus | 46.6 | 0.91 | – | – | 29 |
| 4 | baseline-ukmo | 46.1 | 1.09 | – | – | 29 |
| 5 | baseline-aifs | 41.5 | 1.24 | – | – | 29 |
| 6 | baseline-ecmwf | 39.6 | 1.03 | – | – | 29 |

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
