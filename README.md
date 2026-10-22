# USCRN rainfall screening

Research materials for **Screening incomplete rainfall records for hourly seasonal maxima at equal record retention**, by David Johnson (djohnson@coaps.fsu.edu).

The study compares five screening rules while keeping the same number of incomplete rainfall records. Observed gaps are applied to complete May-October seasons, and rolling 30-, 60- and 180-minute maxima are compared before and after deletion. The primary comparison uses 2021-2025 records, hourly maxima and underestimation strictly greater than 10%. The 2010-2020 records were used during method development.

## October 2026 revision

Download [uscrn_revision_20261022.zip](uscrn_revision_20261022.zip) for the revised figures, numerical source tables, independent raw-data calculations, selection-overlap checks and tied-score comparisons. [REVISION_SHA256.csv](REVISION_SHA256.csv) gives the archive checksum.

Extract the archive into a new directory and follow its README. The reproduction script checks input hashes and recalculates rainfall maxima from the original NOAA files. Raw NOAA observations are downloaded separately; their exact filenames, URLs, byte counts and checksums are included. The package provides complete instructions and checked dependency versions.

## Original analysis

The September 2026 analysis scripts and supporting files remain in [uscrn_frozen_materials_01.zip](uscrn_frozen_materials_01.zip), [uscrn_frozen_materials_02.zip](uscrn_frozen_materials_02.zip) and [figure_reproduction.zip](figure_reproduction.zip). Extract these three archives into the same new directory. [FILES_SHA256.csv](FILES_SHA256.csv) gives their checksums. The extracted `reproducibility/ARCHIVE_FILES.csv` lists the original release files.

For the original figures, install `requirements-manuscript.txt` and run `python scripts/build_figures.py` from that extracted directory. The original raw-data execution instructions are in `reproducibility/snapshot/rainfall_paper_v2_20260908T204637Z/final_validation_20260909T024505Z/README.md`; those scripts use historical paths that need explicit mapping on another computer.

## Interpretation and permissions

Reference seasons and gap patterns are reused, so the combinations are not independent observations. The experiment tests specified gaps in complete rainfall records; it does not reconstruct missing rainfall at the source station or estimate nationwide outage risk. New comparisons developed after examining the later period are exploratory.

The author has not assigned a software license. Contact the author about reuse permissions. Existing third-party notices remain applicable, and raw NOAA data remain available from their official sources.
