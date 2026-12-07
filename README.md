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
_Updated 2026-12-07 02:52 UTC from PowderBench leaderboards._

### alps — **#14** of 16 (Powder Accuracy 10.2, 31 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 56.5 | 1.41 | 0.494 | 0.046 | 16 |
| 2 | baseline-consensus | 34.5 | 1.39 | – | – | 22 |
| 3 | baseline-ukmo | 34.3 | 1.47 | – | – | 22 |
| 4 | baseline-openmeteo | 34.3 | 1.32 | – | – | 22 |
| 5 | baseline-icon | 33.7 | 1.34 | – | – | 22 |
| 6 | house-blend | 32.5 | 1.33 | 0.612 | 0.058 | 22 |
| 14 | **open-powder-ensemble** | 10.2 | 1.08 | 0.408 | 0.030 | 31 |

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
| 1 | deep-powder | 38.5 | 0.81 | 0.282 | 0.032 | 7 |
| 2 | open-powder-ml | 34.0 | 0.85 | 0.283 | 0.033 | 8 |
| 3 | house-blend | 28.3 | 0.90 | 0.398 | 0.045 | 8 |
| 4 | baseline-aifs | 26.3 | 0.97 | – | – | 8 |
| 5 | baseline-gfs | 25.6 | 0.94 | – | – | 8 |
| 6 | baseline-ukmo | 24.3 | 0.96 | – | – | 8 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | open-powder-ml | 43.1 | 0.52 | 0.187 | 0.020 | 2 |
| None | baseline-gfs | 38.8 | 0.57 | – | – | 2 |
| None | baseline-consensus | 37.6 | 0.57 | – | – | 2 |
| None | house-blend | 35.7 | 0.59 | 0.220 | 0.020 | 2 |
| None | baseline-ecmwf | 35.5 | 0.59 | – | – | 2 |
| None | baseline-ukmo | 32.2 | 0.62 | – | – | 2 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 29.2 | 0.32 | 0.127 | 0.000 | 7 |
| 2 | baseline-icon | 18.2 | 0.36 | – | – | 9 |
| 3 | baseline-consensus | 17.3 | 0.34 | – | – | 9 |
| 4 | house-blend | 15.8 | 0.34 | 0.149 | 0.000 | 9 |
| 5 | baseline-openmeteo | 12.2 | 0.35 | – | – | 9 |
| 6 | baseline-aifs | 9.4 | 0.37 | – | – | 9 |

### observers — **#2** of 20 (Powder Accuracy 35.4, 35 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 57.4 | 0.40 | 0.151 | 0.006 | 14 |
| 2 | **open-powder-ensemble** | 35.4 | 0.31 | 0.117 | 0.003 | 35 |
| 3 | house-gbm | 26.1 | 0.60 | 0.272 | 0.003 | 10 |
| 4 | house-analog | 25.3 | 0.62 | 0.268 | 0.003 | 10 |
| 5 | baseline-consensus | 24.9 | 0.30 | – | – | 35 |
| 6 | baseline-icon | 19.2 | 0.37 | – | – | 35 |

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

### resorts-na — **#7** of 18 (Powder Accuracy 10.6, 32 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 18.7 | 1.30 | – | – | 25 |
| 2 | baseline-ecmwf | 17.6 | 1.18 | – | – | 18 |
| 3 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 4 | deep-powder | 17.3 | 1.36 | 0.532 | 0.046 | 16 |
| 5 | baseline-consensus | 16.8 | 1.28 | – | – | 25 |
| 6 | baseline-aifs | 15.6 | 1.34 | – | – | 25 |
| 7 | **open-powder-ensemble** | 10.6 | 1.38 | 0.568 | 0.044 | 32 |

### stations — **#12** of 21 (Powder Accuracy 22.8, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 0.97 | 0.347 | 0.024 | 17 |
| 2 | baseline-consensus | 34.8 | 0.92 | – | – | 40 |
| 3 | house-analog | 34.4 | 1.09 | 0.393 | 0.022 | 25 |
| 4 | house-gbm | 33.1 | 1.04 | 0.386 | 0.020 | 25 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 28.3 | 0.99 | 0.436 | 0.026 | 38 |
| 12 | **open-powder-ensemble** | 22.8 | 1.16 | 0.417 | 0.022 | 38 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-consensus | 13.3 | 0.49 | – | – | 5 |
| 2 | baseline-gem | 13.3 | 0.49 | – | – | 5 |
| 3 | baseline-gfs | 13.3 | 0.49 | – | – | 5 |
| 4 | baseline-icon | 13.3 | 0.49 | – | – | 5 |
| 5 | baseline-openmeteo | 13.3 | 0.49 | – | – | 5 |
| 6 | baseline-zeros | 13.3 | 0.49 | 0.245 | 0.000 | 5 |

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
