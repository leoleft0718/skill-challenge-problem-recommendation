# Data Description

## 1. Repository Directory Structure

| Path | Status | Description |
|---|---|---|
| `problems/` | Data | Contains the 35 linear-algebra problems used in the experiment (`problems/problems.json`). |
| `examples/` | Examples | Contains an anonymized example learner profile (`examples/learner_profile_example.json`) and interface screenshots. |
| `results/` | Results | Aggregated statistical outputs (`results/statistical_results.json`) and evaluation summary (`results/evaluation_summary.md`). |
| `docs/` | Documentation | Experimental procedure (`docs/experimental_procedure.md`) and data schema documentation (`docs/data_description.md`). |
| `prompts/` | Reserved | Reserved for system prompts used for learner profile generation, profile updating, and problem recommendation. |
| `src/` | Reserved | Reserved for the implementation source code of the proposed recommendation system. |

---

## 2. File Schemas

### 2.1 `problems/problems.json`

A JSON array containing the 35 linear-algebra problems administered in the study. Each problem entry is an object with the following fields:

| Field | Type | Description |
|---|---|---|
| `problem_id` | string | Unique problem identifier (e.g., `"2-7-(2)"`, `"4-Rep-2"`). |
| `knowledge_component` | string | Knowledge component or topic category (matrix operations, inverse matrices, and determinants). |
| `description_main` | string | Shared problem stem or prompt instruction (may contain LaTeX mathematical notation). |
| `description_sub` | string | Specific sub-problem prompt or matrix expression (may contain LaTeX mathematical notation). |

---

### 2.2 `examples/learner_profile_example.json`

An anonymized JSON object illustrating the structured learner profile generated from diagnostic problem responses (e.g., participant `"P01"` after 5 diagnostic problems).

| Field | Type | Description |
|---|---|---|
| `participant_id` | string | Anonymized participant label (e.g., `"P01"`). |
| `response_stats` | object | Summary statistics of the learner's diagnostic responses so far. |
| `response_stats.count` | integer | Number of diagnostic problems included in the summary. |
| `response_stats.avg_confidence` | string | Mean self-reported Confidence rating (1–6) formatted to two decimal places. |
| `response_stats.avg_challenge` | string | Mean self-reported Challenge rating (1–6) formatted to two decimal places. |
| `response_stats.avg_gap` | string | Mean GAP ($\text{Confidence} - \text{Challenge}$) formatted to two decimal places. |
| `ai_profile` | object | LLM-generated qualitative learner profile. |
| `ai_profile.confidence_patterns` | object | Problem characteristics associated with `high_confidence_features` and `low_confidence_features`. |
| `ai_profile.challenge_patterns` | object | Problem characteristics associated with `high_challenge_features` and `low_challenge_features`. |
| `ai_profile.gap_analysis` | object | Characterization of the learner's skill–challenge balance, including `overall_tendency`, `gap_zero_features`, and `gap_large_features`. |
| `ai_profile.recommendation_profile` | object | Recommendation guidance specifying `target_problem_features` and `avoid_features`. |
| `ai_profile.summary` | string | Concise narrative synthesis of the learner's profile and recommendation strategy. |

---

### 2.3 `results/statistical_results.json`

Aggregated numerical evaluation results comparing the **Proposed System** (`proposed_system`) and the **Baseline LLM** (`baseline_llm`) across $N = 300$ evaluated problems.

#### Top-Level Structure (`results`)

| Field | Type | Description |
|---|---|---|
| `results.timestamp` | string | Generation timestamp (`"YYYY-MM-DD HH:MM:SS"`). |
| `results.n_samples` | integer | Total number of evaluated problem-participant pairs (`300`). |
| `results.regression_metrics` | object | Regression metrics broken down by target (`confidence`, `challenge`, `gap`) and system (`proposed_system`, `baseline_llm`). |
| `results.classification_metrics` | object | Binary appropriateness classification metrics (`\|GAP\| <= 1`) for `proposed_system` and `baseline_llm`. |
| `results.statistical_tests` | object | Paired hypothesis test results comparing `proposed_system` against `baseline_llm`. |

#### `results.regression_metrics.<target>.<system>`

Targets: `confidence`, `challenge`, `gap`. Systems: `proposed_system`, `baseline_llm`.

| Field | Type | Description |
|---|---|---|
| `mae` | number | Mean Absolute Error. |
| `rmse` | number | Root Mean Squared Error. |
| `pearson_r` | number | Pearson correlation coefficient between predicted and actual values. |
| `p_value` | number | Two-tailed $p$-value for `pearson_r`. |
| `r2` | number | Coefficient of determination ($1 - \mathrm{SS}_{\text{res}} / \mathrm{SS}_{\text{tot}}$). |
| `within_1_pct` | number | Percentage ($0\text{–}100$) of predictions within $\pm 1$ of the actual rating. |

#### `results.classification_metrics.<system>`

Systems: `proposed_system`, `baseline_llm`. Positive class is $|\text{GAP}| \le 1$.

| Field | Type | Description |
|---|---|---|
| `tp` | integer | True positives. |
| `fp` | integer | False positives. |
| `fn` | integer | False negatives. |
| `tn` | integer | True negatives. |
| `precision` | number | $\mathrm{TP} / (\mathrm{TP} + \mathrm{FP})$. |
| `recall` | number | $\mathrm{TP} / (\mathrm{TP} + \mathrm{FN})$. |
| `f1` | number | Harmonic mean of precision and recall. |
| `accuracy` | number | $(\mathrm{TP} + \mathrm{TN}) / N$. |

#### `results.statistical_tests`

- **`<target>_mae`** (`confidence_mae`, `challenge_mae`, `gap_mae`):
  - `proposed_mae` (number): MAE of the Proposed System.
  - `baseline_mae` (number): MAE of the Baseline LLM.
  - `mae_diff` (number): `proposed_mae - baseline_mae`.
  - `paired_t_statistic` (number): Paired $t$-test statistic on per-sample absolute errors.
  - `paired_t_p_value` (number): Two-tailed $p$-value of the paired $t$-test.
  - `wilcoxon_p_value` (number): Two-tailed $p$-value of the Wilcoxon signed-rank test.
  - `ci_95_lower` (number): Lower bound of the 10,000-iteration bootstrap 95% CI for `mae_diff`.
  - `ci_95_upper` (number): Upper bound of the 10,000-iteration bootstrap 95% CI for `mae_diff`.
- **`<target>_correlation`** (`confidence_correlation`, `challenge_correlation`, `gap_correlation`):
  - `proposed_r` (number): Pearson $r$ of the Proposed System.
  - `proposed_p_value` (number): $p$-value for `proposed_r`.
  - `baseline_r` (number): Pearson $r$ of the Baseline LLM.
  - `baseline_p_value` (number): $p$-value for `baseline_r`.
  - `r_diff` (number): `proposed_r - baseline_r`.
  - `fisher_z_statistic` (number): Fisher's $z$-test statistic comparing `proposed_r` and `baseline_r`.
  - `fisher_p_value` (number): Two-tailed $p$-value of Fisher's $z$-test.
- **`f1_score`**:
  - `proposed_f1` (number): F1 score of the Proposed System.
  - `baseline_f1` (number): F1 score of the Baseline LLM.
  - `f1_diff` (number): Mean F1 difference across 10,000 bootstrap iterations.
  - `ci_95_lower` (number): Lower bound of the 10,000-iteration bootstrap 95% CI for F1 difference.
  - `ci_95_upper` (number): Upper bound of the 10,000-iteration bootstrap 95% CI for F1 difference.
  - `p_value` (number): Two-sided bootstrap $p$-value.
