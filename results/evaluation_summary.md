# Evaluation Summary

## 1. Overview

This document summarizes the aggregated experimental results evaluating the proposed learner-profile-guided LLM prediction system (**Proposed System**) against a non-personalized batch-prompting baseline (**Baseline LLM**), simple statistical baselines, and mixed-effects modeling.

- **Evaluated sample size ($N$)**: 300 unpresented problem evaluations (10 participants × 30 problems each, drawn from a 35-problem linear-algebra set after 5 diagnostic problems per participant)
- **Model**: Gemini 3.0 Pro Preview (temperature = 1.0)
- **Compared conditions**:
  - **Proposed System**: Sequential prediction conditioned on an iteratively updated learner profile generated from diagnostic responses.
  - **Baseline LLM**: Batch prediction without learner-profile conditioning, aggregated by mean across runs per problem.

---

## 2. Regression Metrics: Proposed System vs. Baseline LLM ($N = 300$)

Regression metrics evaluate prediction accuracy for learner **Confidence** (1–6), **Challenge** (1–6), and **GAP** ($\text{Confidence} - \text{Challenge}$). Here, $R^2 = 1 - \mathrm{SS}_{\text{res}} / \mathrm{SS}_{\text{tot}}$.

### 2.1 Confidence Prediction

| Metric | Proposed System | Baseline LLM | Difference (Proposed − Baseline) | Better |
|---|---:|---:|---:|---|
| MAE | **1.0933** | 1.3809 | -0.2876 | Proposed |
| RMSE | **1.4967** | 1.6796 | -0.1829 | Proposed |
| Pearson $r$ | **0.6003** ($p = 9.2859 \times 10^{-31}$) | 0.4214 ($p = 2.4202 \times 10^{-14}$) | +0.1789 | Proposed |
| $R^2$ | **0.3311** | 0.1575 | +0.1735 | Proposed |
| Within $\pm 1$ (%) | **70.7%** (70.67%) | 41.7% (41.67%) | +29.0% | Proposed |

### 2.2 Challenge Prediction

| Metric | Proposed System | Baseline LLM | Difference (Proposed − Baseline) | Better |
|---|---:|---:|---:|---|
| MAE | **1.2333** | 1.2964 | -0.0631 | Proposed |
| RMSE | **1.5727** | 1.5941 | -0.0215 | Proposed |
| Pearson $r$ | 0.3709 ($p = 3.2331 \times 10^{-11}$) | **0.3854** ($p = 4.6218 \times 10^{-12}$) | -0.0145 | Baseline |
| $R^2$ | **-0.2513** | -0.2856 | +0.0344 | Proposed |
| Within $\pm 1$ (%) | **66.3%** (66.33%) | 46.3% (46.33%) | +20.0% | Proposed |

### 2.3 GAP Prediction ($\text{Confidence} - \text{Challenge}$)

| Metric | Proposed System | Baseline LLM | Difference (Proposed − Baseline) | Better |
|---|---:|---:|---:|---|
| MAE | **2.1133** | 2.3933 | -0.2800 | Proposed |
| RMSE | **2.7665** | 2.9619 | -0.1955 | Proposed |
| Pearson $r$ | **0.5319** ($p = 2.6103 \times 10^{-23}$) | 0.4305 ($p = 5.8047 \times 10^{-15}$) | +0.1014 | Proposed |
| $R^2$ | **0.1634** | 0.0410 | +0.1224 | Proposed |
| Within $\pm 1$ (%) | **42.3%** (42.33%) | 27.3% (27.33%) | +15.0% | Proposed |

---

## 3. Classification Metrics ($|\text{GAP}| \le 1$ as Appropriate Recommendation)

To evaluate recommendation suitability, problems with $|\text{GAP}| \le 1$ are labeled as **Appropriate** and those with $|\text{GAP}| > 1$ as **Inappropriate**.

| Metric | Proposed System | Baseline LLM | Difference (Proposed − Baseline) | Better |
|---|---:|---:|---:|---|
| Precision | **0.3981** | 0.3511 | +0.0471 | Proposed |
| Recall | **0.4674** | 0.3587 | +0.1087 | Proposed |
| F1 Score | **0.4300** | 0.3548 | +0.0752 | Proposed |
| Accuracy | **0.6200** | 0.6000 | +0.0200 | Proposed |

### Confusion Matrices ($N = 300$)

**Proposed System:**

| | Predicted: Appropriate | Predicted: Inappropriate |
|---|---:|---:|
| **Actual: Appropriate** | 43 (TP) | 49 (FN) |
| **Actual: Inappropriate** | 65 (FP) | 143 (TN) |

**Baseline LLM:**

| | Predicted: Appropriate | Predicted: Inappropriate |
|---|---:|---:|
| **Actual: Appropriate** | 33 (TP) | 59 (FN) |
| **Actual: Inappropriate** | 61 (FP) | 147 (TN) |

---

## 4. Statistical Significance Tests (Proposed System vs. Baseline LLM)

Significance notation: `***` $p < 0.001$, `**` $p < 0.01$, `*` $p < 0.05$, `n.s.` $p \ge 0.05$.

### 4.1 Normality Check on Paired Absolute Error Differences (Shapiro-Wilk Test)

| Target | Mean Difference | Skewness | Kurtosis | $W$ Statistic | $p$-value | Assessment | Primary Test Selected |
|---|---:|---:|---:|---:|---:|---|---|
| Confidence | -0.288 | -0.002 | -0.059 | 0.991 | 0.070 | Normal | Paired $t$-test |
| Challenge | -0.063 | -0.335 | -0.040 | 0.981 | $4.23 \times 10^{-4}$ | Non-normal | Wilcoxon signed-rank test |
| GAP | -0.280 | -0.180 | -0.179 | 0.993 | 0.194 | Normal | Paired $t$-test |

### 4.2 MAE Comparisons

Confidence intervals (95% CI) for the mean absolute error difference (Proposed − Baseline) were estimated via 10,000-iteration bootstrap resampling.

| Target | Proposed MAE | Baseline MAE | MAE Diff | Paired $t$ | Paired $t$ $p$-value | Wilcoxon $p$-value | 95% Bootstrap CI | Conclusion |
|---|---:|---:|---:|---:|---:|---:|---|---|
| Confidence | 1.0933 | 1.3809 | -0.2876 | -4.9956 | $9.9950 \times 10^{-7}$ (`***`) | $2.1094 \times 10^{-6}$ (`***`) | [-0.3989, -0.1763] | Proposed significantly better |
| Challenge | 1.2333 | 1.2964 | -0.0631 | -1.3324 | 0.1837 | **0.7269** (`n.s.`, primary) | [-0.1582, 0.0301] | No significant difference |
| GAP | 2.1133 | 2.3933 | -0.2800 | -2.9003 | $4.0040 \times 10^{-3}$ (`**`) | $1.1964 \times 10^{-2}$ (`*`) | [-0.4683, -0.0890] | Proposed significantly better |

### 4.3 Correlation Comparisons (Fisher's $z$-Transformation)

| Target | Proposed $r$ | Baseline $r$ | $r$ Diff | Fisher $z$ | Fisher $p$-value | 95% CI of $z$-Diff | Conclusion |
|---|---:|---:|---:|---:|---:|---|---|
| Confidence | 0.6003 | 0.4214 | +0.1789 | 2.9764 | $2.9161 \times 10^{-3}$ (`**`) | [0.0834, 0.4051] | Proposed significantly better |
| Challenge | 0.3709 | 0.3854 | -0.0145 | -0.2064 | 0.8365 (`n.s.`) | [-0.1778, 0.1439] | No significant difference |
| GAP | 0.5319 | 0.4305 | +0.1014 | 1.6123 | 0.1069 (`n.s.`) | [-0.0285, 0.2931] | No significant difference |

### 4.4 F1 Score Comparison (10,000-Iteration Bootstrap)

| Proposed F1 | Baseline F1 | Bootstrap Mean Diff | 95% Bootstrap CI | Bootstrap $p$-value | Conclusion |
|---:|---:|---:|---:|---:|---|
| 0.4300 | 0.3548 | +0.0742 | [-0.0385, 0.1856] | 0.1896 (`n.s.`) | No significant difference |

### 4.5 Summary of Hypothesis Tests

Across the 7 primary statistical tests (3 MAE tests, 3 correlation tests, and 1 F1 test), the Proposed System demonstrated statistically significant improvements in **3/7 tests**:
- Confidence MAE ($p = 9.9950 \times 10^{-7}$, paired $t$-test)
- GAP MAE ($p = 4.0040 \times 10^{-3}$, paired $t$-test)
- Confidence Pearson $r$ ($p = 2.9161 \times 10^{-3}$, Fisher's $z$)

---

## 5. Comparison with Simple Statistical Baselines

In the exploratory baseline analysis, the Proposed System was also compared against three simple statistical baselines:
- **Overall Mean**: Grand mean across all observations.
- **Problem Mean**: Mean across all participants for each problem (tests whether the LLM captures inter-user differences).
- **User Mean**: Mean across all problems for each participant (tests whether the LLM captures inter-problem differences).

> **Note**: In the exploratory baseline tables below, $R^2$ denotes squared Pearson correlation ($r^2$), whereas Section 2 reports standard $R^2 = 1 - \mathrm{SS}_{\text{res}} / \mathrm{SS}_{\text{tot}}$. The exploratory Confidence table also recorded a within-$\pm 1$ rate of 63.7%, whereas the final evaluation script in Section 2 computes 70.67%.

### 5.1 Confidence vs. Simple Baselines

| Predictor | MAE | Pearson $r$ | $R^2$ ($r^2$) | Exact Match (%) | Within $\pm 1$ (%) |
|---|---:|---:|---:|---:|---:|
| **Proposed LLM** | **1.09** | **0.600** | **0.360** | **32.7%** | **63.7%** |
| Overall Mean | 1.65 | 0 | 0 | 8% | 22% |
| Problem Mean | 1.35 | 0.467 | 0.218 | 16% | 48% |
| User Mean | 1.30 | 0.457 | 0.209 | 21.3% | 44.7% |

### 5.2 Challenge vs. Simple Baselines

| Predictor | MAE | Pearson $r$ | $R^2$ ($r^2$) |
|---|---:|---:|---:|
| Proposed LLM | 1.23 | 0.371 | 0.138 |
| Overall Mean | 1.18 | 0 | 0 |
| **Problem Mean** | **0.94** | **0.500** | — |
| User Mean | 1.01 | 0.347 | — |

### 5.3 GAP vs. Simple Baselines

| Predictor | MAE | Pearson $r$ | $R^2$ ($r^2$) | Exact Match (%) | Within $\pm 1$ (%) |
|---|---:|---:|---:|---:|---:|
| **Proposed LLM** | 2.11 | **0.532** | **0.283** | **21.7%** | **42.3%** |
| Overall Mean | 2.68 | 0 | 0 | 4% | 7% |
| **Problem Mean** | **2.07** | 0.513 | 0.263 | 14% | 35% |
| User Mean | 2.20 | 0.403 | 0.162 | 19% | 28.3% |

### 5.4 Confidence vs. Challenge Bias Comparison

| Metric | Confidence | Challenge |
|---|---:|---:|
| Pearson $r$ | **0.600** | 0.371 |
| MAE | **1.09** | 1.23 |
| Mean Prediction Bias (AI − Human) | +0.02 (near-zero bias) | +0.51 (overestimation) |
| vs. Simple Statistical Baselines | Outperforms all baselines | Underperforms all baselines |

---

## 6. Mixed-Effects Modeling, Residual Correlation, and Scale Validity

### 6.1 Residual Correlation Analysis

To test whether the Proposed System captures individual learner differences beyond problem-level difficulty, residual correlation was computed after removing problem effects:

| Measure | Value | Interpretation |
|---|---:|---|
| Overall GAP correlation | 0.532 | Combines problem and user variation |
| Residual correlation (problem effects removed) | **0.358** | Captures user-specific variation beyond problem effects |
| Mean within-problem correlation | 0.330 | Captures inter-user variation within individual problems |

### 6.2 Linear Mixed-Effects Model (LMM)

A linear mixed-effects model was fitted to separate user and problem random effects from the independent contribution of LLM-predicted GAP:

$$y_{ij} = \beta_0 + \beta_1 \cdot \text{ai\_gap}_{ij} + u_i + v_j + \varepsilon_{ij}$$

where $y_{ij}$ is the human GAP for user $i$ on problem $j$, $u_i \sim \mathcal{N}(0, \sigma_u^2)$ is the user random effect, $v_j \sim \mathcal{N}(0, \sigma_v^2)$ is the problem random effect, and $\varepsilon_{ij} \sim \mathcal{N}(0, \sigma_\varepsilon^2)$ is the residual.

**Variance Components:**
- Problem effect ($\sigma_v^2$ proportion): **27.1%**
- User effect ($\sigma_u^2$ proportion): **10.2%**
- Residual ($\sigma_\varepsilon^2$ proportion): **62.7%**

**Fixed Effect and Explained Variance (Nakagawa & Schielzeth, 2013):**
- Fixed-effect slope ($\beta_1$): **0.524** ($p < 0.001$)
- Marginal $R^2$ ($R^2_m$, fixed effect only): **10.0%**
- Conditional $R^2$ ($R^2_c$, fixed + random effects): **37.3%**

**LMM Residual Diagnostics:**
- Mean: `-0.0000`
- Skewness: `-0.33` ($|\text{skewness}| < 1$)
- Kurtosis: `-0.21` ($|\text{kurtosis}| < 2$)
- Shapiro-Wilk test: $W = 0.9875$, $p = 0.011$ (statistically significant departure from normality, though skewness, kurtosis, and $W \ge 0.95$ indicate only mild practical deviation).

### 6.3 Scale Validity: Pearson $r$ vs. Spearman $\rho$

Because Confidence and Challenge are 6-point Likert ratings (strictly ordinal), Pearson $r$ was compared against rank-based Spearman $\rho$ to verify the robustness of parametric correlation analyses:

| Target | Pearson $r$ | Spearman $\rho$ | $|r - \rho|$ | Assessment |
|---|---:|---:|---:|---|
| Confidence | 0.600 | 0.576 | 0.024 | Consistent ($< 0.05$) |
| Challenge | 0.371 | 0.360 | 0.011 | Consistent ($< 0.05$) |
| GAP | 0.532 | 0.507 | 0.025 | Consistent ($< 0.05$) |

All differences between Pearson $r$ and Spearman $\rho$ were below 0.05, supporting the treatment of the 6-point ratings as interval scales in correlation analyses.

---

## 7. Key Limitations

1. **Sample Size**: Data were collected from 10 participants ($N = 300$ problem evaluations). Because mixed-effects random intercepts generally benefit from 20–30+ groups, user-level random-effect estimates are exploratory.
2. **Difference-Score Reliability**: Because $\text{GAP} = \text{Confidence} - \text{Challenge}$, measurement errors from both ratings accumulate in GAP, which motivates reporting Confidence and Challenge separately alongside GAP.
3. **Challenge Overestimation and Regression to the Mean**: The Proposed System systematically overestimated Challenge (mean bias +0.51) and concentrated GAP predictions near 0 relative to human ratings (which frequently reached $+5$).
4. **Scope Constraints**: Evaluation was limited to a single mathematical domain (linear algebra: matrix operations, inverse matrices, and determinants) and a single LLM (Gemini 3.0 Pro Preview), without direct experimental comparison against classical student-modeling methods (e.g., IRT or BKT).
