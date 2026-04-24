### Summary: Measures of Safety Program Effectiveness – Lecture 48

This lecture focuses on **statistical measures to evaluate the effectiveness of safety programs**, specifically under the module of prescriptive safety analytics. The core discussion revolves around two main statistical tests for paired data: the **paired t-test** (parametric) and the **Wilcoxon signed-rank test** (non-parametric). These tests assess whether safety interventions—typically training programs—result in measurable improvements in safety performance.

---

### Key Concepts and Overview

- **Safety Program Effectiveness**: Evaluation involves comparing safety performance variables before and after intervention (e.g., training).
- **Paired Data**: Data collected from the same subjects or groups before and after a program, making the differences meaningful.
- **Study Design Complexity**: Multiple simultaneous safety programs and variables complicate effectiveness measurement; hence, proper design is essential.
- **Parametric vs. Non-Parametric Tests**:
  - Parametric tests assume data follows a specific distribution (usually normal).
  - Non-parametric tests do not assume a distribution and are useful when assumptions for parametric tests are violated or uncertain.

---

### Paired t-Test (Parametric)

- **Purpose**: To test if the mean difference in paired observations before and after the safety program is zero.
- **Setup**:
  - Let $x_i$ be the performance before training and $y_i$ after training for participant $i$.
  - Differences are calculated as $d_i = x_i - y_i$.
  - Compute the mean difference $\bar{d} = \frac{1}{n} \sum_{i=1}^n d_i$ and standard deviation $s_d$ of differences.
- **Test Statistic**:
  
  $$
  t = \frac{\bar{d}}{s_d/\sqrt{n}}
  $$
  
  where $n$ is the number of paired observations (e.g., participants or locations).
  
- **Distribution**: $t$ follows a Student’s t-distribution with $n-1$ degrees of freedom.
- **Hypotheses**:

  | Hypothesis | Description                               |
  |------------|-------------------------------------------|
  | $H_0$      | Mean difference $\bar{d} = 0$ (no effect) |
  | $H_1$      | Mean difference $\bar{d} \neq 0$ (effect exists) |

- **Decision Rule**: Reject $H_0$ if computed $t$ exceeds critical $t_{\alpha/2, n-1}$ from the t-distribution table at significance level $\alpha$.
- **Type I Error ($\alpha$)**: Probability of rejecting a true null hypothesis (false positive).

---

### Example (Paired t-Test)

- Context: 12 plant locations received hands-on training to reduce Standard Operating Procedure (SOP) violations.
- Data: Average SOP violations recorded before and after training.
- Analysis:
  - $n=12$ locations, degrees of freedom = 11.
  - Computed $t = 3.309$, $p$-value = 0.007.
  - At $\alpha = 0.05$, critical $t$ is lower than 3.309.
- **Conclusion**: Reject $H_0$; training significantly reduced violations, indicating program effectiveness.

---

### Wilcoxon Signed-Rank Test (Non-Parametric)

- **Purpose**: To test if the median difference between paired data is zero, useful when normality assumptions are not met.
- **Procedure**:
  1. Compute differences $d_i = x_i - y_i$.
  2. Take absolute values $|d_i|$ and rank them from smallest to largest.
  3. Assign ranks the original signs of $d_i$.
  4. Calculate sums of positive ranks ($W^+$) and negative ranks ($W^-$).
  5. Test statistic: $W = \min(W^+, W^-)$.
- **Hypotheses**:

  | Hypothesis | Description                                 |
  |------------|---------------------------------------------|
  | $H_0$      | Median difference = 0 (no effect)           |
  | $H_1$      | Median difference $\neq$ 0 (effect exists)  |

- **Decision Rule**: Compare $W$ with critical value $W_{\text{critical}}$ from Wilcoxon tables.
  - If $W > W_{\text{critical}}$, **fail to reject** $H_0$ (no sufficient evidence of effect).
  - If $W \leq W_{\text{critical}}$, reject $H_0$ (effect present).
- **Handling Ties**: Assign average ranks to tied absolute differences; adjust variance accordingly.

---

### Example (Wilcoxon Signed-Rank Test)

- Same data from 12 locations used.
- Absolute differences ranked; ties handled by averaging ranks.
- Calculated $W = 9$, critical $W_{\text{critical}} = 14$ for $n=12$ at 5% significance.
- Since $W < W_{\text{critical}}$, reject $H_0$.
- **Conclusion**: Median difference is not zero, indicating safety performance improvement post-training.

---

### Additional Insights

- For larger samples, Wilcoxon test statistic $W$ can be approximated by a normal distribution. The $z$-score is computed as:

  $$
  z = \frac{W^+ - \mu_W}{\sigma_W}
  $$

  where $\mu_W$ and $\sigma_W$ are mean and standard deviation of $W^+$.

- **Assumptions**:
  - Paired t-test assumes normality of differences.
  - Wilcoxon test is distribution-free, suitable when normality is questionable.
  
- **Importance of Data Quality**: Accurate and relevant safety performance data are critical for meaningful evaluation.

- The lecture recommends familiarity with **probability, statistics, and hypothesis testing** to fully grasp these tests.

---

### Summary Table: Comparison of Paired t-Test and Wilcoxon Signed-Rank Test

| Feature                   | Paired t-Test                              | Wilcoxon Signed-Rank Test                      |
|---------------------------|-------------------------------------------|------------------------------------------------|
| Test Type                 | Parametric                                | Non-parametric (distribution-free)              |
| Assumptions               | Normal distribution of differences        | No distribution assumption                       |
| Hypothesis Focus          | Mean difference ($\bar{d}$)                | Median difference                                 |
| Data Input                | Differences $d_i = x_i - y_i$              | Absolute differences ranked with signs           |
| Test Statistic            | $t = \frac{\bar{d}}{s_d/\sqrt{n}}$        | $W = \min(W^+, W^-)$                             |
| Decision Rule             | Compare $t$ to critical $t$ value          | Compare $W$ to critical $W_{\text{critical}}$   |
| Suitable When             | Data is normally distributed or large $n$ | Data not normally distributed or small sample   |
| Handling Ties             | Not applicable                             | Average ranks assigned to tied differences       |

---

### Key Takeaways

- **Effectiveness of safety programs can be statistically evaluated using paired tests on before-after data.**
- **Paired t-test** is suitable for normally distributed data, focusing on mean differences.
- **Wilcoxon signed-rank test** is a robust alternative when normality is questionable, focusing on median differences.
- Proper **study design and data collection** are essential, especially when multiple programs or variables are involved.
- Understanding **Type I error (significance level) and degrees of freedom** is critical for hypothesis testing.
- Both tests provide a framework to **accept or reject the null hypothesis** that safety programs have no effect on performance.

---

### References

- Recommended reading: Hollander et al., 2013, *Nonparametric Statistical Methods*.
- Background knowledge in **probability, statistics, and hypothesis testing** is assumed.

---

This lecture provides a foundational understanding of statistical tools for safety program evaluation, enabling practitioners to make evidence-based decisions on program effectiveness.
