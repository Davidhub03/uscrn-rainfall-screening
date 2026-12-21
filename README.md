# USCRN rainfall screening

Code, checksums, derived tables, and figures for **Screening incomplete rainfall records for hourly seasonal maxima at equal record retention**, by David Johnson (djohnson@coaps.fsu.edu).

This study tests how different screening rules perform when you keep the same share of incomplete five-minute warm-season rain-gauge records from the U.S. Climate Reference Network (USCRN). All fitted rules and parameters are calibrated on 2010–2020 and evaluated out-of-sample on 2021–2025. Pairing 190 complete May–October seasons with 292 observed gap patterns gives 55,480 combinations at 30, 60, and 180 minutes, with underestimation strictly above 10% as the main error benchmark.

## December 2026 major revision (R1)

Download [uscrn_revision_r1_20261220.zip](uscrn_revision_r1_20261220.zip) for the complete R1 package submitted to *Theoretical and Applied Climatology*. Check its hash in [REVISION_R1_SHA256.csv](REVISION_R1_SHA256.csv) and see [CHANGELOG.md](CHANGELOG.md) for what changed.

What is inside the R1 zip:
- Portable Python scripts under `analysis/` that detect extracted archive paths automatically (no manual path edits needed).
- All 27 CSV and JSON output tables and summaries under `analysis/outputs/`.
- Vector PDF and 600 DPI PNG copies of Figs. 1–7 and Fig. S1, along with the data tables behind each plot.
- Both 2010–2020 calibration metadata (`study/calibration_2010_2020/`, `RAW_FILES_2010_2020.csv`) and 2021–2025 validation metadata (`study/`, `RAW_FILES.csv`).
- Original download and maxima-reproduction scripts under `scripts/`.

To rebuild the figures and run the checks from the included CSV and JSON files without downloading raw NOAA observations:

```bash
python -m pip install -r requirements.txt
python analysis/build_revision_figures.py
python analysis/verify_t1_t5_suite.py
```

Raw NOAA USCRN `subhourly01` files are not redistributed here. Grab them directly from [NOAA NCEI](https://www.ncei.noaa.gov/pub/data/uscrn/products/subhourly01/) using the URLs, byte sizes, and SHA-256 checksums in `RAW_FILES_2010_2020.csv` (save into `raw/2010_2020/`) and `RAW_FILES.csv` (save into `raw/2021_2025/`), then re-run the analysis scripts from scratch.

## Earlier releases

Earlier packages stay here untouched for reference:
- **October 2026 submission:** [uscrn_revision_20261022.zip](uscrn_revision_20261022.zip) (checksum in [REVISION_SHA256.csv](REVISION_SHA256.csv)).
- **September 2026 original analysis:** [uscrn_frozen_materials_01.zip](uscrn_frozen_materials_01.zip), [uscrn_frozen_materials_02.zip](uscrn_frozen_materials_02.zip), and [figure_reproduction.zip](figure_reproduction.zip) (checksums in [FILES_SHA256.csv](FILES_SHA256.csv)). Extract those three zips into the same empty folder.

## Notes and license

Reference seasons and gap patterns are reused across pairs, so individual combinations are not independent draws; uncertainty estimates use a two-way cluster bootstrap over linked-location groups. The experiment tests real missing-data calendars placed onto complete seasons rather than trying to fill missing rainfall at the original site.

All code and documentation added for this repository are shared under the [MIT License](LICENSE). Raw USCRN observations remain public NOAA data and are governed by their original notices.
