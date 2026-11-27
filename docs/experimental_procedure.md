# Experimental Procedure

## 1. Experimental Configuration

| Parameter | Specification |
|---|---|
| **Model** | Gemini 3.0 Pro Preview |
| **Temperature** | 1.0 |
| **Experiment Date** | December 17, 2025 |
| **Target Domain** | Linear algebra (matrix operations, inverse matrices, and determinants) |
| **Problem Set Size** | 35 problems |
| **Participants** | 10 university and graduate students |
| **Diagnostic Problems per Participant** | 5 problems |
| **Evaluated Unpresented Problems per Participant** | 30 problems |
| **Total Evaluated Observations ($N$)** | 300 |

---

## 2. Experimental Workflow

Each participant completed a four-phase experimental session in which problem presentation order was randomized per session:

1. **Diagnostic Phase**  
   Participants solved 5 diagnostic problems and self-reported their subjective **Confidence** and **Challenge** ratings (each on a 1–6 scale) for each problem.

2. **Learner Profile Generation and Updating**  
   Using the diagnostic responses, the LLM generated a structured qualitative learner profile summarizing features associated with high/low confidence, high/low challenge, skill–challenge balance tendencies (overconfidence vs. anxiety), and target/avoid problem characteristics. The profile was updated iteratively as responses accumulated.

3. **Prediction and Recommendation Phase**  
   Conditioned on the learner profile, the LLM predicted the participant's **Confidence** and **Challenge** ratings for the remaining 30 unpresented problems and used the predicted skill–challenge balance to inform problem recommendation.  
   For comparison, a **Baseline LLM** condition generated batch predictions without learner-profile conditioning; baseline predictions were aggregated per problem across runs.

4. **Final Evaluation Phase**  
   Participants evaluated all 30 remaining unpresented problems by reporting their actual subjective **Confidence** and **Challenge** ratings. These human ratings served as ground truth against which both the Proposed System and the Baseline LLM predictions were evaluated ($N = 300$ paired observations).

---

## 3. Rating Scales and Derived Metrics

Participants and models rated two subjective dimensions on integer 6-point Likert scales:

- **Confidence** ($1\text{–}6$): Subjective certainty in being able to solve the problem correctly.
- **Challenge** ($1\text{–}6$): Subjective perceived difficulty or cognitive demand of the problem.
- **GAP** ($\text{Confidence} - \text{Challenge}$, range $-5\text{ to }+5$):  
  - $\text{GAP} > 0$: Problem is perceived as too easy relative to the learner's confidence.  
  - $\text{GAP} = 0$: Optimal skill–challenge balance.  
  - $\text{GAP} < 0$: Problem is perceived as too difficult relative to the learner's confidence.
- **Appropriate Recommendation Range**: A problem is classified as an **Appropriate** recommendation when $|\text{GAP}| \le 1$, and **Inappropriate** when $|\text{GAP}| > 1$.

---

## 4. Evaluation Metrics and Statistical Testing Criteria

### 4.1 Prediction and Recommendation Metrics

- **Regression Metrics** (computed separately for Confidence, Challenge, and GAP):
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - Pearson correlation coefficient ($r$) and associated two-tailed $p$-value
  - Coefficient of determination ($R^2 = 1 - \mathrm{SS}_{\text{res}} / \mathrm{SS}_{\text{tot}}$)
  - Within-$\pm 1$ accuracy (%): percentage of predictions satisfying $|\hat{y} - y| \le 1$
- **Classification Metrics** (for $|\text{GAP}| \le 1$ appropriateness):
  - Precision, Recall, F1 Score, Accuracy, and confusion matrix counts (TP, FP, FN, TN)

### 4.2 Hypothesis Test Selection Criteria

1. **MAE Comparisons (Proposed vs. Baseline LLM)**  
   - Paired absolute error differences ($|\hat{y}_{\text{proposed}} - y| - |\hat{y}_{\text{baseline}} - y|$) were first checked for normality using the **Shapiro-Wilk test** ($\alpha = 0.05$).  
   - When normality was not rejected (Confidence: $p = 0.070$; GAP: $p = 0.194$), the **paired $t$-test** was adopted as the primary test (with the Wilcoxon signed-rank test reported alongside as a consistency check).  
   - When normality was rejected (Challenge: $p = 4.23 \times 10^{-4}$), the non-parametric **Wilcoxon signed-rank test** was adopted as the primary test.  
   - 95% confidence intervals for mean MAE differences were estimated via **10,000-iteration bootstrap resampling**.

2. **Correlation Comparisons**  
   - Differences between Proposed and Baseline Pearson correlation coefficients were tested using **Fisher's $z$-transformation**, with 95% confidence intervals computed on the transformed $z$-difference.

3. **F1 Score Comparison**  
   - Because the F1 score is a nonlinear function of TP, FP, and FN counts without a simple closed-form variance, differences in F1 score were tested using **10,000-iteration bootstrap resampling** to obtain the empirical 95% CI and two-sided $p$-value.

4. **Supplementary Analyses**  
   - **Simple Statistical Baselines**: Comparison against Overall Mean, Problem Mean, and User Mean predictors.  
   - **Residual Correlation and Linear Mixed-Effects Modeling (LMM)**: Separation of user ($u_i$) and problem ($v_j$) random effects to verify whether LLM predictions contribute explanatory power beyond problem-level and user-level averages, evaluated via Nakagawa & Schielzeth (2013) marginal ($R^2_m$) and conditional ($R^2_c$) $R^2$.  
   - **Scale Validity Check**: Comparison between parametric Pearson $r$ and rank-based Spearman $\rho$ across Confidence, Challenge, and GAP to confirm robustness to ordinal scale assumptions ($|r - \rho| < 0.05$).

---

## 5. Ethics and Data Policy

To protect participant privacy, raw participant responses, personally identifiable information (such as user identifiers or email addresses), and free-text participant feedback are excluded from this repository. Only anonymized example artifacts and aggregated evaluation statistics are released.
