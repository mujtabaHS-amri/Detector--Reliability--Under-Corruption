# A6 Test Evidence and Requirement Traceability

## Fresh verification record — 2026-12-03

A clean local development install completed in the project virtual environment on Windows with Python 3.12.14. The test dependencies include `imagecorruptions==1.1.2`, so the optional corruption-parity tests ran instead of being skipped.

| Check | Result |
|---|---|
| Install | `python -m pip install -e ".[dev]"` — completed successfully |
| Test and coverage command | `python -m pytest --cov=detrel --cov-report=term-missing` |
| Test result | 226 passed, 0 failed, 0 skipped (53.80 seconds) |
| Overall line coverage | 96% |
| Lint | `ruff check .` — passed |
| Formatting | `ruff format --check .` — passed; 32 files already formatted |
| Local runtime | Windows, Python 3.12.14 |

GitHub Actions run #14 for commit `fab7591076104ec5794b4ca1dbc5e0aff3433471` passed on Python 3.10 and 3.12 after adding `imagecorruptions` to development dependencies: [view run](https://github.com/mujtabaHS-amri/Detector--Reliability--Under-Corruption/actions/runs/47004477750). The workflow completed installation, Ruff lint, Ruff formatting, and pytest coverage checks in both matrix jobs (about 1m 17s total). The local run recorded the exact test count and coverage below; GitHub Actions confirms both jobs succeeded.

## Requirement-to-evidence table

| ID | v1.0 acceptance item | Result | Evidence |
|---|---|---|---|
| A6-01 | Install the package from a clean checkout using the README command. | Development install completed locally; repeat once from an independent clean machine if required by the assessor. | README.md; pyproject.toml |
| A6-02 | Run unit tests and collect coverage on CPU without dataset/model downloads. | 226 passed, 0 failed, 0 skipped; 96% overall coverage locally. | tests/; CI workflow; this report |
| A6-03 | Verify deterministic image split and fail if the manifest changes. | Implemented and included in the run pipeline; demonstrate fresh verification. | results/split.json; tests/test_data.py; scripts/run_all.py |
| A6-04 | Apply deterministic camera corruptions to the fixed evaluation set. | Implemented; parity checks are included in the development test dependencies. | src/detrel/corruptions.py; tests/test_corruptions.py |
| A6-05 | Evaluate detector outputs using the project matching and metrics protocol. | Implemented in the baseline and covered by tests. | src/detrel/matching.py; src/detrel/metrics.py; tests/ |
| A6-06 | Report accuracy, D-ECE, and image-level bootstrap intervals by condition. | Implemented in committed baseline results. | results/summary.csv; results/reliability.csv; tests/test_evaluate.py |
| A6-07 | Fit and evaluate clean-data temperature scaling; verify ranking/mAP behavior. | Implemented in the baseline and covered by tests. | src/detrel/calibration.py; results/calibration.json; tests/test_calibration.py |
| A6-08 | Reproduce summary and calibration files from two independent full runs. | Repository records historical byte-identical runs; not repeated as part of this local test-only run. | README.md; results/run_info.json; docs/DECISIONS.md |
| A6-09 | Regenerate figures from committed result tables. | Implemented and covered by tests. | src/detrel/plots.py; tests/test_plots.py; results/figures/ |
| FR1 (Must) | Fit global Platt scaling on clean calibration data. | Not implemented in the supplied v1.0 source; proposal/sprint reports defer it pending scope approval. | A2 requirements; README.md Next steps; A4 sprint reports |
| FR2 (Must) | Fit isotonic regression or histogram calibration. | Not implemented in the supplied v1.0 source. | A2 requirements; README.md Next steps; A4 sprint reports |
| FR3 (Must) | Recognize six image conditions from image-quality features and meet the proposed held-out accuracy target. | Not implemented or evidenced in the supplied source/results. | A2 requirements; source/results inventory; A4 sprint reports |
| FR4 (Must) | Select condition-specific calibration and compare it with global calibration. | Not implemented in the supplied v1.0 source. | A2 requirements; README.md Next steps; A4 sprint reports |
| FR5 (Should) | Produce an image-only false-negative alert score and evaluate its recall relationship. | Not implemented or evidenced in the supplied source/results. | A2 requirements; A4 sprint reports |
| FR6 (Must) | Report mAP and D-ECE with 95% image-level bootstrap CIs for all methods and conditions. | Partially evidenced: baseline results cover temperature scaling; the proposed method comparison is absent. | results/summary.csv; results/reliability.csv; A2 requirements |
| FR7 (Could) | Prototype a sliding-window calibration monitor. | Not implemented or evidenced in the supplied source/results. | A2 requirements; A4 sprint reports |
| FR8 (Must) | Preserve detector ranking and keep the mAP change within tolerance. | Supported for temperature scaling by implementation and tests; other calibrators cannot be assessed because they are absent. | src/detrel/calibration.py; tests/test_calibration.py; docs/DECISIONS.md |

## Test inventory and release status

The test suite covers calibration, CLI, configuration, corruptions, data loading, evaluation, matching, metrics, model behavior, and plots. The current passing local result is a code and test verification; it does not include a fresh full COCO inference run, the live demonstration, or proof of individual contributions.

No `v1.0` release tag has been published. FR1–FR4 are A2 Must requirements that are not implemented/evidenced in the supplied source. Confirm with the instructor whether those requirements were formally descoped or must be completed before creating a release tag. Do not present them as passed.
