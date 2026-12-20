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
_Updated 2026-12-20 00:05 UTC from PowderBench leaderboards._

### alps — **#16** of 19 (Powder Accuracy 14.8, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.8 | 1.27 | 0.445 | 0.042 | 18 |
| 2 | baseline-consensus | 39.4 | 1.26 | – | – | 35 |
| 3 | baseline-ukmo | 38.2 | 1.35 | – | – | 35 |
| 4 | baseline-openmeteo | 35.9 | 1.26 | – | – | 35 |
| 5 | house-blend | 35.4 | 1.25 | 0.582 | 0.054 | 35 |
| 6 | baseline-icon | 35.3 | 1.26 | – | – | 35 |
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
| 1 | house-blend | 38.6 | 0.62 | 0.278 | 0.021 | 21 |
| 2 | deep-powder | 37.3 | 0.78 | 0.270 | 0.037 | 8 |
| 3 | baseline-gem | 36.4 | 0.64 | – | – | 21 |
| 4 | baseline-ukmo | 34.8 | 0.66 | – | – | 21 |
| 5 | baseline-aifs | 34.6 | 0.68 | – | – | 21 |
| 6 | baseline-consensus | 33.0 | 0.67 | – | – | 21 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-nbm | 33.0 | 0.51 | – | – | 15 |
| 2 | house-blend | 32.8 | 0.58 | 0.249 | 0.011 | 15 |
| 3 | baseline-consensus | 31.2 | 0.60 | – | – | 15 |
| 4 | baseline-icon | 30.7 | 0.57 | – | – | 14 |
| 5 | baseline-ukmo | 27.4 | 0.64 | – | – | 15 |
| 6 | baseline-ecmwf | 27.3 | 0.63 | – | – | 15 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 32.7 | 0.30 | 0.117 | 0.000 | 8 |
| 2 | baseline-consensus | 21.7 | 0.51 | – | – | 22 |
| 3 | baseline-icon | 18.7 | 0.54 | – | – | 22 |
| 4 | baseline-openmeteo | 18.0 | 0.53 | – | – | 22 |
| 5 | house-blend | 15.0 | 0.55 | 0.228 | 0.000 | 22 |
| 6 | baseline-ukmo | 14.6 | 0.54 | – | – | 22 |

### observers — **#2** of 21 (Powder Accuracy 35.1, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.2 | 0.43 | 0.164 | 0.008 | 17 |
| 2 | **open-powder-ensemble** | 35.1 | 0.34 | 0.129 | 0.004 | 38 |
| 3 | house-gbm | 28.5 | 0.68 | 0.308 | 0.022 | 23 |
| 4 | house-analog | 28.0 | 0.69 | 0.308 | 0.022 | 23 |
| 5 | baseline-consensus | 26.1 | 0.42 | – | – | 48 |
| 6 | baseline-icon | 19.6 | 0.50 | – | – | 48 |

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
| 1 | house-gbm | 35.2 | 1.53 | 0.599 | 0.059 | 13 |
| 2 | house-analog | 27.4 | 1.72 | 0.629 | 0.054 | 13 |
| 3 | baseline-icon | 21.3 | 1.45 | – | – | 37 |
| 4 | baseline-consensus | 20.7 | 1.42 | – | – | 38 |
| 5 | baseline-ecmwf | 19.8 | 1.45 | – | – | 31 |
| 6 | baseline-aifs | 18.5 | 1.50 | – | – | 38 |
| 11 | **open-powder-ensemble** | 11.4 | 1.38 | 0.567 | 0.043 | 33 |

### stations — **#11** of 21 (Powder Accuracy 22.8, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 0.97 | 0.347 | 0.024 | 17 |
| 2 | baseline-consensus | 33.6 | 1.01 | – | – | 53 |
| 3 | house-analog | 33.4 | 1.15 | 0.420 | 0.033 | 38 |
| 4 | house-gbm | 32.7 | 1.12 | 0.416 | 0.033 | 38 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 28.1 | 1.07 | 0.466 | 0.034 | 51 |
| 11 | **open-powder-ensemble** | 22.8 | 1.16 | 0.417 | 0.022 | 38 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-ecmwf | 51.2 | 1.35 | – | – | 18 |
| 2 | baseline-consensus | 49.2 | 1.23 | – | – | 18 |
| 3 | house-blend | 47.1 | 1.26 | 0.615 | 0.082 | 18 |
| 4 | baseline-openmeteo | 46.8 | 1.21 | – | – | 18 |
| 5 | baseline-icon | 46.7 | 1.22 | – | – | 18 |
| 6 | deep-powder | 45.7 | 0.32 | 0.151 | 0.000 | 8 |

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
