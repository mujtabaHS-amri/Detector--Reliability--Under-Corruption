# A6 Operational Demonstration and Code Package

**Project:** Detector Reliability under Corruption
**Team:** Spiders
**Members:** Mujtaba Ali Abd Ali and Mohammed Hayder Hadi
**Course:** Sinor Project
**Prepared:** 3 December 2026

## Submission links

- **GitHub repository:** https://github.com/mujtabaHS-amri/Detector--Reliability--Under-Corruption
- **Source package:** `Detector--Reliability--Under-Corruption_A6_Source.zip` (the accompanying ZIP)
- **Current GitHub CI:** [successful run #12](https://github.com/mujtabaHS-amri/Detector--Reliability--Under-Corruption/actions/runs/46998904272) for Python 3.10 and 3.12. The run predates the development dependency update that enables all corruption-parity tests; a follow-up CI run is pending.

## What this release contains

The submitted code and results correspond to the v1.0 research baseline. The pipeline uses torchvision Faster R-CNN ResNet-50-FPN v2 with COCO weights, a fixed COCO val2017 subset, synthetic image corruptions, detection matching and metrics, image-level bootstrap intervals, and a clean-data temperature-scaling comparison. The committed result files include summary and reliability tables, calibration values, run metadata, the image split manifest, and figures.

The design document describes the pipeline and its data contracts. The README gives installation and run commands. The user guide explains the workflow, output files, data handling, and limitations. The source ZIP excludes Git internals, downloaded COCO images, and detection caches; it includes the source, tests, configuration, committed result artifacts, README, and A6 documents.

A full first run is not a 20-minute demo: the repository records 39.1 minutes on a fresh Colab T4. Prepare the permitted dataset and cache in advance, show the committed split/configuration and result artifacts during the timed scenario, and describe exactly which parts were run live.

## Requirements carried forward from A2

The project proposal remains the acceptance reference. The sprint reports and supplied source archive describe the temperature-scaling baseline; they do not show the additional methods below as implemented.

| A2 requirement | Priority | Evidence-based status in the supplied project |
|---|---|---|
| FR1: Fit global Platt scaling on clean calibration data. | Must | Not implemented in v1.0. The proposal and sprint reports defer it to a later version, pending scope approval. |
| FR2: Fit isotonic regression or histogram calibration. | Must | Not implemented in v1.0. |
| FR3: Identify image conditions from image-quality features and meet the proposed held-out accuracy target. | Must | Not implemented or evidenced in the supplied source/results. |
| FR4: Select condition-specific calibration and compare it with global calibration. | Must | Not implemented in v1.0. |
| FR5: Produce an image-only false-negative alert score and evaluate its recall relationship. | Should | Not implemented or evidenced in the supplied source/results. |
| FR6: Report mAP and D-ECE with image-bootstrap confidence intervals for every method and condition. | Must | Partially evidenced: the baseline results provide metrics and intervals for the implemented temperature-scaling workflow. The proposal's all-method comparison is absent because FR1-FR4 are not implemented. |
| FR7: Prototype a sliding-window calibration monitor. | Could | Not implemented or evidenced in the supplied source/results. |
| FR8: Preserve detection ordering and keep mAP change within the stated tolerance. | Must | Implemented for the temperature-scaling baseline; the source includes tests and the decision log records the monotonic-score rationale. Re-run tests for current release evidence. Other calibrators are not available to verify. |

### Non-functional requirement evidence

- **NFR1, repeatability:** The README and decision log record two independent v1.0 runs with byte-identical summary, reliability, and calibration files. A fresh A6 rerun remains to be recorded.
- **NFR2, statistical soundness:** Result tables include confidence intervals and evidence-sufficiency notes. Keep claims within the populations and limits stated in the README.
- **NFR3, efficiency:** The proposed under-5-ms-per-image condition-processing target is not measured for a condition recognizer because that module is not implemented.
- **NFR4, quality:** The decision log records 102 passing tests at a prior milestone. Current tests and overall coverage were not rerun for this package.
- **NFR5, configurability:** YAML configuration and validation tests are present in the source. Re-run CI to record current results.
- **NFR6, documentation:** README, decision log, design material, sprint reports, and this A6 guide are present. Keep the feature scope and evidence status synchronized.

## Build, test, and run

Use a clean checkout with the Python version supported by the project CI (3.10 or 3.12):

```powershell
git clone https://github.com/mujtabaHS-amri/Detector--Reliability--Under-Corruption.git
cd Detector--Reliability--Under-Corruption
python -m pip install -e ".[dev]"
pytest --cov=detrel --cov-report=term-missing
python scripts/run_all.py
detrel plots
```

The full evaluation downloads the permitted COCO annotations and selected images on first run. Do not include those images or private caches in a public source package. The test and coverage command is designed for CPU use. A fresh Windows/Python 3.12.14 run on 3 December 2026 passed 226 tests with 0 failures and 0 skips, with 96% overall coverage. Ruff lint and format checks passed. See `A6_TEST_EVIDENCE.md` for the commands and the limitation that the GitHub CI run predates the parity-test dependency update.

## A6 evidence and demonstration

The package includes:

- `A6_DEMO_PLAN.md`: the 20-minute scenario, preparation list, and individual Q&A prompts.
- `A6_TEST_EVIDENCE.md`: historical evidence and a clearly marked record for a fresh run.
- `A6_REQUIREMENT_TRACEABILITY.csv`: a compact acceptance checklist.
- `USER_GUIDE.md`: installation, run, output, and limitation guidance.

The demo should show the scope, setup/test evidence, split/config checks, result tables and figures, and the temperature-scaling behavior. Explain the 39.1-minute full-run reference and distinguish cached or committed evidence from operations performed live. Reserve the following 10-15 minutes for questions about each member's own implementation, algorithm choices, data structures, complexity, and tests.

### Individual contribution evidence

The charter assigns Mujtaba Ali Abd Ali coordination/documentation responsibilities and Mohammed Hayder Hadi developer/analysis responsibilities. Those role descriptions are not proof of individual code authorship. The supplied source ZIP and sprint documents do not provide verified per-member commit, pull-request, or task-board links. Each member must add their own accurate contribution summary and evidence links before the individual PLO 6 assessment.

## Release checklist still requiring team action

1. Re-run GitHub Actions after the development dependency update and add the successful matrix run link.
2. Confirm the instructor's access to the public repository.
3. Create and publish a `v1.0` release only after confirming the intended release commit and resolving the A2 Must requirement scope.
4. Confirm with the instructor whether A2's unimplemented Must requirements were formally descoped or must be completed. Do not describe them as passed.
5. Rehearse and deliver the live demonstration; add each member's real contribution links and prepare for individual questions.

This package documents the available work and identifies the evidence gaps. The local automated test and lint results are current as recorded above; the full COCO pipeline was not rerun for this verification, the live demonstration has not been delivered, and a published release tag does not exist.
