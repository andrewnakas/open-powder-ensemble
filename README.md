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
_Updated 2026-12-17 01:55 UTC from PowderBench leaderboards._

### alps — **#16** of 19 (Powder Accuracy 14.8, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.8 | 1.27 | 0.445 | 0.042 | 18 |
| 2 | baseline-consensus | 39.8 | 1.32 | – | – | 32 |
| 3 | baseline-ukmo | 38.3 | 1.42 | – | – | 32 |
| 4 | baseline-openmeteo | 37.8 | 1.30 | – | – | 32 |
| 5 | baseline-icon | 37.6 | 1.31 | – | – | 32 |
| 6 | house-blend | 37.0 | 1.29 | 0.603 | 0.058 | 32 |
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
| 2 | house-blend | 35.0 | 0.65 | 0.290 | 0.024 | 18 |
| 3 | baseline-gem | 31.5 | 0.69 | – | – | 18 |
| 4 | baseline-aifs | 31.3 | 0.70 | – | – | 18 |
| 5 | baseline-ukmo | 30.9 | 0.69 | – | – | 18 |
| 6 | open-powder-ml | 30.4 | 0.84 | 0.281 | 0.038 | 9 |

### nohrsc — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-nbm | 36.3 | 0.47 | – | – | 12 |
| 2 | house-blend | 33.8 | 0.55 | 0.225 | 0.014 | 12 |
| 3 | baseline-consensus | 33.1 | 0.56 | – | – | 12 |
| 4 | baseline-icon | 30.7 | 0.57 | – | – | 12 |
| 5 | baseline-ecmwf | 29.3 | 0.59 | – | – | 12 |
| 6 | baseline-ukmo | 28.1 | 0.61 | – | – | 12 |

### nordic — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 32.7 | 0.30 | 0.117 | 0.000 | 8 |
| 2 | baseline-icon | 23.4 | 0.50 | – | – | 19 |
| 3 | baseline-consensus | 23.0 | 0.48 | – | – | 19 |
| 4 | house-blend | 18.8 | 0.51 | 0.214 | 0.000 | 19 |
| 5 | baseline-openmeteo | 17.1 | 0.52 | – | – | 19 |
| 6 | baseline-ukmo | 16.4 | 0.51 | – | – | 19 |

### observers — **#2** of 21 (Powder Accuracy 35.1, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.2 | 0.43 | 0.164 | 0.008 | 17 |
| 2 | **open-powder-ensemble** | 35.1 | 0.34 | 0.129 | 0.004 | 38 |
| 3 | house-gbm | 28.2 | 0.60 | 0.273 | 0.009 | 20 |
| 4 | house-analog | 27.5 | 0.61 | 0.272 | 0.009 | 20 |
| 5 | baseline-consensus | 25.2 | 0.38 | – | – | 45 |
| 6 | baseline-icon | 19.7 | 0.44 | – | – | 45 |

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

### resorts-na — **#10** of 21 (Powder Accuracy 11.4, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 38.1 | 1.50 | 0.606 | 0.053 | 10 |
| 2 | house-analog | 26.8 | 1.77 | 0.650 | 0.052 | 10 |
| 3 | baseline-icon | 20.9 | 1.45 | – | – | 35 |
| 4 | baseline-consensus | 19.7 | 1.42 | – | – | 35 |
| 5 | baseline-ecmwf | 19.2 | 1.43 | – | – | 28 |
| 6 | baseline-wpc | 18.6 | 1.42 | 0.625 | 0.044 | 17 |
| 10 | **open-powder-ensemble** | 11.4 | 1.38 | 0.567 | 0.043 | 33 |

### stations — **#11** of 21 (Powder Accuracy 22.8, 38 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 0.97 | 0.347 | 0.024 | 17 |
| 2 | baseline-consensus | 33.9 | 1.01 | – | – | 50 |
| 3 | house-analog | 33.8 | 1.17 | 0.427 | 0.034 | 35 |
| 4 | house-gbm | 32.8 | 1.13 | 0.423 | 0.034 | 35 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 28.5 | 1.07 | 0.468 | 0.034 | 48 |
| 11 | **open-powder-ensemble** | 22.8 | 1.16 | 0.417 | 0.022 | 38 |

### world — not entered yet

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-ecmwf | 49.7 | 0.91 | – | – | 15 |
| 2 | deep-powder | 45.7 | 0.32 | 0.151 | 0.000 | 8 |
| 3 | open-powder-ml | 45.6 | 0.32 | 0.153 | 0.001 | 9 |
| 4 | baseline-consensus | 45.6 | 0.90 | – | – | 15 |
| 5 | house-blend | 44.7 | 0.86 | 0.418 | 0.025 | 15 |
| 6 | baseline-icon | 43.6 | 0.85 | – | – | 15 |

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
