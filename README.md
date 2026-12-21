# Frequent Mental Distress and Cancer in US Adults: Doubly Robust Machine Learning on BRFSS

Code and aggregated results of the study **Frequent Mental Distress and Cancer in US Adults: Doubly Robust Machine Learning on BRFSS** (MS-2026-015).

Author: Moayad Hussain Khataibeh (ORCID 0000-0001-5796-8280; m.khataibeh@aau.edu.jo), Department of Medical Sciences, College of Applied Medical Sciences, Amman Arab University, Amman, Jordan.

## Contents
- `code/` — the analysis code that produced the results.
- `results/tables/` — the frozen result tables reported in the paper (aggregated numbers only; no individual-level records).
- `SHA256SUMS.json` — SHA-256 fingerprint of every file in this repository.

## Data
CDC Behavioral Risk Factor Surveillance System (BRFSS) public annual files. The source data are public and are not redistributed here; the code reads them from their public sources.

## How the analysis was run
PART 0 — Rerun after review (defect R-65; this part wins over PART 1 wherever they differ)

- The run of PART 1 was repeated with corrected code after review: fmd_outcome.py (SHA-256 f8b58862…, run with the outcome argument 'cancer'), Kaggle notebook review-rerun-stress, version 1, 20/12/2026, CPU; 34.6 minutes. Same data, confounders, weights, seed (20261219), K = 5 folds and trimming.
- Two corrections only. (1) The gradient boosting nuisance models now declare every coded column (integer codes 0-254: age group, sex, race and ethnicity, education, income, smoking, BMI group, activity, diabetes, insurance, marital status, employment, year and the like) as categorical, instead of reading the codes as ordered numbers. (2) Cross-fitting folds are now drawn per primary sampling unit (all respondents of one PSU in the same fold) instead of per respondent.
- The result tables in results/tables are the tables of this rerun (frozen in SHA256SUMS.json); the tables of PART 1 are kept in the earlier run (not published here) and must not be quoted.
- The estimates moved only slightly (cancer: adjusted prevalence ratio 1.321 before, 1.317 after); every number in the paper must be taken again from the current RESULT TABLES.
- Nothing in this study was registered before the analysis: the PROTOCOL LOCK is empty, so no result is confirmatory.

PART 1 — The analysis that ran (Kaggle notebook fmd-cancer-015, version 2, 19/12/2026, CPU; frozen in the project archive)

- Code: fmd_outcome.py (SHA-256 369982fd…, run with the outcome argument 'cancer'; the Kaggle copy differs only by one trailing blank line). It is the code of the heart-attack study of the same series with only the outcome variable changed. A first run was stopped after 8 minutes, before any result, to correct the interval of the sorted group effects (defect R-55).
- Data: CDC BRFSS annual files 2011 to 2015 of the public Kaggle dataset cdc/behavioral-risk-factor-surveillance-system; adults with a valid number of mentally unhealthy days (MENTHLTH 0-30, 88 = 0) and a yes/no answer on the outcome; flow by year in T0_flow. Hypertension and high cholesterol (_RFHYPE5, _RFCHOL) are asked only in odd years (2011, 2013, 2015).
- Exposure: frequent mental distress (FMD) = 14 or more of the past 30 days with mental health not good. Outcome: ever told by a health professional of any cancer other than skin cancer (CHCOCNCR). Negative-control outcome: ever told of skin cancer (CHCSCNCR).
- Confounders: age group, sex, race and ethnicity, education, household income, smoking status, BMI group, leisure-time physical activity, diabetes, health insurance, marital status, employment, survey year; a missing answer is its own category.
- Weights: _LLCPWT rescaled so that each year has equal total weight. Variance: Taylor linearisation of the influence function with strata (_STSTR within year) and primary sampling units (_PSU).
- Main estimator: augmented inverse probability weighting (AIPW, doubly robust) with 5-fold cross-fitted histogram gradient boosting for the propensity score and the outcome models; propensity scores trimmed to 0.01-0.99. Results: risk with and without FMD, adjusted prevalence difference (PD) and ratio (PR) with 95 percent intervals, E-values (T2).
- Sensitivity (T2): no trimming; trimming to 0.05-0.95; logistic regression in place of gradient boosting for the nuisance models; odd years only with hypertension and high cholesterol added (possible mediators) against the same odd years without them (reference row); the negative-control outcome; the conventional survey-weighted logistic odds ratio.
- Stability across years: AIPW by year and a Q test of homogeneity (T3).
- Heterogeneity: doubly robust pseudo-outcomes (DR-learner); best linear projection on age, sex, income, smoking, diabetes, race and BMI with cluster-robust errors by PSU (T4) and joint Wald tests per modifier with Holm adjustment (T5); sorted group average effects (GATES) by quintile of the cross-fitted predicted effect (T6) and the make-up of the top and bottom quintiles (S2); AIPW effect within each level of each pre-specified modifier (T7); propensity overlap by quantile (S1); characteristics by FMD (T1).

- NOT done: any analysis of the timing of distress relative to the cancer diagnosis (the survey is cross-sectional, so both are measured at the interview and the order cannot be known); any clinical record linkage; mediation analysis. The paper must not describe these as done, and must not word the association as an effect of distress on cancer.

Reading notes fixed before writing:
- The design is cross-sectional: the PD and PR are adjusted associations, not causal effects.
- A cancer diagnosis and its treatment commonly cause distress, so reverse causation is the leading alternative explanation and must be stated plainly.
- The negative-control outcome (skin cancer) is itself a cancer diagnosis and shares screening and health-care contact with the outcome; compare the main ratio with the negative-control ratio and say how much of the association may be shared reporting or contact with care.
- The negative-control outcome is reported as estimated; if it is not null it signals residual confounding or shared reporting tendencies, and the main PR must be read against it (for example by comparing the two ratios).
- No trimming and trimming 0.01-0.99 can give identical results when no propensity score falls outside 0.01-0.99 (S1 shows the range); say so if they are identical.
- Heterogeneity claims rest on T5 (Holm-adjusted) and T6/T7 together; modifiers with p_holm above 0.05 are reported as showing no clear difference.

## License
Code: MIT License. Result tables: CC BY 4.0.

## Citation
Please cite the article (details will be added on publication) and this repository's DOI.
