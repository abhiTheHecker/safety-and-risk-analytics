### Summary: Statistical Measures of Safety Program Effectiveness (Part 3)

This lecture focuses on advanced **statistical methods** for evaluating the effectiveness of safety programs, specifically discussing **Repeated Measures ANOVA** and the **Friedman Test** within the domain of **prescriptive safety analytics**.

---

### Core Concepts

- **Repeated Measures ANOVA** is a parametric statistical technique used when the **same subjects** undergo multiple treatments or safety programs (e.g., different training types: classroom, on-the-job, targeted training). It accounts for **within-subject variability** by treating subjects as blocks, thus controlling for individual differences that might affect safety performance outcomes.
  
- The **null hypothesis ($H_0$)** states that **there is no difference in the mean effectiveness** among the $c$ treatments (training programs), i.e.,

  $$
  H_0: \mu_1 = \mu_2 = \dots = \mu_c
  $$

- The **alternative hypothesis ($H_a$)** claims that at least one pair of treatment means differs:

  $$
  H_a: \mu_i \neq \mu_j \quad \text{for some } i \neq j, \quad i,j=1,\dots,c
  $$

- The variability in response (e.g., safety performance) is decomposed into three components:

  | Source of Variation | Sum of Squares (SS)                   | Degrees of Freedom (df)            |
  |---------------------|-------------------------------------|-----------------------------------|
  | Treatment           | $SS_{\text{treatment}}$              | $c - 1$                          |
  | Subject             | $SS_{\text{subject}}$                | $r - 1$                          |
  | Error               | $SS_{\text{error}} = SS_{\text{total}} - SS_{\text{treatment}} - SS_{\text{subject}}$ | $(r - 1)(c - 1)$                 |
  | Total               | $SS_{\text{total}}$                  | $rc - 1$                        |

  Where:
  - $r$ = number of subjects (individuals or groups/locations),
  - $c$ = number of treatments (training types),
  - $rc$ = total observations.

- **Mean Squares (MS)** are calculated by dividing each sum of squares by its degrees of freedom:

  $$
  MS_{\text{treatment}} = \frac{SS_{\text{treatment}}}{c-1}, \quad MS_{\text{subject}} = \frac{SS_{\text{subject}}}{r-1}, \quad MS_{\text{error}} = \frac{SS_{\text{error}}}{(r-1)(c-1)}
  $$

- The test statistic for treatment effects follows an **$F$-distribution**:

  $$
  F = \frac{MS_{\text{treatment}}}{MS_{\text{error}}}
  $$

- If the computed $F$ exceeds the critical value from the $F$-table (or if $p$-value $< \alpha$, commonly 0.05), the null hypothesis is rejected, indicating significant differences among treatments.

---

### Practical Example

- A study with **12 locations (subjects)** and **3 types of training treatments** was analyzed.
- The computed $p$-value was **0.00 (< 0.05)**, leading to rejection of $H_0$, signifying that the different training methods have significantly different impacts on safety performance.
- The lecture highlighted the importance of proper **study design** and **data collection** for such analyses.

---

### Friedman Test: Nonparametric Alternative

- The Friedman test is a **nonparametric analogue to Repeated Measures ANOVA**, used when assumptions of normality are violated or the data is ordinal/ranked.
- It is applicable to **dependent (paired) samples** where subjects receive all treatments.
- Data points for each subject are **converted into ranks** (1 for smallest to $c$ for largest), then the **sum of ranks per treatment** is computed.

- The Friedman test statistic is:

  $$
  F_r = \frac{12}{rc(c+1)} \sum_{k=1}^c R_{\cdot k}^2 - 3r(c+1)
  $$

  Where:
  - $R_{\cdot k}$ = sum of ranks for treatment $k$,
  - $r$ = number of subjects,
  - $c$ = number of treatments.

- The statistic approximately follows a **$\chi^2$-distribution** with $c-1$ degrees of freedom.

- **Tie adjustments** are necessary if there are tied ranks:

  $$
  F_{r_{\text{adjusted}}} = \frac{F_r}{1 - \frac{\sum_{i=1}^m (t_i^3 - t_i)}{rc(c^2 - 1)}}
  $$

  Where $t_i$ is the number of ties in the $i$-th group.

- Example results showed:

  | Statistic              | Value    |
  |------------------------|----------|
  | $F_r$                  | 18.292   |
  | Adjustment constant ($c$) | 9.979    |
  | $F_{r_{\text{adjusted}}}$| 18.681   |
  | $p$-value              | 0.001    |

- The null hypothesis of equal medians was rejected, indicating significant differences among the training programs.

---

### Additional Notes

- Pairwise comparisons between treatments using **Wilcoxon Signed-Rank Test** are possible if the Friedman test indicates significance.
- Box plots can visually show the trend (e.g., reduction in safety violations across trainings).
- The lecture emphasized the importance of **choosing appropriate statistical techniques** based on data characteristics (parametric vs. nonparametric).
- Collection of **valid experimental data** with sound design is critical for meaningful analysis.
- The discussed methods apply broadly to **safety training, inspections, audits, and other safety program evaluations**.
- References include Allender et al., *Nonparametric Statistical Methods*.

---

### Key Insights

- **Repeated Measures ANOVA** controls for individual variability and tests treatment mean differences for repeated measurements.
- **Friedman Test** provides a nonparametric alternative that does not assume normality and tests differences in medians.
- Proper data collection and study design are crucial for valid safety program effectiveness evaluation.
- Parametric tests require normality and homogeneity of variances, while nonparametric tests relax these assumptions.
- Statistical significance implies that training programs differ in impact on safety performance; hence, program design should be informed by such analyses.

---

### Keywords

- Repeated Measures ANOVA  
- Friedman Test  
- Safety Program Effectiveness  
- Parametric vs Nonparametric Tests  
- Treatment Effects  
- Experimental Design  
- Sum of Squares (SS)  
- Mean Square (MS)  
- $F$-distribution  
- $\chi^2$-distribution  
- Paired/Dependent Samples  
- Rank-based Analysis  
- Hypothesis Testing
