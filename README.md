# BUASF: zone-calibrated position regions for indoor-outdoor localization

Code and saved results for the paper "Zone-Calibrated Position Regions for Uncertainty-Aware Indoor-Outdoor Localization Under Sensor Loss".
The method (BUASF) returns a region meant to contain the true position with a chosen probability. It uses one error limit
indoors and another at the indoor-outdoor boundary, and new limits when a ranging technology is lost. Everything runs on a CPU.

## Rebuild the paper's numbers, tables and result figures
No dataset is needed. This takes about 10 seconds and writes to `paper/output/`.

```bash
pip install -r requirements.txt
bash reproduce_paper.sh
```

The pinned versions need Python 3.13. The architecture figure is drawn separately in `paper/arch.tex`.

## Layout
| Path | Content |
|---|---|
| `buasf/` | Method, HYMN loader, baselines, IPIN signal maps and grid filter, satellite model, moving filters |
| `scripts/` | One script per experiment group, plus tuning, statistics and timing |
| `after/` | Analyses A1 to A6, added after the review, with their plan and run log |
| `checks/` | Development-only check of a calibration flaw in three baselines |
| `paper/` | Builds the paper's numbers, tables and result figures from `results/` |
| `notebook/` | The same experiments for a Google Colab CPU runtime |
| `results/`, `logs/` | Saved outputs, logs and the list of runs after the code freeze |
| `tests/` | Unit tests |
| `third_party/` | Published HYMN benchmark methods |
| `config.json`, `ipin_config.json` | Settings chosen on development data |

## Datasets
Download them from their owners. None is included here.

| Dataset | Source | Version used | Licence |
|---|---|---|---|
| HYMN | [TUD-ITVS/HYMN-dataset](https://github.com/TUD-ITVS/HYMN-dataset) | tag 1.3, commit 8ae0f89 | CC BY 4.0 |
| IPIN 2025 Track 3 | [Zenodo 17087349](https://doi.org/10.5281/zenodo.17087349) | zip MD5 e2d7c6101e9565d857abf228d52c93f4 | CC BY 4.0 |
| smartLoc (text version) | [TUC-ProAut/libRSF](https://github.com/TUC-ProAut/libRSF), folder `datasets/smartLoc` | commit 5cfdd8f | see the dataset's own licence file |
| UWB-ASC | [PaulSchwarzbach/UWB-ASC-dataset](https://github.com/PaulSchwarzbach/UWB-ASC-dataset) | commit 5b5ddff | CC BY 4.0 |

## Run the experiments again
These commands overwrite files in `results/`, so work in a copy. The main HYMN run took 21 minutes on 4 cores.

```bash
python -m pytest tests
python scripts/run_hymn.py <HYMN> results/hymn_main main 20
python scripts/analyse_hymn.py results/hymn_main main
bash run_after_freeze.sh <HYMN>
python scripts/prepare_ipin.py <IPIN> ipin.pkl
bash run_other_datasets.sh ipin.pkl <smartLoc> <UWB-ASC> <HYMN>
bash run_after_review.sh <HYMN> <new output folder>
```

For Colab, open `notebook/BUASF_colab.ipynb`, set `REPO_URL` to this repository's address, choose a CPU runtime and run all cells.

## Read this before using the results
- **Where the saved results come from:** 4-core Linux cloud machines, not Google Colab.
- **What is confirmatory:** only the primary HYMN test on the reserved points (`results/hymn_main/main_primary.json`). Everything in `after/`
  was planned after those results were known.
- **Frozen code:** `FREEZE.json` holds a hash of `buasf/`, `scripts/` and `third_party/`. The reserved HYMN points and the IPIN
  scoring walk cannot be loaded if one of those files changes, even by a comment or a line ending.
- **Areas:** `main_e2_e3_table.csv` and `main_e5_loss.csv` hold mean areas over points. The paper reports medians, computed from
  `main_point_means.csv`.
- **Satellites in HYMN 1.3:** `after/satellites.py` adds the missing satellite clock term and corrects an 18 s offset in the satellite positions.
- **Baselines marked "after ..."** are our own versions of published ideas, not the authors' code.
- Choices, departures from the protocol and a known flaw are in `IMPLEMENTATION_NOTES.md`.

## Licence
Our code is under the MIT licence (`LICENSE`). Third-party code and data keep their own terms: see `THIRD_PARTY_NOTICES.md`.
