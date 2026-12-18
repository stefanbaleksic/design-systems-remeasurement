# Re-measurement protocol

Status: version 1. Committed before the T2 measurement.

## 1. Purpose

This protocol fixes the rules for repeated measurement of five datasets. It is written before T2 is collected.
It has two aims:

1. To measure how stable the recorded values are between measurement dates.
2. To fix one analysis (section 8) before its result is known.

This protocol does not support claims about trends. Three measurements in two months are not a trend.

## 2. Datasets and first measurement (T1)

| Dataset | T1 version | T1 source date | Repository commit on 2026-12-17 |
|---|---|---|---|
| Design Systems Dataset | v33 | 2026-11-14 | `280ea01` (main), `7c16e08` (stats-v33) |
| Open Icon Sets Dataset | v3.0.0 | 2026-11-16 | `ad7a0e0` |
| Design Systems Documentation Dataset | v1.0.0 | 2026-11-17 | `7301238` |
| Design System Artefacts Dataset | v1.0.0 | 2026-11-18 | `eab93b8` |
| Design System Open Fonts Dataset | v1.0.0 | 2026-11-18 | `9941f27` |

T1 is the published version of each dataset. T1 values are not changed by this protocol.

## 3. Schedule

| Measurement | Planned date | Actual date |
|---|---|---|
| T1 | November 2026 | see section 2 |
| T2 | 2026-12-17 | 2026-12-17: Artefacts, Documentation, Open Fonts. Design Systems Dataset: data collected on 2026-12-17, build not complete (see `T2_RUN_LOG.md`). Open Icon Sets: 2026-12-18 (repeat run after HTTP 429, see `T2_RUN_LOG.md` 5.1). |
| T3 | not later than 2027-01-12 | `[FILL after the run]` |

After T3, the measurement continues once each month. A separate note will record that series.

## 4. Units

1. Each measurement uses the unit list of T1. Do not add units. Do not remove units.
2. Record a new system in a separate file. Do not include it in the analyses of this protocol.
3. Do not delete a row. If a value can no longer be confirmed, record `not_checked`. Do not record `no`.

Rule 3 is the rule in `REFRESH.md` of the Design Systems Dataset. It applies to all five datasets.

## 5. Frozen pipeline

1. Use the scripts at the commits in section 2.
2. Change only the measurement date and the version number. For the Design Systems Dataset, follow `REFRESH.md`.
3. If a script must change, record the change in `DEVIATIONS.md` before the run. Give the date, the reason and the commit.
4. If AI tools assist the collection, record the tool, the model and the version for each measurement.
5. Record the SHA-256 of each input file and each output file.

## 6. Definition of a change

A change is a difference in a recorded value of one unit between two measurements.

| Variable type | Counts as a change | Does not count as a change |
|---|---|---|
| Categorical (for example licence, status) | A different category | A move to or from `not_checked` |
| Presence (yes or no) | A different value | A move to or from `not_checked` |
| Count (for example files, components) | A different number | — |
| Monthly downloads | — | Any difference. Report the median of the three measurements. |
| Dates and version numbers | Reported as descriptive facts only | — |

Report moves to or from `not_checked` separately, as loss or gain of evidence.

## 7. Classification of each change

The author examines each changed value and assigns one class:

1. Real change. The source changed. Record the evidence (URL, commit or release).
2. Measurement noise. The source did not change, but the pipeline gave a different value.
3. Pipeline error. The value is wrong in one of the two measurements. Record which one.

Human coders code only the units that changed. They use the locked codebooks of T1.

## 8. Analyses fixed in advance

### 8.1 Stability of the measurement

For each variable and each pair of measurements (T1–T2, T2–T3, T1–T3):

1. Share of units with no change, with a 95% confidence interval (bootstrap, 10,000 resamples).
2. For categorical and presence variables: Cohen's kappa and Gwet's AC1, each with a 95% bootstrap interval.
3. For counts: median absolute difference and Spearman correlation.
4. Number of changes in each class of section 7.

### 8.2 Accessibility: public page and repository checks

Question: Do design systems with a public accessibility page have accessibility checks in their repository more often than other systems?

Units: repositories in the Artefacts Dataset with `measured = yes` at that measurement.

Variable S (public accessibility page), from the field `accessibility` of the Documentation Dataset.
Two human coders code each value with a codebook that is locked before coding.
The coders code all 297 rows of the Documentation Dataset. Agreement is reported for all 297 rows and for the units of the analysis.

| Code | Meaning |
|---|---|
| A1 | Formal accessibility statement that is specific to the design system |
| A2 | Accessibility guidance page that is specific to the design system |
| A3 | Page of the organisation as a whole, not specific to the design system |
| A4 | Claim in text, with no page |
| A0 | Not stated |

Primary definition: S = yes for A1 or A2.

Variable C (accessibility checks), from the Artefacts Dataset.
Primary definition: C = yes if `a11y_check_files` is 1 or more.

Primary analysis:

1. A 2 × 2 table of S and C.
2. Fisher's exact test, two-sided, alpha = 0.05.
3. Odds ratio and risk difference, each with a 95% confidence interval.

Sensitivity analyses, reported without claims of significance:

1. Strict S: A1 only.
2. Broad S: A1 to A4.
3. Alternative C: `a11y_dependencies` is not `none detected`.

Role of each measurement:

- T1 is exploratory.
- T2 and T3 show whether the T1 result is stable. They are not independent samples. They do not show that the result holds for other design systems.
- Report the estimates of all three measurements, in one table.

### 8.3 Secondary analysis: association adjusted for system type

1. Fit a logistic regression. The outcome is C (primary definition).
2. The predictors are S (primary definition) and system type.
3. System type is the field `type` of the Artefacts Dataset. It has three categories: `DS`, `UI biblioteka`, `DS (vlada/javni sektor)`.
4. Report the adjusted odds ratio of S with a 95% confidence interval.
5. If the model has separation, use Firth's penalised likelihood.
6. Report the 2 × 2 table of S and C for each system type. Do not test these tables.

### 8.4 Secondary analysis: predictive value of the public page

Question: Does S improve the prediction of C when the other engineering practices of the repository are known?

Base predictors, all from the Artefacts Dataset:

| Predictor | Coding |
|---|---|
| System type (`type`) | Three categories |
| Storybook (`storybook`) | yes or no |
| Visual regression tool (`visual_regression`) | any tool, or `none detected` |
| CODEOWNERS file (`codeowners`) | yes or no |
| RFC or ADR records (`rfc_or_adr`) | yes or no |
| Token format (`token_format`) | any format, or `none detected` |

Fields that are not predictors:

- `a11y_dependencies`, because it is the alternative definition of C.
- `code_connect_files`, because only 9 of 213 repositories have a value above 0.

Models:

1. Logistic regression with an L2 penalty. Penalty strength: 0.01, 0.1, 1 or 10.
2. Random forest with 500 trees. Minimum leaf size: 1, 3 or 5.

Validation:

1. Use nested cross-validation. The inner loop (5 folds) selects the hyperparameter. The outer loop (5 folds, stratified, 20 repeats, seed 42) gives the predictions.
2. Fit each model two times: with the base predictors, and with the base predictors and S.
3. For each repository, calculate the mean out-of-fold predicted probability over the 20 repeats.

Measures:

1. Area under the ROC curve (AUC). This is the primary measure.
2. Brier score. Report also the Brier score of a model that predicts the base rate for each repository.
3. Difference in AUC between the model with S and the model without S.
4. A 95% confidence interval for each measure (bootstrap of repositories, 2,000 resamples). This interval does not include the variation from model fitting.
5. Permutation importance of each predictor on the outer test folds: mean and range over the repeats.

Decision rule: S adds predictive value if the 95% confidence interval of the AUC difference does not include 0.

Report the results of the two models, also if the simple model is as good as the complex model.
Record the software versions.
Do this analysis at T1, T2 and T3. Report the three results in one table.

### 8.5 Smallest detectable effect

1. Do this step after the coding of S at T1 and before the 2 × 2 table is computed.
2. Use only the marginal counts of S and C.
3. Find the smallest odds ratio that Fisher's exact test detects with 80% power at alpha = 0.05 (simulation, 10,000 draws, seed 42).
4. Report this value in the paper.

### 8.6 Validity check of variable C

1. Select 30 repositories at random from the repositories with `measured = yes` (seed 42).
2. The author examines each repository manually and decides if it has accessibility checks.
3. The author does this without the value of `a11y_check_files`.
4. Report the agreement between the manual decision and the script: raw agreement, Cohen's kappa and Gwet's AC1.
5. Do this step before the 2 × 2 table is computed.

## 9. What was known when this protocol was written

1. The marginal counts of `accessibility`, `a11y_check_files` and `a11y_dependencies` at T1 were known. They are published in the master thesis.
2. The 2 × 2 table of section 8.2 was not computed during the drafting of this protocol.
3. The marginal counts of the base predictors of section 8.4 at T1 were examined on 2026-12-17. No table of a predictor against C or against S was computed.
4. Author's statement: I did not compute the 2 × 2 table of S and C, or any table of a predictor against S or C, before this commit. I saw only the marginal counts listed in items 1 and 3.

## 10. Deviations

Record each deviation from this protocol in `DEVIATIONS.md`, with the date and the reason. Report all deviations in each paper that uses these measurements.

## 11. Limits

- The sample is a convenience sample. Results describe the listed systems only.
- The three measurements are repeated observations of the same units. Do not pool them as one larger sample.
- Design systems change slowly. Expect few real changes in two months.

## 12. Versions and time stamp

1. Commit this file before the T2 run. Tag the commit `protocol-v1`.
2. Publish each measurement as a new version of each dataset, with its own DOI.
3. Publish the tag `protocol-v1` as a GitHub release that Zenodo archives, before the T2 run. The Zenodo record gives a public time stamp and a DOI.

## 13. Use of AI tools

An AI assistant (Claude) drafted this protocol. The author reviewed it and is responsible for its content.
