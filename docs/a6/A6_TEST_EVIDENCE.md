# A6 Test Evidence and Requirement Traceability

## Evidence status

This report separates repository-recorded results from a fresh A6 run. On 2026-12-03, installing the declared development dependencies failed because this environment could not resolve pypi.org. The GitHub remote check also failed because github.com did not resolve. Therefore no fresh pytest/coverage run, current overall coverage percentage, or live tag check is claimed here.

The supplied sprint reports and the decision log (docs/DECISIONS.md, Step 2 verification) record 102 tests passing and 100% line coverage for the vendored corruption module and src/detrel/corruptions.py at an earlier development milestone. This is historical evidence only; it does not provide an overall project coverage percentage. The CI workflow is configured for Python 3.10 and 3.12 and runs Ruff lint, Ruff format check, and pytest-cov. Attach a fresh CI run before presenting results as current.

## Fresh run record (complete before submission)

| Field | Value to record |
|---|---|
| Commit / release tag | [record exact commit and published v1.0 tag] |
| Python version and OS | [record] |
| Install command and result | [record] |
| Test command | pytest --cov=detrel --cov-report=term-missing |
| Passed / failed / skipped | [paste exact totals] |
| Overall line coverage | [paste measured percentage] |
| CI run URL and matrix | [paste successful run for Python 3.10 and 3.12] |
| Full pipeline runtime | Recorded reference: 39.1 minutes on a fresh Colab T4; confirm current run in results/run_info.json. |

## Requirement-to-evidence table

| ID | v1.0 acceptance item | Result | Evidence |
|---|---|---|---|
| A6-01 | Install the package from a clean checkout using the README command. | Documented; clean install not re-run in this environment. | README.md; pyproject.toml |
| A6-02 | Run unit tests and collect coverage on CPU without dataset/model downloads. | Historical result recorded: 102 tests passed; fresh run and overall coverage pending. | tests/; docs/DECISIONS.md; .github/workflows/ci.yml |
| A6-03 | Verify deterministic image split and fail if the manifest changes. | Implemented and included in the run pipeline; demonstrate fresh verification. | results/split.json; tests/test_data.py; scripts/run_all.py |
| A6-04 | Apply deterministic camera corruptions to the fixed evaluation set. | Implemented; historical parity tests recorded for vendored implementation. | src/detrel/corruptions.py; tests/test_corruptions.py; docs/DECISIONS.md |
| A6-05 | Evaluate detector outputs using the project matching and metrics protocol. | Implemented in the baseline; run test suite and show result files. | src/detrel/matching.py; src/detrel/metrics.py; tests/test_matching.py; tests/test_metrics.py |
| A6-06 | Report accuracy, D-ECE, and image-level bootstrap intervals by condition. | Implemented in the committed baseline results. | results/summary.csv; results/reliability.csv; tests/test_evaluate.py |
| A6-07 | Fit and evaluate clean-data temperature scaling; verify ranking/mAP behavior. | Implemented in v1.0 baseline; show recorded results and tests. | src/detrel/calibration.py; results/calibration.json; tests/test_calibration.py |
| A6-08 | Reproduce the summary and calibration files from two independent full runs. | Repository README records byte-identical outputs historically; fresh A6 run should reconfirm. | README.md; results/run_info.json; docs/DECISIONS.md |
| A6-09 | Regenerate figures from committed result tables. | Implemented; demonstrate with the plots command. | src/detrel/plots.py; tests/test_plots.py; results/figures/ |
| FR1 (Must) | Fit global Platt scaling on clean calibration data. | Not implemented in the supplied v1.0 source; proposal/sprint reports defer it pending scope approval. | A2 requirements; README.md Next steps; A4 sprint reports |
| FR2 (Must) | Fit isotonic regression or histogram calibration. | Not implemented in the supplied v1.0 source. | A2 requirements; README.md Next steps; A4 sprint reports |
| FR3 (Must) | Recognize six image conditions from image-quality features and meet the proposed held-out accuracy target. | Not implemented or evidenced in the supplied source/results. | A2 requirements; tests/source inventory; A4 sprint reports |
| FR4 (Must) | Select condition-specific calibration and compare it with global calibration. | Not implemented in the supplied v1.0 source. | A2 requirements; README.md Next steps; A4 sprint reports |
| FR5 (Should) | Produce an image-only false-negative alert score and evaluate its recall relationship. | Not implemented or evidenced in the supplied source/results. | A2 requirements; A4 sprint reports |
| FR6 (Must) | Report mAP and D-ECE with 95% image-level bootstrap CIs for all methods and conditions. | Partially evidenced: baseline results cover the implemented temperature-scaling method; the proposed method comparison is absent. | results/summary.csv; results/reliability.csv; A2 requirements |
| FR7 (Could) | Prototype a sliding-window calibration monitor. | Not implemented or evidenced in the supplied source/results. | A2 requirements; A4 sprint reports |
| FR8 (Must) | Preserve detector ranking and keep the mAP change within tolerance. | Supported for the temperature-scaling baseline by implementation and historical tests; other calibrators cannot be assessed because they are absent. Fresh tests pending. | src/detrel/calibration.py; tests/test_calibration.py; docs/DECISIONS.md |

## Test inventory

The source repository includes test modules for calibration, CLI, configuration, corruptions, data loading, evaluation, matching, metrics, model behavior, and plots. The test command in CI is pytest --cov=detrel --cov-report=term-missing. Record exact fresh-run outcomes rather than copying historical totals into a current-run claim.


Local syntax check: Python source compilation for src/, tests/, and scripts/ completed without syntax errors on 2026-12-03. This check does not verify runtime behavior and does not replace pytest or coverage.
