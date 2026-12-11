# PAS

Code and reference results for **Prediction-Aligned Shrinkage for Low-Label
Selective Root-Cause Analysis**, manuscript snapshot `ESANN_20261125_151156`.
Authors: Manh Ha Le, Chi Vy Pham, Quang Diep Pham, Viet Quan Dinh, Van Hien Le.

## Five-file repository

Upload these five files together to the repository root: `README.md`,
`requirements.txt`, `reproduce.py`, `source.zip`, `data.zip`. The two inner ZIPs
contain ordinary Python source and reference data, not executables or a Python
environment. Leave them zipped for upload. The launcher verifies SHA-256 and
extracts them into a new `runs/` directory for each command. To inspect all source
without running experiments, use `python reproduce.py unpack`.

## Setup and execution

Python 3.13, NumPy 2.2.4, CPU only. In Windows PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe reproduce.py verify
.\.venv\Scripts\python.exe reproduce.py check
.\.venv\Scripts\python.exe reproduce.py smoke
```

On Linux/macOS, create the environment with `python3.13 -m venv .venv` and use
`.venv/bin/python` for the remaining commands. Do not use Python `-O`.
`check` runs 24 model, masking, loader and comparison tests. `smoke` runs the
seed-41 simulation; it is not a full paper reproduction.

For the complete public and synthetic study, choose one:

```text
python reproduce.py full --download
python reproduce.py full --data-dir PATH_TO_ORIGINAL_ARCHIVES
```

The first explicitly permits publisher downloads. The second is offline and
expects `RE1-OB.zip`, `RE1-SS.zip`, `RE1-TT.zip` in the specified directory.
Original archives are about 390 MB and are not redistributed. Allow several
minutes and at least 2 GB of free space. No GPU, API key or 5G lab is needed.
Every run gets an isolated workspace; source/data ZIPs are not modified.
Top-level `run_report.json` records command status. The nested PAS run includes
`run.json`, predictions and `verification.json`. Nineteen reference files are
compared with absolute/relative tolerance `1e-8`; byte checks on prediction CSVs
are separate, stricter diagnostics.

## Data and protocol

RCAEval v2: https://zenodo.org/records/14590730. Original archive MD5 values:

```text
RE1-OB.zip  47cce26ed24140e8974e68f9db2a5e9c
RE1-SS.zip  d2b15cbd3bb3cf6ec5f3cc65f7fac225
RE1-TT.zip  48a26925ce47fd4bcfbedbae4f31475b
```

`data/manifest.json` contains selected CSV SHA-256 hashes, candidate sets,
context dtypes and feature fingerprints. The loader rebuilds features from all
375 incidents and validates them before training. OB uses `data.csv`; SS/TT use
`simple_data.csv`. Changes over the 300-second pre/post injection windows are
normalized, capped and transformed with `log1p`. Missingness remains explicit.

Five outer folds, seeds 41/73/109, eight observation regimes, twelve selectors.
Variants stay grouped by incident. Rankers use 24 tanh units, 120 Adam steps,
learning rate 0.008, weight decay 0.002. PAS uses a confidence-log-odds offset,
20 standardized features plus intercept, ridge 1.0 and intercept penalty 0.001.
Simulation uses 1,000 incidents, eight candidates, four channels and seed
202611251. The full workflow also runs fault-type holdout, augmentation,
architecture controls and fixed-ranker selector-label-budget experiments.
Machine-readable protocols and reference summaries are in `data.zip`.

## Interpretation and rights

The legacy SS/TT context array is integer-valued: observed workload means are
truncated before ranking. This behavior is preserved to reproduce the paper's
numbers and covered by a regression test. Changing it to float requires new
experiments. PAS versus maximum-probability confidence intervals include zero
on all three public systems; the artifact does not establish superiority there.
The study is not a deployed NWDAF or autonomous-remediation evaluation.

RCAEval attribution: Luan Pham et al., *RCAEval: A Benchmark for Root Cause
Analysis of Microservice Systems with Telemetry Data*, WWW Companion 2025,
https://doi.org/10.1145/3701716.3715290. Obtain data under the publisher's terms;
raw archives and feature caches are excluded. No license has been selected for
the original code; public availability alone does not grant reuse rights.
OpenAI ChatGPT/Codex assisted code and research preparation; the authors retain
responsibility. No independent replication or artifact badge is claimed.
