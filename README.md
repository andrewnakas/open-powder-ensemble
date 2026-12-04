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
_Updated 2026-12-04 11:00 UTC from PowderBench leaderboards._

### alps — **#14** of 16 (Powder Accuracy 3.0, 28 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 51.5 | 1.71 | 0.592 | 0.056 | 13 |
| 2 | baseline-ukmo | 27.8 | 1.68 | – | – | 19 |
| 3 | baseline-consensus | 27.7 | 1.58 | – | – | 19 |
| 4 | baseline-openmeteo | 27.5 | 1.51 | – | – | 19 |
| 5 | baseline-icon | 26.8 | 1.53 | – | – | 19 |
| 6 | house-blend | 25.7 | 1.52 | 0.677 | 0.067 | 19 |
| 14 | **open-powder-ensemble** | 3.0 | 1.18 | 0.445 | 0.032 | 28 |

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
| 1 | house-blend | 31.7 | 0.95 | 0.396 | 0.048 | 5 |
| 2 | open-powder-ml | 31.0 | 0.98 | 0.324 | 0.040 | 5 |
| 3 | baseline-openmeteo | 28.6 | 0.97 | – | – | 5 |
| 4 | baseline-ecmwf | 27.3 | 1.00 | – | – | 5 |
| 5 | baseline-ukmo | 26.1 | 1.02 | – | – | 5 |
| 6 | baseline-consensus | 26.1 | 1.04 | – | – | 5 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-gfs | 18.8 | 0.35 | – | – | 6 |
| 2 | baseline-icon | 15.9 | 0.37 | – | – | 6 |
| 3 | baseline-consensus | 13.9 | 0.35 | – | – | 6 |
| 4 | open-powder-ml | 13.8 | 0.35 | 0.143 | 0.002 | 6 |
| 5 | house-blend | 12.6 | 0.35 | 0.147 | 0.000 | 6 |
| 6 | baseline-aifs | 7.7 | 0.38 | – | – | 6 |

### observers — **#2** of 20 (Powder Accuracy 37.3, 32 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 66.3 | 0.37 | 0.148 | 0.008 | 11 |
| 2 | **open-powder-ensemble** | 37.3 | 0.29 | 0.108 | 0.003 | 32 |
| 3 | house-gbm | 30.4 | 0.62 | 0.279 | 0.004 | 7 |
| 4 | house-analog | 29.3 | 0.65 | 0.279 | 0.004 | 7 |
| 5 | baseline-consensus | 25.8 | 0.28 | – | – | 32 |
| 6 | baseline-icon | 20.2 | 0.35 | – | – | 32 |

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

### resorts-na — **#8** of 18 (Powder Accuracy 9.1, 29 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 18.4 | 1.28 | – | – | 22 |
| 2 | deep-powder | 18.1 | 1.31 | 0.517 | 0.048 | 13 |
| 3 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 4 | baseline-ecmwf | 16.6 | 1.13 | – | – | 15 |
| 5 | baseline-consensus | 16.2 | 1.26 | – | – | 22 |
| 6 | baseline-aifs | 15.0 | 1.32 | – | – | 22 |
| 8 | **open-powder-ensemble** | 9.1 | 1.38 | 0.576 | 0.045 | 29 |

### stations — **#12** of 20 (Powder Accuracy 20.8, 35 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 46.1 | 0.95 | 0.340 | 0.026 | 14 |
| 2 | baseline-consensus | 34.6 | 0.88 | – | – | 37 |
| 3 | house-analog | 33.7 | 1.05 | 0.381 | 0.022 | 22 |
| 4 | house-gbm | 32.5 | 0.99 | 0.371 | 0.020 | 22 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 28.5 | 0.93 | 0.413 | 0.026 | 35 |
| 12 | **open-powder-ensemble** | 20.8 | 1.15 | 0.415 | 0.022 | 35 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | baseline-aifs | – | – | – | – | 2 |
| None | baseline-climatology | – | – | – | – | 2 |
| None | baseline-consensus | – | – | – | – | 2 |
| None | baseline-ecmwf | – | – | – | – | 2 |
| None | baseline-gem | – | – | – | – | 2 |
| None | baseline-gfs | – | – | – | – | 2 |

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
