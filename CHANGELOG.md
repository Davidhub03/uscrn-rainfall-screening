# Changelog

Project: Screening incomplete rainfall records for hourly seasonal maxima at equal record retention  
Journal: Theoretical and Applied Climatology (Springer Nature, Submission 0ddb604e-e8a5-423c-b2aa-45f209b2b7bf)  
Author: David Johnson (`djohnson@coaps.fsu.edu`)

## 2026-12-20 (Major Revision R1)

### New analyses and checks
- Added `analysis/window_loss_theory_and_fragmentation.py` to check the exact rolling-window counting identity (algebraically, across 2,946 synthetic cases, and across all 2,478 USCRN pattern-duration pairs), inspect whole clock-hour missing runs in 2010-2020 and 2021-2025, run the equal-completeness gap-spacing experiment across four gap styles, and test complete-window coverage against completeness in a 400-pattern mixed pool.
- Added `analysis/mnar_and_information_tiers.py` to compute 2010-2020 monthly storm weights and station median maxima, evaluate seasonally weighted window coverage (`S_clim`) and magnitude-adjusted completeness (`S_obs`) out-of-sample on 2021-2025, test the nine-setting (`alpha`, `eps_0`) grid, and run the storm-coupled outage experiment (`gamma` = 0, 2, 5, 15, 50).
- Added `analysis/weighting_bootstrap_and_sensitivities.py` for retention-to-completeness cutoffs, top-10 exceedance patterns, the multiplicity-weighted two-way cluster bootstrap (2,000 replicates, two seeds), equal-station-weight matched retention, 281-calendar deduplication, spatial tie bounds, local-standard-time alignment, and restoration of the 87 30-day zero-run seasons.
- Added `analysis/colocated_sensor_and_selection_bias.py` to inspect co-located air temperature, relative humidity, and surface wetness sensors during real 2010-2020 and 2021-2025 precipitation outages, fit the 2010-2020 storm-survival logistic model (`S_met`), score `S_met` out-of-sample under both within-season and pooled retention, and quantify sample mean, L-moment, GEV, and station-normalized Index-Flood return-level bias.
- Updated `analysis/verify_t1_t5_suite.py` to cover all 27 output files, exact calibration year bounds (2020 or earlier), out-of-sample storm-model ROC AUC (`0.9861`), bootstrap seed checks, cross-table parity, and exact agreement with the 60 baseline integer counts from the October 2026 submission.

### Fixes applied during final review
- Fixed the multiplicity weights inside the two-way cluster bootstrap in `analysis/weighting_bootstrap_and_sensitivities.py` and added regional `S_clim` and pooled `S_obs` to the bootstrap comparison.
- Standardized pooled two-dimensional SHA-256 tie breaking (`reference SHA-256`, `pattern SHA-256`) across all scripts so pooled `S_obs` matches across every table (1,042 exceedances at 99% retention).
- Split unmonitored missing clock hours cleanly into full-station dropouts (30.68%) and partial single-sensor outages (10.68%), and added the station-normalized Index-Flood L-moment and GEV comparison (`analysis/outputs/index_flood_selection_bias_check.csv`).
- Updated all six scripts under `analysis/` to auto-detect extracted archive paths with zero hard-coded user directories.
- Bundled the 2010-2020 calibration metadata, pair-outcome arrays, and `RAW_FILES_2010_2020.csv` SHA-256 manifest in Supplementary Information 2, stripped local path prefixes from `station_season_inventory_v2.csv`, and verified standalone execution of `build_revision_figures.py` and `verify_t1_t5_suite.py` inside the unpacked zip.
- Corrected the USCRN weighing-bucket gauge hardware description (single weighing-bucket gauge with three vibrating-wire depth sensors, surface wetness sensor, and backup tipping-bucket gauge), clarified within-season versus pooled `S_met` and `S_obs` comparisons, corrected citation attribution and bibliography sorting, and updated all tables, figures, manuscript prose, supplement notes, and reviewer responses.
