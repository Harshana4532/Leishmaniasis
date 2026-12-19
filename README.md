# Environmental memory, vector biology and the changing epidemiology of cutaneous leishmaniasis in Sri Lanka

Companion data, code and results package for the Acta Tropica manuscript by I.L. Jayasekara and colleagues. Assembled 19 December 2026. Intended repository: https://github.com/Harshana4532/Leishmaniasis (not uploaded or independently checked).

## Quick start
Python 3.10+; from the extracted repository root:

```sh
python -m pip install -r requirements.txt
python code/audit_recovered_panel.py
python code/reproduce_summary.py
python code/restore_archive_inputs.py
```

The first two analytical scripts were run successfully in this packaging session. The panel audit matched every cell of the 657-week × 26-region surveillance table to the 17,082-row, 162-column ecological panel, including 31,329 notifications and all annual and regional totals. It confirmed 3,744 monthly observations with 30,711 notifications, the pre/post mean ratio of 3.2741, and the top-three shares of 64.329% and 40.293%. See `results/reproduced/panel_audit.json`. This verifies internal numerical agreement, not an independent WER source audit.

The restore script makes byte-identical copies of shared files omitted from historical directories solely to reduce ZIP duplication. It checks SHA-256, refuses to overwrite changed files and requires no network. Run it before executing the historical models.

## Repository structure
- `data/source/`: recovered original wide notification table and public-source sandfly workbook.
- `data/processed/`: weekly ecological panel, monthly panel, site-month linkages, regional geometry and adjacency.
- `data/aggregate/`: tabulated historical annual, regional and transition results.
- `code/`: panel audit, summary reproduction, shared-file restoration, optional weekly panel validation and equation transcription.
- `results/reported/`: manuscript/supplement numerical summary tables; `results/reproduced/`: newly regenerated summary checks and plots.
- `historical/S1_S3_regime/`: acquisition code, Stage I–IV and regime models, archived results and original input packages.
- `historical/S4_dynamics/`: dynamical transition and sensitivity scripts/outputs.
- `historical/S5_multiscale/`: stage/sex biological calibration scripts, fitted parameters/states, predictions, and scoring.
- `historical/S6_environmental_pathways/`: extended environmental/mechanistic pathway fits, hybrid evaluation, perturbations, prediction arrays and scoring.
- `historical/S7_synthesis/`: longitudinal count models, time controls, spatial count models, hybrid boosting, geographical snapshot and exposure analyses; archived results and inputs.
- `analysis/longitudinal/`: earlier longitudinal replay and archived fit/forecast/pulse outputs; `analysis/control/`: conditional control reconstruction.
- `archives/`: original nested source bundles for earlier data and models.
- `figures/archived/`: published-style figures; `manuscript/`: latest author-edited main PDF and corrected S1–S10.
- `docs/`: provenance, run logs, and duplicate-input restoration manifest.
- `SHA256SUMS.txt`: integrity hashes for the distributed files.

## Re-running the historical analyses
Install the additional dependencies in `requirements-models.txt`. Restore shared inputs first. Use the archived README and script arguments in each historical analysis directory; some acquisition scripts require credentials, external services, or local path changes. Model estimation may be computationally expensive and can overwrite stored results: keep an untouched copy. Historical archive documents contain earlier scientific interpretations and QA terminology; the latest main manuscript and corrected supplements govern the current study.

For the S7 analyses, after restoration, from `historical/S7_synthesis/`:
```sh
python longitudinal.py
python time_controls.py
python spatial_counts.py
python snapshot_analysis.py --master master_vegetation_sensitivity.csv
python hybrid.py
```
These commands are recovered from the original analysis documentation, not freshly executed here.

For the saved reconstruction replay from the repository root:
```sh
mkdir -p results/replayed_longitudinal
cp analysis/longitudinal/fit.json results/replayed_longitudinal/
python analysis/longitudinal/replay_longitudinal.py data/processed results/replayed_longitudinal
```
On Windows use the equivalent folder creation/copy commands. The replay was attempted but could not run here because Numba is unavailable. This archived reconstruction is not identical to the original E6 calibration. The original model outputs and fitting archives are retained separately.

## Scope and release
The earlier aggregate-only archive has been expanded with actual recovered data and model artifacts. No data were invented or rescaled. No end-to-end rerun of every model was performed, and exact environment/dependency reproduction is not certified. Original inputs and code for historical studies are retained, with superseded draft figures/manuscripts generally omitted from the extracted working directories. Some immutable archived ZIPs contain historical documents and figures. Archived fitted outputs must not be described as freshly estimated.

Before making this repository public, obtain author approval and verify applicable attribution and redistribution terms, including those of third-party data and code. No license or Zenodo DOI is assigned here. Verify the GitHub link and author statements before journal submission. Use Git or GitHub Desktop rather than the web upload interface, as some files exceed 25 MB. Unzip this package and commit its contents; do not upload the entire ZIP as one repository file. Every distributed individual file is below 100 MiB.

## Current submission companion
The current condensed 26-page supporting information is included as manuscript/supplements_condensed.pdf. The complete earlier technical compilation is retained as manuscript/supplements.pdf, alongside individual supplementary reports. The manuscript itself is unchanged.

See UPLOAD_TO_GITHUB.md for uploading this repository in one commit.
