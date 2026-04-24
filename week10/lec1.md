### Summary of Lecture 47: Statistical Measures of Safety Program Effectiveness (Part 1)

This lecture, part of Module 10 on Prescriptive Safety Analytics, focuses on understanding and evaluating the **effectiveness of safety programs** using statistical and study design methods. It covers foundational concepts of prescriptive safety analytics, elements of safety and health programs, types of safety training, study designs for program evaluation, and introduces statistical measures like the Wilcoxon signed-rank test.

---

### Key Concepts and Definitions

- **Prescriptive Safety Analytics**: The stage of safety analytics focused on **decision-making** to recommend actions that prevent undesired safety events. It builds on descriptive (what happened) and predictive (what will happen) analytics by addressing **what actions to take** for safety improvements.

- **Safety and Health Programs**: Recommended by OSHA (2016) and HSE (2006), these include:
  - Management leadership
  - Worker participation
  - Hazard identification and risk assessment
  - Hazard prevention and control
  - Education and training
  - Program evaluation and improvement
  - Communication and coordination

- **Effectiveness of Safety Programs**: Measured by comparing safety performance indicators (e.g., number of accidents or injuries) **before and after** program implementation. Key indicators include **leading indicators** (proactive measures) and **lagging indicators** (outcome variables).

---

### Types of Safety Training (Based on OSHA 2016 and Burkett 2006)

| Training Type                         | Description                                                                                   |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| Awareness Training                   | General understanding of workplace safety and risks.                                        |
| Role-specific Training               | Training related to specific job roles and procedures.                                       |
| Hazard Identification and Control   | Training focused on recognizing hazards, energy sources, accident causes, and affected parties.|

**Engagement Levels in Training** (Burkett 2006):

- Least Engaging: Classroom lectures, pamphlets, videos.
- Moderately Engaging: Program-specific instructions, feedback, and interventions (online or virtual).
- Most Engaging: Hands-on, on-the-job training with high involvement.

Training content can be sequenced to increase effectiveness, and evaluating the training method's effectiveness is critical.

---

### Study Designs for Evaluating Safety Programs

These designs, adapted from medical and epidemiological research, help isolate program effects from other variables by controlling or observing over time.

| Study Design           | Description                                                                                           | Use Case & Limitations                                                                                     |
|-----------------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| **Cross-sectional**    | Collects data at a single point in time from a population/sample (e.g., maintenance workers' safety behavior). | Provides a snapshot; limited in showing changes over time or causality. Useful for identifying problems.    |
| **Longitudinal**       | Data collected over multiple time points, can be:                                                  | Enables tracking changes and trends.                                                                       |
| - Retrospective       | Looks back at past data over time.                                                                 | Dependent on existing data quality.                                                                         |
| - Prospective         | Collects data going forward from a specific start point.                                           | More reliable for causal inference.                                                                         |
| **Case-Control Study** | Special longitudinal retrospective study comparing two or more groups (e.g., trained vs. untrained). | Helps identify program impact by comparing exposed vs. unexposed groups.                                    |
| **Cohort Study**       | Prospective case-control design following groups over time to observe outcomes.                    | Strong design for assessing long-term effectiveness of safety interventions.                                |

---

### Statistical Measures for Program Effectiveness

- **Parametric Tests**: Require assumptions about data distribution.
  - Examples: $t$-test, ANOVA.
- **Nonparametric Tests**: Distribution-free, useful when parametric assumptions aren't met.
  - Examples: Wilcoxon signed-rank test (for paired data), Friedman test.

**Example Hypothesis for Safety Training Effectiveness:**

- Null hypothesis ($H_0$): $\mu_a = \mu_b$ (Mean safety performance after training equals before training; no effect).
- Alternative hypothesis ($H_1$): $\mu_a > \mu_b$ (Training improves safety performance).

Here, $\mu_b$ = mean before training, $\mu_a$ = mean after training.

Statistical tests help confirm if observed differences are significant, validating program effectiveness.

---

### Additional Insights

- Safety environments often have **multiple simultaneous programs**, complicating attribution of effects to any one program.
- Proper **study design** is essential to isolate program impacts and avoid confounding effects.
- **Data collection** must be systematic and aligned with study design to enable reliable statistical evaluation.
- Run charts can visually depict performance before and after program changes, but advanced statistical methods are necessary for rigorous evaluation.

---

### Conclusion

This lecture emphasizes the **importance of structured evaluation of safety programs** through robust study designs and statistical analysis. Understanding and applying cross-sectional, longitudinal, case-control, and cohort designs supports clearer attribution of safety improvements to specific interventions. Statistical tests like the Wilcoxon signed-rank test enable objective assessment of whether programs—especially training—effectively enhance safety outcomes. Future classes will delve deeper into these statistical methods.

---

### Keywords

- Prescriptive Safety Analytics
- Safety Program Effectiveness
- OSHA Safety Programs
- Safety Training Types
- Study Designs: Cross-sectional, Longitudinal, Case-control, Cohort
- Statistical Tests: $t$-test, Wilcoxon signed-rank test
- Leading and Lagging Indicators
- Safety Performance Evaluation

---

### References (As per lecture)

- OSHA (2016)
- HSE (2006)
- Burkett (2006)
