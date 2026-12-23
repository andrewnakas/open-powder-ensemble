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
_Updated 2026-12-23 02:10 UTC from PowderBench leaderboards._

### alps — **#16** of 19 (Powder Accuracy 14.8, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.8 | 1.27 | 0.445 | 0.042 | 18 |
| 2 | baseline-consensus | 40.0 | 1.29 | – | – | 38 |
| 3 | baseline-ukmo | 38.1 | 1.40 | – | – | 38 |
| 4 | baseline-openmeteo | 36.7 | 1.29 | – | – | 38 |
| 5 | house-blend | 36.3 | 1.27 | 0.590 | 0.052 | 38 |
| 6 | baseline-icon | 36.2 | 1.29 | – | – | 38 |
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
| 1 | deep-powder | 37.3 | 0.78 | 0.270 | 0.037 | 8 |
| 2 | house-blend | 36.8 | 0.73 | 0.329 | 0.022 | 24 |
| 3 | baseline-gem | 32.4 | 0.81 | – | – | 24 |
| 4 | baseline-ukmo | 30.9 | 0.82 | – | – | 24 |
| 5 | open-powder-ml | 30.4 | 0.84 | 0.281 | 0.038 | 9 |
| 6 | baseline-consensus | 29.7 | 0.82 | – | – | 24 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 31.9 | 0.59 | 0.259 | 0.013 | 18 |
| 2 | baseline-nbm | 30.6 | 0.54 | – | – | 18 |
| 3 | baseline-consensus | 29.7 | 0.62 | – | – | 18 |
| 4 | baseline-icon | 29.1 | 0.59 | – | – | 17 |
| 5 | baseline-ecmwf | 26.1 | 0.65 | – | – | 18 |
| 6 | baseline-ukmo | 23.9 | 0.67 | – | – | 18 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 32.7 | 0.30 | 0.117 | 0.000 | 8 |
| 2 | baseline-consensus | 20.4 | 0.49 | – | – | 25 |
| 3 | baseline-icon | 18.0 | 0.52 | – | – | 25 |
| 4 | baseline-openmeteo | 16.9 | 0.52 | – | – | 25 |
| 5 | baseline-ukmo | 13.6 | 0.53 | – | – | 25 |
| 6 | house-blend | 12.4 | 0.54 | 0.223 | 0.000 | 25 |

### observers — **#2** of 21 (Powder Accuracy 35.1, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.2 | 0.43 | 0.164 | 0.008 | 17 |
| 2 | **open-powder-ensemble** | 35.1 | 0.34 | 0.129 | 0.004 | 38 |
| 3 | baseline-consensus | 26.9 | 0.46 | – | – | 51 |
| 4 | house-analog | 24.6 | 0.81 | 0.361 | 0.020 | 26 |
| 5 | house-gbm | 24.3 | 0.81 | 0.360 | 0.020 | 26 |
| 6 | baseline-icon | 20.8 | 0.52 | – | – | 50 |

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
| 1 | house-gbm | 37.0 | 1.80 | 0.714 | 0.058 | 16 |
| 2 | house-analog | 29.9 | 2.00 | 0.745 | 0.054 | 16 |
| 3 | baseline-icon | 21.6 | 1.64 | – | – | 40 |
| 4 | baseline-consensus | 21.6 | 1.58 | – | – | 41 |
| 5 | baseline-ecmwf | 20.8 | 1.65 | – | – | 34 |
| 6 | baseline-wpc | 19.7 | 1.56 | 0.672 | 0.049 | 21 |
| 11 | **open-powder-ensemble** | 11.4 | 1.38 | 0.567 | 0.043 | 33 |

### stations — **#12** of 21 (Powder Accuracy 22.8, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 0.97 | 0.347 | 0.024 | 17 |
| 2 | house-analog | 34.8 | 1.18 | 0.432 | 0.035 | 41 |
| 3 | baseline-consensus | 34.6 | 1.03 | – | – | 56 |
| 4 | house-gbm | 34.1 | 1.14 | 0.429 | 0.035 | 41 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 29.3 | 1.09 | 0.478 | 0.035 | 54 |
| 12 | **open-powder-ensemble** | 22.8 | 1.16 | 0.417 | 0.022 | 38 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-consensus | 52.5 | 1.07 | – | – | 21 |
| 2 | baseline-icon | 50.9 | 1.06 | – | – | 21 |
| 3 | baseline-openmeteo | 50.8 | 1.06 | – | – | 21 |
| 4 | baseline-ukmo | 50.0 | 1.26 | – | – | 21 |
| 5 | baseline-ecmwf | 47.6 | 1.23 | – | – | 21 |
| 6 | house-blend | 46.3 | 1.13 | 0.554 | 0.069 | 21 |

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
