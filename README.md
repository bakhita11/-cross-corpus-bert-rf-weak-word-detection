[README.md](https://github.com/user-attachments/files/35847416/README.md)
# Cross-Corpus Generalization and Robustness of Hybrid BERT–Random Forest Models for Weak-Word Detection in Software Requirements

**Research companion repository — evidence preserved, reproducibility limitations explicitly documented.**

> **Release status: evidence-audited companion package, not a reproduction of the original model experiments.** The included tables are reported reference values, not recomputed predictions. The original archive file hashes are preserved in `docs/SOURCE_ARCHIVE_MANIFEST.json`; `SHA256_MANIFEST.json` documents this cleaned release.

This package is aligned to the uploaded 18-page manuscript. The experimental design trains four classifiers on QuRE and evaluates their **frozen** predictions on all 2,203 PURE candidate records without target-domain training or threshold tuning. The unit of analysis is a `(requirement, weak_word)` pair; `defect` is the positive label (1) and `ok` is the acceptable label (0).

## Contents

| Location | Contents | Status |
|---|---|---|
| `data/QuRE.csv` | 2,146 source candidate records | Supplied original file |
| `data/PURE_full_clean.csv` | 2,203 external candidate records | Supplied original file |
| `scripts/audit_data.py` | Dataset and label-conflict checks | Executable, validated |
| `scripts/check_reference_metrics.py` | Checks published PURE metrics against confusion matrices | Executable, validated |
| `reference/*.csv` | Paper Tables III–VII, transcribed numerical results | Published reference values, **not generated predictions** |
| `reference/data_audit.json` | Recomputed corpus and conflict totals | Independently recomputed from supplied CSVs |
| `exploratory/` | Supplied prototype training, alignment, and adapter scripts | **Not verified original experiment** |
| `docs/paper.pdf` | Supplied manuscript | Manuscript copy |

## Four paper configurations

- **M1:** fine-tuned `bert-base-cased` sequence-pair classifier, 3 epochs, maximum 128 tokens, `only_first` truncation.
- **M2:** Random Forest on 768-dimensional BERT `[CLS]` representations.
- **M3:** Random Forest on 29 engineered linguistic features.
- **M4:** Random Forest on concatenated 768 + 29 = 797 features.

Random Forest configurations: 200 trees, class-balanced weights, random seed 42. QuRE paper split: 1,824 training and 322 validation candidate records, grouped by normalized requirement. **The exact split indices are not present in the supplied files.**

## Verify supplied evidence

```bash
pip install pandas scikit-learn
python scripts/audit_data.py
python scripts/check_reference_metrics.py
```

These commands verify corpus dimensions, normalized-pair contradictions, and internal consistency of the paper's external confusion matrices. **They do not regenerate model predictions or the bootstrap estimates.** The metrics check validates only arithmetic consistency between reported confusion counts and rounded performance values, not the provenance of those counts. The paper's 5,000-replicate bootstrap confidence intervals are transcribed in `reference/bootstrap.csv`.

## Reproducibility status — important before publication

The supplied source files **do not include** the original 1,824/322 row-level split assignment, four fitted model checkpoints, frozen PURE prediction rows for M1–M4, original saved 5,000 bootstrap resamples, an exact original 29-feature implementation verified against the reported experiment, or a pinned original software environment. Consequently, this package **does not yet substantiate the manuscript's claim that the complete original training and evaluation pipeline is provided**. The files in `exploratory/` are explicitly marked as reimplementations/adapters and should not be passed off as original provenance.

To make the repository fully match the Data Availability statement, add the authentic original artifacts and their SHA-256 manifest, document exact versions and commands, and verify the published results from the saved predictions. Do **not** create or substitute synthetic predictions to match aggregate confusion matrices.

## Data and distribution

The two CSVs were provided by the study author for packaging. **Confirm the QuRE and PURE licenses and redistribution permissions before making this repository public.** If redistribution is not permitted, remove `data/*.csv` from the public upload and provide official acquisition links and verified preparation instructions instead. Do not publish sensitive or restricted material.

## Scientific interpretation

The QuRE-to-PURE label mapping is operational, not proof of identical annotation policies. Requirement-group resampling is not source-document-level resampling. The paper's nine bootstrap intervals are nominal and unadjusted for multiple testing. The 86-error floor applies only to deterministic classifiers restricted to identical observable requirement–candidate pairs.


## Quick start and checks

```bash
python -m pip install -r requirements-audit.txt
python scripts/audit_data.py
python scripts/check_reference_metrics.py
python -m unittest discover -s tests -v
```

`requirements-audit.txt` covers only evidence checks. `requirements.txt` lists additional packages for exploratory scripts; it does not make the missing original experiment reproducible. The scripts require access to `data/*.csv`.

## Publishing checklist

- [ ] Confirm redistribution rights for QuRE, PURE, and the manuscript PDF. If uncertain, remove the restricted files before pushing a public repository; document official download links and permitted preprocessing instead.
- [ ] Review datasets and manuscript for sensitive or identifying material.
- [ ] Confirm authorship, paper version, and citation information.
- [ ] Add the original group-aware train/validation split, trained checkpoints, exact feature code, saved PURE predictions, and environment lockfile if authentic artifacts exist.
- [ ] Run verification scripts in a fresh environment and record versions.
- [ ] Select an explicit license only after confirming ownership and third-party rights.

## Integrity and provenance

`docs/SOURCE_ARCHIVE_MANIFEST.json` is the supplied archive's original manifest (some filenames in that manifest do not match the archive's actual names; see `docs/PROVENANCE.md`). `SHA256_MANIFEST.json` is a new checksum inventory for this cleaned package. Neither manifest proves how the original experimental results were produced.

## License

No software license has been granted by this packaging step. All rights remain with their respective owners. Do not assume the third-party datasets or manuscript are covered by a future software license.
