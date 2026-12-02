# A6 Live Demonstration Plan

## Release scope

Demonstrate the implemented v1.0 baseline: fixed COCO subset, deterministic corruptions, Faster R-CNN evaluation, mAP and D-ECE with image-level bootstrap intervals, and clean-data temperature scaling. A2 marks FR1-FR4 and FR6 as Must; the supplied project archive does not evidence FR1-FR4 or the full all-method scope of FR6. FR5 is Should and FR7 is Could; neither is implemented in the supplied baseline. Confirm with the instructor whether the baseline-only scope was approved before describing the release as complete.

Repository: https://github.com/mujtabaHS-amri/Detector--Reliability--Under-Corruption

## Before the session

- Use a clean checkout and record commit hash, Python version, package installation, test/coverage output, and CI run URL if available.
- Run the full pipeline in advance: its recorded fresh Colab T4 runtime is 39.1 minutes. Confirm that the cache corresponds to the exact config and split.
- Keep the images and model cache local/private; only share permitted COCO IDs and aggregate numeric results.
- Prepare the results CSV and figures as fallback evidence. A fallback is not a substitute for a live run.
- Agree who will demonstrate each component. Each member should explain only their own contribution and prepare to answer individual questions. The supplied archive does not establish per-member code authorship; each member should add accurate commit/PR links from the live repository and correct the contribution summary.

## 20-minute scenario

| Time | Scenario | Evidence / action |
|---|---|---|
| 0–2 min | State the problem and scope | Explain confident errors versus silent misses; identify v1.0 baseline and research-only limits. |
| 2–5 min | Build and test | Show the clean checkout and installation/test commands. Use current passing output if available. If only the historical result can be shown, label it historical; the fresh test and coverage run is pending. |
| 5–10 min | Run the agreed acceptance scenario | On a prepared cache, run the reproducibility/evaluation command and show the fixed split and config verification. Do not claim the full first-run finishes in the demo window. |
| 10–15 min | Inspect outputs | Show noise-5 and blur-5 confident errors, fog/brightness silent misses, bootstrap intervals, and the temperature-scaling comparison from the result files. |
| 15–18 min | Trace design to code and tests | Map data, corruption, matching, metrics, calibration, and plots to the requirements/evidence table and relevant tests. |
| 18–20 min | State limitations and hand off to questions | Clarify synthetic corruptions, COCO domain gap, one-model scope, D-ECE's blind spot for false negatives, and proposed features not in v1.0. |

## Technical question preparation

Each member should prepare their own explanation of: the algorithm they implemented; the data structures and complexity of the hot path; how tests cover edge cases; why a design choice was made; what they personally contributed; and one limitation they would address next. Use the source, tests, commit history, and decision log as evidence. Do not memorize claims about work you did not perform.

## Acceptance scenario checklist

- A clean checkout installs from the README.
- Automated tests run on CPU without data or model downloads.
- The committed split is checked before evaluation.
- Repeated corruption outputs are deterministic for fixed inputs and seeds.
- Results and confidence intervals are written to documented outputs.
- Re-running the same setup reuses valid cache and reproduces the summary.
- Plots can be regenerated from committed result tables.
- The presenter distinguishes implemented baseline requirements from future proposal requirements.

## Individual contribution record

| Member | Components personally implemented | Evidence links (commits/PRs) |
|---|---|---|
| Mujtaba Ali Abd Ali | Complete with the member; do not infer from the charter role. | Add commit/PR links. |
| Mohammed Hayder Hadi | Complete with the member; do not infer from the charter role. | Add commit/PR links. |
