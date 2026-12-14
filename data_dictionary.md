# Data Dictionary

Column definitions, units, and conventions for every CSV in [`data/`](data/). All files are UTF-8 with a header row. These are **derived** (processed) time series; raw waveforms are not distributed.

## Global conventions

- **Missing values** are empty fields (e.g., GNSS rate on the first day, environmental variables before sensor deployment). They are not zero-filled.
- **Local tangent-plane coordinates**: absolute lon/lat are withheld to protect the engineering site. `easting_m` / `northing_m` are meters relative to the array centroid; relative geometry and inter-station distances are preserved. See the Coordinate desensitization section in [`README.md`](README.md).
- **Date formats differ between files** (legacy processing pipelines). They are listed explicitly per file below; parse accordingly.

| File(s) | `date`/`day` format | Example |
|---|---|---|
| `f0_daily.csv`, `dvv_K_daily.csv`, `eta_d_daily.csv`, `reservoir_level.csv`, `environmental_noise.csv` | `YYYYMMDD` (8-digit integer-like string) | `20251025` |
| `gnss_daily.csv`, `microseismic_daily.csv` | `YYYY-MM-DD` (ISO 8601) | `2025-10-01` |

- **Station identifiers**: six-digit nodal seismometer IDs (e.g., `5200326`); GNSS/accelerometer labels (`G2`, `GP01SX`, `JZ01`). Station pair IDs are `ID1-ID2`.
- **Failure window** used for statistics: 20 May – 7 June 2026. Peak displacement rate 465 mm/h on 1 June 2026; localized rupture 13:44 on 7 June 2026.

---

## `station_metadata.csv` (6 rows)

| Column | Unit | Definition |
|---|---|---|
| `station` | — | Nodal seismometer ID |
| `easting_m`, `northing_m` | m | Local tangent-plane position relative to array centroid |
| `elevation_m` | m | Station elevation |
| `f0_Hz` | Hz | Yearly median-stacked HVSR resonance frequency |
| `H_Vs295_m` | m | Cover thickness from H = Vs/(4 f0), Vs = 295 m/s |

## `f0_daily.csv` (1992 rows)

| Column | Unit | Definition |
|---|---|---|
| `station` | — | Nodal seismometer ID |
| `date` | `YYYYMMDD` | Day |
| `f0_Hz` | Hz | Daily resonance frequency (narrowband-tracked HVSR peak) |
| `amplitude` | — | H/V spectral amplitude A0 at f0 (dimensionless) |

## `dvv_K_daily.csv` (5385 rows)

| Column | Unit | Definition |
|---|---|---|
| `pair` | — | Station pair `ID1-ID2` |
| `dist_m` | m | Inter-station distance (88–434 m) |
| `day` | `YYYYMMDD` | Day |
| `dvv` | % | Relative seismic-velocity change (stretching method, vs. median reference CCF) |
| `corr` | — | Cross-correlation coefficient CC with the reference (pairs with CC ≥ 0.4 retained) |
| `K` | — | Coda decorrelation K = 1 − CC |

## `dvv_pair_stats.csv` (15 rows)

| Column | Unit | Definition |
|---|---|---|
| `pair`, `dist_m` | — / m | Station pair and distance |
| `n_days` | — | Number of valid days |
| `dvv_median_pct`, `dvv_std_pct` | % | Median and standard deviation of daily dv/v |
| `corr_median` | — | Median CC |

## `eta_d_daily.csv` (23 rows)

| Column | Unit | Definition |
|---|---|---|
| `date` | `YYYYMMDD` | Day (accelerating + failure windows only) |
| `disp_increment_mm` | mm | Daily GNSS displacement increment Δd (fastest station GP05SX) |
| `n_windows` | — | Number of valid 30 s windows across six nodes (17280 = full coverage) |
| `mean_v2` | (m/s)² | Daily mean squared horizontal ground velocity ⟨v²⟩ |
| `eta_d` | m/s² | ηd = ⟨v²⟩/Δd, proportional to radiated energy per unit displacement |

## `gnss_daily.csv` (5056 rows)

| Column | Unit | Definition |
|---|---|---|
| `station` | — | GNSS station label |
| `date` | `YYYY-MM-DD` | Day (from October 2024) |
| `disp_mm` | mm | Cumulative surface displacement |
| `rate_mm_h` | mm/h | Displacement rate (empty on the first day) |

## `microseismic_daily.csv` (383 rows)

Covers 1 October 2025 – 18 October 2026, aligned with the seismometer-derived series (`f0_daily`, `dvv_K_daily`), which end 18 October 2026. The raw accelerometer files extend to 28 October; the last ten days lie outside the shared analysis axis.

| Column | Unit | Definition |
|---|---|---|
| `date` | `YYYY-MM-DD` | Day |
| `acc_max_<ST>_mg` | mg (10⁻³ g) | Daily maximum ground acceleration at accelerometer ST (`G2`, `GP01SX`, `JZ01`); empty when no reading that day |
| `acc_n_<ST>` | — | **Count of accelerometer readings exceeding 15 mg that day.** A threshold-crossing proxy, not an STA/LTA event detection: no magnitude threshold, and no removal of rainfall or reservoir-operation transients. It is **sampling-rate dependent** and therefore not directly comparable between intervals with different acquisition settings. |

`JZ01` is the reference station on stable ground.

**Acquisition caveats for `acc_n_*`:**

- Normal sampling is one reading every 7200 s (~12–14/day). From **13 June to 2 July 2026** the G2 sampling interval dropped to ~11 s (median), i.e. the instrument entered a high-frequency/triggered mode; the elevated `acc_n_G2` in that interval largely reflects readout density, not stronger rupture. The six nodal seismometers have **no waveform data for the same 20 days** (a genuine data gap).
- **20 August – 14 October 2026**: G2 has no readings (56 days); `acc_max_G2_mg` is empty and `acc_n_G2` is 0 for those rows. `GP01SX` and `JZ01` have near-complete coverage over the same interval.
- The 15 mg threshold and acquisition settings are unchanged across the file; no renormalization has been applied.

## `reservoir_level.csv` (501 rows)

| Column | Unit | Definition |
|---|---|---|
| `date` | `YYYYMMDD` | Day |
| `level_m` | m | Three Gorges reservoir water level |
| `rate_m_per_day` | m/d | Daily level change (negative = drawdown) |

## `environmental_noise.csv` (501 rows)

| Column | Unit | Definition |
|---|---|---|
| `date` | `YYYYMMDD` | Day |
| `reservoir_level_m`, `reservoir_rate_m_d` | m, m/d | Reservoir level and drawdown rate |
| `K_median` | — | Daily median coda decorrelation K |
| `dvv_median_pct` | % | Daily median dv/v |
| `f0_median_Hz` | Hz | Daily median f0 |
| `soil_moisture_pct` | % | Volumetric soil-moisture content (four sensors on the slide, from 14 June 2026; empty before deployment) |

## `bootstrap_f0.csv` (6 rows)

Moving-block bootstrap of f0 (block length 7 d, 2000 resamples), failure window vs. rest of year.

| Column | Unit | Definition |
|---|---|---|
| `station` | — | Nodal seismometer ID |
| `n_days`, `n_crisis_days` | — | Total days / failure-window days |
| `f0_median_Hz`, `f0_crisis_median_Hz` | Hz | Median f0 over rest of year / failure window |
| `obs_diff_Hz` | Hz | Observed difference |
| `bootstrap_p` | — | Bootstrap p-value |
| `null_mean_Hz`, `null_std_Hz`, `null_q025_Hz`, `null_q975_Hz` | Hz | Null-distribution mean, std, and 2.5/97.5 percentiles |
| `lag1_autocorr` | — | Lag-1 autocorrelation of daily f0 |
| `n_eff`, `n_eff_ratio` | — / — | Effective sample size and its ratio to nominal |

## `Vs_sensitivity.csv` (6 rows)

| Column | Unit | Definition |
|---|---|---|
| `station` | — | Nodal seismometer ID |
| `f0_Hz` | Hz | Resonance frequency |
| `H_Vs{133,200,250,295,350,400}_m` | m | Cover thickness H = Vs/(4 f0) for Vs = 133–400 m/s |

---

## Figures

| File | Description |
|---|---|
| `figures/figS1_reservoir.png` | Figure S1 — reservoir-level drawdown vs. f0 and dv/v |
| `figures/figS2_K.png` | Figure S2 — full-year coda decorrelation K with February–April transient |

## Reproducibility note

Values are the exact derived series used to generate the manuscript figures. Processing parameters (HVSR windowing, Konno–Ohmachi smoothing, quiet-window selection, coda stretching, ηd definition) are documented in [`supplemental_material.md`](supplemental_material.md) §S2. The two date formats above are preserved from the original processing scripts; they are reported here rather than silently rewritten so that existing analyses remain reproducible.
