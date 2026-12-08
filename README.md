<p align="center">
  <img src="assets/banner.svg" alt="Predict or Defer: hybrid Random Forest + GPT framework for amblyopia treatment-outcome prediction" width="100%">
</p>

<p align="center">
  <b>Nourhan Hamze</b><br>
  Supervised by <b>Dr. Imad Elhajj</b><br>
  American University of Beirut (AUB) · American University of Beirut Medical Center (AUBMC)
</p>

---

## About this repository

This repository holds the **reviewer materials** for the revised manuscript on a hybrid
Random Forest (RF) + GPT *predict-or-defer* framework for predicting amblyopia treatment
outcome.

It contains **aggregate results and figures only**:

**Included:** summary tables (CSV), per-fold aggregates, and figures for the 255-patient revision.

**Not included:** source code, trained models, and patient-level records, identifiers or
per-patient predictions.

Every result shown in this README can be checked against the CSV files below.

### Analysis code vs interactive demo

These are two separate things, and only the second is publicly runnable:

| | Analysis pipeline (255-patient revision) | Interactive demo (Hugging Face) |
|---|---|---|
| What it is | The scripts that built the cohort and folds, fitted RF and the comparators, scored GPT, selected the gate cutoffs on inner folds, and ran the risk–coverage, bootstrap and regression analyses | A web interface that shows how the predict-or-defer framework works on one patient at a time |
| Where it is | **Not public.** It needs the restricted AUBMC records, and fitted models were not saved | <https://huggingface.co/spaces/justtwhateverrrrr/amblyopia-hybrid-agent-web> |
| Models | Refit inside each of the 5 outer folds of the 255-patient cohort | Interactive research prototype. Manuscript results were obtained separately through cross-validation on the revised 255-patient cohort. |
| Source of the results here | **Yes.** Every CSV and figure in this repository was produced by this pipeline | **No.** The demo's outputs are illustrative and are not the cross-validated results reported here |

### What reviewers can reproduce with these files

With only the files in this repository, a reviewer can:

- **Check every figure in this README** against the CSV tables, to full floating-point precision.
- **Check the fold-level consistency** of the gates: per-fold acceptance and accuracy
  (`5_reporting/gate_results_by_outer_fold.csv`), the inner-fold cutoffs chosen for each outer
  fold (`2_hybrid_gates/inner_selected_cutoffs.csv`), and the confusion matrices that include
  deferred patients.
- **Redraw the risk–coverage curves** from `3_risk_coverage/risk_coverage_points.csv`. These are
  the cumulative accepted-count, coverage and error-rate points for each method and setting.
  Reviewers can also recompute area-under-curve summaries from them.
- **Check the regression benchmark** per fold (`6_single_regressor_benchmark/per_fold_metrics.csv`),
  including the training and routing counts behind each fold.
- **Inspect the uncertainty estimates**: the paired-bootstrap intervals for accuracy and MAE
  differences, and the AURC bootstrap intervals.

These files do **not** allow a reviewer to:

- refit any model;
- re-run GPT;
- regenerate individual predictions;
- recompute bootstrap intervals from scratch, which requires patient-level outputs.

Those steps need the restricted clinical data (see *Data and code availability*).

*Note on the regression numbers.* The single-RF regressor values come from the supplementary
benchmark run (`6_single_regressor_benchmark/`). An official point-estimate run, kept
internally, used the same folds, accepted patients and routes. Its aggregate MAE and RMSE agree
with the values shown here to within 10⁻¹⁶ logMAR, which is floating-point rounding. They are
the same results, not two independent runs.

---

## Study design at a glance

| Item | Value |
|---|---|
| Cohort | 255 patients (104 improved, 151 non-improved) |
| Validation | 5-fold stratified outer cross-validation; all thresholds and cutoffs chosen on **inner folds only** |
| Feature settings | **Treatment-informed** and **baseline-only** |
| Base learner | Random Forest |
| LLM component | `gpt-4.1-mini-2025-04-14`, 5-vote majority per patient |
| GPT confidence | (majority votes + 1) / (valid votes + 2) |
| Comparators | Logistic Regression, Extra Trees, CatBoost |
| Selective-prediction analysis | Risk–coverage curves, shared-range AURC, paired bootstrap (50,000 replicates) |
| Secondary task | Final visual acuity (logMAR) regression on accepted patients |

<p align="center">
  <img src="figures/cohort_flow.png" alt="Cohort flow diagram" width="70%">
</p>

---

## Key results

### 1. Classification on all 255 patients

| Model | Treatment-informed accuracy | Baseline-only accuracy |
|---|---|---|
| Random Forest | 0.639 (balanced acc. 0.631, ROC AUC 0.705) | 0.631 (balanced acc. 0.627, ROC AUC 0.716) |
| Logistic Regression | 0.620 | 0.624 |
| Extra Trees | 0.651 | 0.671 |
| CatBoost | 0.631 | 0.608 |
| GPT alone (5-vote majority) | 0.588 (150 / 255) | 0.612 (156 / 255) |

### 2. Predict-or-defer gates

The primary gate is `rf+gpt: agreement, one trusted`. A patient is **accepted** when
RF and GPT agree and at least one of them passes its inner-fold confidence cutoff.
Every other patient is **deferred** to the clinician.

| Gate | Treatment-informed: accepted (coverage), accuracy | Baseline-only: accepted (coverage), accuracy |
|---|---|---|
| **RF + GPT, one trusted (primary)** | **135 (52.9%), 71.1%** | **142 (55.7%), 76.1%** |
| RF + GPT, agreement only (reference) | 176 (69.0%), 66.5% | 196 (76.9%), 65.8% |
| RF + LR, one trusted | 162 (63.5%), 69.8% | 166 (65.1%), 72.9% |
| RF + ET, one trusted | 161 (63.1%), 68.9% | 167 (65.5%), 69.5% |

**Matched-coverage paired bootstrap.** These are the accuracy differences between the
hybrid and each comparator at the same coverage, in percentage points, with 95% CIs.

| Setting | Hybrid − RF | Hybrid − Extra Trees |
|---|---|---|
| Treatment-informed | −2.22 [−7.14, 2.52] | −2.22 [−9.31, 4.72] |
| Baseline-only | +0.70 [−3.46, 4.86] | +4.23 [−1.64, 10.22] |

All four intervals include zero. At matched coverage, the hybrid gate is **not
significantly more accurate** than its single-model comparators.

### 3. Risk–coverage

<p align="center">
  <img src="figures/risk_coverage_both_settings.png" alt="Risk-coverage curves for both feature settings" width="95%">
</p>

| Normalized shared-range AURC (lower is better) | RF | Extra Trees | Hybrid joint confidence |
|---|---|---|---|
| Treatment-informed | 0.192 | 0.282 | 0.232 |
| Baseline-only | 0.175 | 0.269 | 0.203 |

### 4. Final-vision regression on accepted patients (logMAR)

| Method | Treatment-informed (n = 135): MAE / RMSE | Baseline-only (n = 142): MAE / RMSE |
|---|---|---|
| Single RF regressor | 0.203 / 0.288 | 0.188 / 0.252 |
| Two-branch, routed by predicted class | 0.213 / 0.336 | 0.179 / 0.261 |
| No-change baseline | 0.202 / 0.299 | 0.210 / 0.307 |

The paired bootstrap 95% intervals for every MAE difference include 0.

The two-branch method is accurate when its routing is right and much less accurate
when it is wrong:

| Setting | Correctly routed: n, MAE | Misrouted: n, MAE |
|---|---|---|
| Treatment-informed | 96, 0.134 | 39, 0.407 |
| Baseline-only | 108, 0.132 | 34, 0.330 |

---

## Repository contents

```
figures/
  cohort_flow.png / .pdf                     Patient inclusion flow
  risk_coverage_both_settings.png / .svg     Risk-coverage, both settings
  risk_coverage_treatment_informed.*         Risk-coverage, treatment-informed
  risk_coverage_baseline_only.*              Risk-coverage, baseline-only

results/
  summary_report.txt                         Plain-text summary of all analyses

  1_classification/
    rf_metrics_summary.csv                   RF metrics, both settings
    comparator_metrics.csv                   LR / Extra Trees / CatBoost
    gpt_accuracy_summary.csv                 GPT 5-vote majority accuracy
    gpt_confusion_*.csv                      GPT confusion matrices

  2_hybrid_gates/
    gate_summary.csv                         Coverage and accepted accuracy for every gate
    inner_selected_cutoffs.csv               Cutoffs chosen on inner folds, per outer fold
    matched_coverage_comparisons.csv         Hybrid vs comparators at matched coverage

  3_risk_coverage/
    risk_coverage_points.csv                 Points used to draw the curves
    aurc_shared_range.csv                    AURC over the shared coverage range
    paired_bootstrap_accuracy_differences.csv

  4_final_vision_regression/
    regression_metrics.csv
    non_improved_vs_no_change_patientwise_summary.csv   (aggregate summary)

  5_reporting/                               Additional tables requested in review
    ablation_fixed_operating_points.csv
    aurc_bootstrap_uncertainty.csv
    baseline_characteristics_accepted_vs_deferred.csv
    calibrated_baselines_inner_only.csv
    calibrator_parameters_by_fold.csv
    confusion_with_deferred_and_acceptance_by_outcome.csv
    gate_results_by_outer_fold.csv
    gate_rule_reconstruction_check.csv
    overlap_with_coverage_matched_comparators.csv

  6_single_regressor_benchmark/
    regression_metrics_three_methods.csv     Two-branch vs single RF vs no-change
    paired_bootstrap_MAE_differences.csv
    per_fold_metrics.csv
    per_fold_training_and_branch_counts.csv
```

---

## Data and code availability

The underlying clinical records come from AUBMC and cannot be shared publicly because of
patient-privacy and institutional restrictions. The analysis code is not included in this
repository, because it is tied to those records.

This repository also contains no trained models, prompts with patient content, or
patient-level outputs. Every file here is an aggregate summary at the cohort, setting,
gate or fold level. `risk_coverage_points.csv` holds only cumulative counts and rates,
with no patient identifiers.

Reviewers who need further detail can request it through the journal's editorial office.

## Interactive demo

A demonstration interface for the framework is hosted on Hugging Face Spaces:
<https://huggingface.co/spaces/justtwhateverrrrr/amblyopia-hybrid-agent-web>

The Hugging Face Space provides an interactive research demonstration of the framework.
Its outputs illustrate how the interface works. The manuscript's results were obtained
separately through cross-validation on the revised 255-patient cohort.

The demonstration is for research use only and is not intended for clinical use.

## Credits

**Nourhan Hamze**, supervised by **Dr. Imad Elhajj**.
American University of Beirut · American University of Beirut Medical Center.
