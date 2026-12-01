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
_Updated 2026-12-01 10:11 UTC from PowderBench leaderboards._

### alps — **#14** of 16 (Powder Accuracy -6.0, 24 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.8 | 2.19 | 0.744 | 0.065 | 9 |
| 2 | baseline-ukmo | 21.9 | 1.88 | – | – | 15 |
| 3 | baseline-consensus | 19.8 | 1.82 | – | – | 15 |
| 4 | baseline-openmeteo | 19.2 | 1.76 | – | – | 15 |
| 5 | baseline-icon | 18.1 | 1.78 | – | – | 15 |
| 6 | house-blend | 17.6 | 1.76 | 0.779 | 0.072 | 15 |
| 14 | **open-powder-ensemble** | -6.0 | 1.26 | 0.472 | 0.030 | 24 |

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
| None | open-powder-ml | 50.9 | 0.20 | 0.083 | 0.001 | 1 |
| None | baseline-aifs | 50.6 | 0.20 | – | – | 1 |
| None | baseline-gfs | 49.1 | 0.21 | – | – | 1 |
| None | house-blend | 48.7 | 0.21 | 0.087 | 0.000 | 1 |
| None | baseline-consensus | 47.1 | 0.22 | – | – | 1 |
| None | baseline-ukmo | 46.7 | 0.22 | – | – | 1 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | baseline-gem | 38.6 | 0.12 | – | – | 2 |
| None | open-powder-ml | 34.1 | 0.13 | 0.052 | 0.001 | 2 |
| None | baseline-consensus | 33.0 | 0.13 | – | – | 2 |
| None | baseline-icon | 32.8 | 0.13 | – | – | 2 |
| None | house-blend | 32.3 | 0.13 | 0.061 | 0.000 | 2 |
| None | baseline-zeros | 31.0 | 0.14 | 0.068 | 0.000 | 2 |

### observers — **#2** of 20 (Powder Accuracy 43.4, 28 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 83.3 | 0.18 | 0.079 | 0.001 | 7 |
| 2 | **open-powder-ensemble** | 43.4 | 0.21 | 0.078 | 0.002 | 28 |
| 3 | baseline-consensus | 28.6 | 0.20 | – | – | 28 |
| 4 | baseline-icon | 25.0 | 0.21 | – | – | 28 |
| 5 | baseline-zeros | 22.9 | 0.24 | 0.122 | 0.002 | 29 |
| 6 | baseline-ukmo | 21.1 | 0.21 | – | – | 28 |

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

### resorts-na — **#8** of 18 (Powder Accuracy 9.0, 25 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 24.0 | 1.47 | 0.583 | 0.065 | 9 |
| 2 | baseline-ecmwf | 23.1 | 1.17 | – | – | 11 |
| 3 | baseline-icon | 21.2 | 1.35 | – | – | 18 |
| 4 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 5 | baseline-consensus | 16.3 | 1.35 | – | – | 18 |
| 6 | baseline-aifs | 15.9 | 1.41 | – | – | 18 |
| 8 | **open-powder-ensemble** | 9.0 | 1.46 | 0.615 | 0.050 | 25 |

### stations — **#12** of 20 (Powder Accuracy 18.3, 31 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 46.8 | 0.98 | 0.345 | 0.027 | 10 |
| 2 | house-analog | 35.3 | 1.03 | 0.375 | 0.021 | 18 |
| 3 | baseline-consensus | 35.2 | 0.85 | – | – | 33 |
| 4 | house-gbm | 33.4 | 0.95 | 0.363 | 0.018 | 18 |
| 5 | house-blend | 31.9 | 0.85 | 0.381 | 0.022 | 31 |
| 6 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 12 | **open-powder-ensemble** | 18.3 | 1.18 | 0.428 | 0.021 | 31 |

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
