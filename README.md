# DART-PIVOT

Reproducibility materials for *DART-PIVOT: Decision-Preserving Auditing of Wearable Activity Recognition via Shared Relational Certification*.

DART-PIVOT checks whether the outputs of optional activity-recognition models could change a prescribed audit decision. When every feasible outcome leads to the same decision, the controller can skip the remaining calls. A shared evaluator reuses tree computations across those outcomes. The experiments compare audit decisions, budget trajectories, optional calls and execution costs against a full-query reference.

## Download v1.0.0

The [versioned release](https://github.com/HFW-hk/DART-PIVOT/releases/tag/v1.0.0) contains the [complete reproducibility ZIP](https://github.com/HFW-hk/DART-PIVOT/releases/download/v1.0.0/DART_PIVOT_Reproducibility_Final.zip) and its [SHA-256 checksum](https://github.com/HFW-hk/DART-PIVOT/releases/download/v1.0.0/DART_PIVOT_Reproducibility_Final.zip.sha256). Download both assets into the same directory. The GitHub-generated source archives contain the repository README only.

## Run the checks

Use Python 3.13.5 and the eight package versions in `requirements.txt`. On Linux, run the following commands. On macOS, substitute `shasum -a 256 -c` for `sha256sum -c`. Choose a fresh output directory for each invocation.

```bash
sha256sum -c DART_PIVOT_Reproducibility_Final.zip.sha256
unzip DART_PIVOT_Reproducibility_Final.zip
cd DART_PIVOT_Reproducibility_Final
sha256sum -c SHA256SUMS.txt
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python code/reproduce.py --stage archive --out audit_run
```

The archive stage verifies E1–E3, recomputes participant-level and pooled results, and recovers the reported timing statistics from 210 native measurements and six archived gem5 runs. The eight check outcomes appear in `audit_run/run_receipt.json`. Table S10a can also be recomputed independently.

```bash
python code/audit_enrichment.py --archive archives/E1.zip --out enrichment_run
```

To execute the frozen E1 models and rebuild the E2 workload, use Linux x86-64 with Clang, LLVM lld and the C development headers. The recorded native replay used Clang 17.0.0.

```bash
python code/reproduce.py --stage deterministic --out replay_run
```

This stage adds controller, model-output and compiled-workload checks. The reported runtime estimates come from the archived measurements. Instructions for new timing experiments and ARM simulations are in the ZIP's README. The frozen replay requires no separate raw-data download. Full reconstruction of the original DSA preprocessing and of the PAAWS and OPPORTUNITY development workflows is outside its scope.

## Data and model rights

[MHEALTH](https://doi.org/10.24432/C5TW22), [OPPORTUNITY](https://doi.org/10.24432/C5M027) and [Daily and Sports Activities](https://doi.org/10.24432/C5C59F) are distributed by UCI under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The appendix identifies each source and the transformations applied. The [PAAWS terms](https://www.paawsstudy.org/data.html) permit publication of derived models with attribution and direct users to the official repository for raw recordings. The appendix includes a PAAWS-derived risk model and contains no raw PAAWS recordings.

The rights holders have authorized public download of the complete appendix from this release. The authors have not designated a general open-source or reuse license for their code, weights or figures. See `DATA_AND_MODEL_RIGHTS.md` inside the ZIP for artifact-level provenance, attribution and source terms.
