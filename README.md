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
_Updated 2026-12-05 03:04 UTC from PowderBench leaderboards._

### alps — **#14** of 16 (Powder Accuracy 4.8, 29 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 51.9 | 1.60 | 0.557 | 0.052 | 14 |
| 2 | baseline-consensus | 29.0 | 1.51 | – | – | 20 |
| 3 | baseline-ukmo | 28.8 | 1.61 | – | – | 20 |
| 4 | baseline-openmeteo | 28.8 | 1.45 | – | – | 20 |
| 5 | baseline-icon | 28.2 | 1.47 | – | – | 20 |
| 6 | house-blend | 26.9 | 1.46 | 0.654 | 0.063 | 20 |
| 14 | **open-powder-ensemble** | 4.8 | 1.15 | 0.434 | 0.031 | 29 |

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
| 1 | deep-powder | 33.7 | 0.91 | 0.315 | 0.034 | 5 |
| 2 | open-powder-ml | 32.4 | 0.89 | 0.294 | 0.033 | 6 |
| 3 | house-blend | 31.5 | 0.87 | 0.368 | 0.040 | 6 |
| 4 | baseline-ecmwf | 27.7 | 0.92 | – | – | 6 |
| 5 | baseline-ukmo | 27.3 | 0.93 | – | – | 6 |
| 6 | baseline-openmeteo | 27.3 | 0.90 | – | – | 6 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 17.9 | 0.38 | 0.147 | 0.000 | 5 |
| 2 | baseline-icon | 11.7 | 0.39 | – | – | 7 |
| 3 | baseline-consensus | 10.8 | 0.37 | – | – | 7 |
| 4 | house-blend | 9.4 | 0.37 | 0.158 | 0.000 | 7 |
| 5 | baseline-gfs | 8.1 | 0.39 | – | – | 7 |
| 6 | open-powder-ml | 6.8 | 0.38 | 0.152 | 0.002 | 7 |

### observers — **#2** of 20 (Powder Accuracy 35.5, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 60.0 | 0.41 | 0.155 | 0.007 | 12 |
| 2 | **open-powder-ensemble** | 35.5 | 0.31 | 0.116 | 0.003 | 33 |
| 3 | baseline-consensus | 24.2 | 0.30 | – | – | 33 |
| 4 | house-gbm | 23.9 | 0.66 | 0.301 | 0.003 | 8 |
| 5 | house-analog | 22.0 | 0.69 | 0.296 | 0.003 | 8 |
| 6 | baseline-icon | 18.6 | 0.37 | – | – | 33 |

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

### resorts-na — **#7** of 18 (Powder Accuracy 9.9, 30 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 18.2 | 1.31 | – | – | 23 |
| 2 | deep-powder | 18.2 | 1.34 | 0.524 | 0.049 | 14 |
| 3 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 4 | baseline-ecmwf | 17.5 | 1.16 | – | – | 16 |
| 5 | baseline-consensus | 16.9 | 1.27 | – | – | 23 |
| 6 | baseline-aifs | 15.6 | 1.33 | – | – | 23 |
| 7 | **open-powder-ensemble** | 9.9 | 1.39 | 0.573 | 0.045 | 30 |

### stations — **#12** of 20 (Powder Accuracy 21.0, 36 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 45.6 | 0.96 | 0.341 | 0.025 | 15 |
| 2 | baseline-consensus | 34.2 | 0.89 | – | – | 38 |
| 3 | house-analog | 32.9 | 1.06 | 0.386 | 0.022 | 23 |
| 4 | house-gbm | 31.6 | 1.01 | 0.376 | 0.019 | 23 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 27.3 | 0.95 | 0.424 | 0.025 | 36 |
| 12 | **open-powder-ensemble** | 21.0 | 1.15 | 0.414 | 0.021 | 36 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | baseline-consensus | 50.0 | 0.13 | – | – | 3 |
| None | baseline-gem | 50.0 | 0.13 | – | – | 3 |
| None | baseline-gfs | 50.0 | 0.13 | – | – | 3 |
| None | baseline-icon | 50.0 | 0.13 | – | – | 3 |
| None | baseline-openmeteo | 50.0 | 0.13 | – | – | 3 |
| None | baseline-zeros | 50.0 | 0.13 | 0.066 | 0.000 | 3 |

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
