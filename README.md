# USCRN rainfall screening

Research materials for **Does Missingness Structure Improve Screening of Short-Duration Precipitation Maxima?** Author: David Johnson, djohnson@coaps.fsu.edu.

The study compares five fixed missingness scores at equal numbers of retained calendars. It uses a fixed MayÃ¢â‚¬â€œOctober season and evaluates rolling 30-, 60-, and 180-minute maxima. The primary later-year comparison uses 2021Ã¢â‚¬â€œ2025 observations, a 60-minute duration, and loss strictly greater than 10%. Earlier 2010Ã¢â‚¬â€œ2020 work is development evidence.

## Download and use

Download every `uscrn_frozen_materials_*.zip` file and `figure_reproduction.zip`. Each is a separate ordinary ZIP archive. Extract all of them into the same empty working directory; they preserve complementary parts of one directory tree. `FILES_SHA256.csv` lists the download checksums. The extracted `reproducibility/ARCHIVE_FILES.csv` records all 2,986 frozen files, including the 205 restored metadata files.

Install the Python dependencies in `requirements-manuscript.txt`, then run `python scripts/build_figures.py` from that working directory to regenerate the six figures from frozen derived results. This step does not download precipitation or refit a score. Cartopy uses its standard Natural Earth map data.

## Scientific reproduction

The frozen snapshot includes the protocol, analysis plan, code, tests, source URLs and hashes, selections, and complete derived results. Raw NOAA precipitation is not redistributed. Inspect `reproducibility/NOAA_INPUTS.csv` for the exact original input versions. The reacquisition script defaults to listing requirements; downloading requires its explicit `--download` option and a separate destination. Changed input hashes are not silently accepted.

The original scientific execution order is in `reproducibility/snapshot/rainfall_paper_v2_20260908T204637Z/final_validation_20260909T024505Z/README.md`. Historical absolute paths are retained in the frozen records. A complete raw-data rerun needs a fresh output directory and explicit path mapping; it has not been demonstrated on a clean machine in manuscript preparation. Presentation rebuilding and verification of saved results are separate from raw-data reproduction.

The referenceÃ¢â‚¬â€œtemplate combinations share sources. Their number is not an independent sample size. These materials do not establish statistical equivalence, national outage risk, or the physical cause of gauge failures.

## Release and permissions

This is the initial research-materials deposit. No journal acceptance or DOI is claimed. The author has not selected an additional reuse license; existing third-party notices and terms remain applicable. Contact the author about reuse permissions. Raw NOAA data remain available from their official sources.

## Archive maintenance

The current release uses neutral research wording in administrative notes and descriptive names for result-table and pause-checkpoint files. Related source references and release checksums were updated together. Scientific decisions, dates, algorithms, observations, selections, and results are unchanged. The internal usage-budget sentence was omitted. Historical execution hashes describe the original records; `reproducibility/ARCHIVE_FILES.csv` describes this release.
