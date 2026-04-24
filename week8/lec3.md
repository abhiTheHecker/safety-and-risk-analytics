### Summary of Video Content: Application of Logistic Regression in Fuel Oil Transfer System Safety

This lecture (Lecture 39) is focused on demonstrating the **application of binary logistic regression** in predicting incidents related to maintenance failure in a **fuel oil transfer system** of a drilling platform. The case study presented is part of a broader module on predictive safety and risk analytics.

---

### Case Description and System Overview

- The system involves fuel storage and transfer through various stages:
  - Fuel stored in a **double bottom tank**.
  - Pumped to a **settling tank** for purification via sedimentation.
  - Heated through a heater after centrifugal purification.
  - Transferred to a **daily service tank**, then to a **mixing tank**.
  - Final heating and viscosity checks occur before fuel injection into the engine.
  - Any leftover fuel is returned to the mixing tank via a return line.
  
- The process involves **multiple subsystems and equipment** with inherent safety and risk concerns, especially due to the inflammable nature of fuel.

- **Maintenance inspection and risk control systems** are critical to ensuring operational safety.

---

### Objective of the Case Study

- To **predict the occurrence of incidents or accidents due to maintenance failure** in the fuel transfer system.
- To evaluate the **effectiveness of maintenance as a risk control system**.
- To analyze the **relative importance of leading and lagging indicators** related to maintenance and risk control towards incident occurrence.

---

### Data and Variables

- Data collected over **36 months** (July 2018 to 2021), partly synthetic and refined by expert knowledge.
- The dependent variable ($y$) is binary:
  - $y = 1$ if an incident (near miss, fasted, minor or higher incidents) occurred.
  - $y = 0$ if no incident occurred.
  
- Independent variables ($x_1$ to $x_4$) include:

| Variable | Description                                         | Indicator Type   |
|----------|---------------------------------------------------|------------------|
| $x_1$    | Percentage of maintenance work requests completed on time | Leading          |
| $x_2$    | Percentage of maintenance with necessary tools and manpower available | Leading          |
| $x_3$    | Number of unscheduled maintenance activities      | Lagging          |
| $x_4$    | Number of unsafe conditions due to insufficient maintenance | Lagging          |

- Leading indicators reflect **maintenance effectiveness**, while lagging indicators indicate **failures or weaknesses** in the risk control system.

- Due to limited original data size (36 observations), **bootstrapping was applied** to increase sample size to 300 for modeling purposes.

---

### Logistic Regression Model

- Model predicts the probability $\pi$ of incident occurrence:

$$
\pi = P(y=1) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3 + \beta_4 x_4)}}
$$

- Estimated regression coefficients:

| Parameter | Coefficient ($\beta$) | Interpretation                              |
|-----------|----------------------|--------------------------------------------|
| $\beta_0$ | 11.36                | Intercept                                  |
| $\beta_1$ | -0.221               | Effect of $x_1$ (maintenance completed on time) |
| $\beta_2$ | -0.224               | Effect of $x_2$ (tools and manpower availability) |
| $\beta_3$ | 1.163                | Effect of $x_3$ (unscheduled maintenance)  |
| $\beta_4$ | 1.117                | Effect of $x_4$ (unsafe conditions)        |

- **Interpretation:**
  - Increase in leading indicators ($x_1$, $x_2$) **decreases probability** of incident.
  - Increase in lagging indicators ($x_3$, $x_4$) **increases probability** of incident.
  
- Statistical significance:
  - All predictor variables have **p-values < 0.05**, indicating significance.
  - Intercept p-value < 0.10, also reasonably significant.
  
- Model fit:
  - **Chi-square test p-value = 0.651**, suggesting good model fit.
  - Confusion matrix shows **accuracy > 80%**, confirming predictive power.

---

### Odds Ratio Analysis

- Odds ratios (OR) explain the change in odds of incident with a one-unit increase in predictors:

| Variable | Odds Ratio (OR)       | Effect                                    |
|----------|----------------------|-------------------------------------------|
| $x_1$    | Less than 1          | Decreases odds of incident                 |
| $x_2$    | Less than 1          | Decreases odds of incident                 |
| $x_3$    | Greater than 1       | Increases odds of incident                 |
| $x_4$    | 5.589 (highest)      | Strongest increase in odds of incident    |

- The **number of unsafe conditions ($x_4$)** has the largest influence on incident probability.

---

### Prediction Using the Model

- For new observations, the logistic regression equation with known $x_i$ values can be used to compute $\pi$.
- Based on a threshold (e.g., 0.5), classify if incident due to maintenance failure is predicted or not.
- Example: If $x_1=75$, $x_2=90$, $x_3=10$, $x_4=5$, calculate $\pi$ to assess risk for that month.

---

### Key Insights and Conclusions

- Logistic regression effectively models **binary outcomes related to maintenance failure incidents**.
- **Leading indicators (timely completion, availability of tools/manpower)** reduce risk.
- **Lagging indicators (unscheduled maintenance, unsafe conditions)** increase risk significantly.
- Bootstrapping helps manage small data sample sizes but collecting more real data is preferable.
- The case study is a **hybrid of real, expert, and synthetic data**, used to illustrate modeling approach.
- With accurate data and proper indicator selection, logistic regression can be a powerful tool for **predictive safety analytics in industrial settings**.

---

### Summary Table: Model Components

| Aspect                 | Details                                      |
|------------------------|----------------------------------------------|
| Data Duration          | 36 months (July 2018 - 2021)                  |
| Sample Size (Bootstrapped) | 300 observations                             |
| Dependent Variable ($y$)   | Incident occurrence (binary: Yes=1, No=0)   |
| Independent Variables ($x_1$ to $x_4$) | Maintenance effectiveness and failure indicators |
| Model Type             | Binary Logistic Regression                     |
| Statistical Significance | All predictors significant (p < 0.05) except intercept (p < 0.10) |
| Model Accuracy         | Greater than 80%                               |
| Major Finding          | Unsafe conditions ($x_4$) most influential risk factor |

---

This lecture presents a **practical example of logistic regression application** to quantify and predict maintenance-related incidents, emphasizing the importance of data quality and indicator selection in risk control systems.
