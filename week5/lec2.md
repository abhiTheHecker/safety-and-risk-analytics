### Summary: Control Charts for Safety Performance Evaluation and Monitoring

This lecture focuses on the application of **control charts** in monitoring and evaluating safety performance, adapting principles from quality control to the safety and risk domain. It provides a detailed explanation of the causes of variation affecting safety outcomes, types of control charts, their construction, and their interpretation in the context of safety data such as incident occurrences and inspection effectiveness.

---

### Key Concepts and Insights

- **Causes of Variation:**  
  Variability in safety performance, denoted as $\Delta y$, arises from two major causes:
  - **Common (Chance) Causes:** Inherent, natural variations part of the system design and operations, such as inspection processes, maintenance, and operator competence. These cause **random fluctuations** and represent the system under **statistical control**.
  - **Special (Assignable) Causes:** Specific, identifiable factors that cause deviations outside the expected range. These represent system deterioration or improvement and indicate the process is **out of statistical control**.

- **Statistical Control and Control Charts:**
  - A safety process is **under statistical control** if performance data fluctuate randomly within established limits.
  - **Control charts** plot safety performance metrics over time, showing a **center line (CL)**, **upper control limit (UCL)**, and **lower control limit (LCL)**.
  - Points outside the control limits or non-random patterns signify **special causes** needing investigation and corrective actions.
  
- **Types of Control Charts:**
  - **Variable Control Charts** (for continuous data):  
    - $X\text{-bar}$ chart (mean)  
    - $R$ chart (range)  
    - $S$ chart (standard deviation)  
  - **Attribute Control Charts** (for discrete/categorical data):  
    - $p$ chart (proportion nonconforming)  
    - $np$ chart (number nonconforming)  
    - $c$ chart (count of defects)  
    - $u$ chart (defects per unit)  
  - In safety domains, **$p$ charts** are particularly useful to monitor proportions related to inspection failures or inadequate safety checks.

---

### Construction of Control Charts

- **Step 1: Identify Distribution of Safety Characteristic ($Y$)**  
  Common distributions used in safety data analysis include:
  - **Exponential and Weibull distributions** for continuous variables like **time between occurrences (TBO)** of incidents.
  - **Poisson and Negative Binomial distributions** for count data such as **number of incidents (NOI)**.
  
- **Step 2: Estimate Distribution Parameters ($\theta$)**  
  Parameters such as rate ($\lambda$) for exponential or shape and scale ($\beta$, $\eta$) for Weibull are estimated from historical data.

- **Step 3: Calculate Control Limits**  
  Control limits are computed using the estimated parameters as follows (general form):

  $$
  \text{CL} = \mu_\theta, \quad \text{UCL} = \mu_\theta + k \sigma_\theta, \quad \text{LCL} = \mu_\theta - k \sigma_\theta
  $$

  where $k$ is typically set to 3 (3-sigma limits).

- **Specific formulas for exponential distribution:**  
  Given parameter $\lambda$ and significance level $\alpha$,

  $$
  \text{LCL} = \frac{1}{\lambda} \log \frac{1}{1 - \frac{\lambda}{2}}, \quad \text{UCL} = \frac{1}{\lambda} \log \frac{2}{\alpha}, \quad \text{CL} = \frac{\log 0.5}{\lambda}
  $$

- Similar formulas exist for Weibull, Poisson, and Negative Binomial distributions based on their parameters.

---

### Practical Application Examples

- **Time Between Occurrence (TBO):**  
  - Data often fits **exponential** or **Weibull** distributions.
  - Observed TBO values plotted against control limits reveal periods of better or worse safety performance.
  - Example: Many TBO values below the center line indicate poor performance, while sporadic high values indicate temporary improvement.
  - Conclusion: Continuous improvement may not suffice; **breakthrough improvements** in system design or operations are needed.

- **Number of Incidents (NOI):**  
  - Count data often fits **Negative Binomial distribution** better than Poisson.
  - Control charts based on this distribution help monitor incident counts per time interval (e.g., monthly).
  - Example: Average incident count around 15 per month may be unacceptable, signaling a need for system changes.

- **Leading Indicators Using $p$ Chart:**  
  - Focuses on proportions, e.g., proportion of incomplete or failed inspections.
  - Inspection outcomes follow a **binomial distribution**.
  - Monitoring allows early detection of deteriorations in inspection processes before incidents occur.
  - Example: Proportions of incomplete inspections vary over time, with many points falling outside control limits indicating poor inspection quality.

---

### Important Considerations

- Control charts must be constructed using **in-control data** (data free from special causes).  
  - Out-of-control points should be removed before recalculating control limits.
  - Iterative recalculation ensures accurate UCL, LCL, and CL reflecting the true process variation.

- Safety monitoring using control charts is more effective when combined with **leading indicators** (e.g., inspection quality) rather than relying solely on lagging indicators (e.g., accident counts).

- The methodology is adapted from quality control literature (notably Shewhart control charts), emphasizing its applicability beyond manufacturing into safety and risk management.

---

### Summary Table: Control Chart Parameters and Distributions

| Safety Variable Type      | Typical Distribution      | Key Parameters              | Control Chart Type          |
|--------------------------|---------------------------|-----------------------------|-----------------------------|
| Continuous (e.g., TBO)   | Exponential, Weibull      | $\lambda$, $\eta$, $\beta$  | Variable control chart ($X\text{-bar}$, $R$, $S$) |
| Discrete (e.g., NOI)     | Poisson, Negative Binomial| $\mu$, $n$, $p$             | Attribute control chart ($c$, $u$, $p$, $np$)      |
| Proportions (e.g., inspection failure rate) | Binomial                 | $p$, $n$                   | $p$ chart                   |

---

### Core Takeaways

- **Distinction between common and special causes is crucial** for meaningful safety performance interpretation.
- **Control charts provide a graphical method** to monitor safety variables over time, distinguishing random variation from assignable causes.
- **Fitting appropriate statistical distributions** to safety data is fundamental for designing valid control charts.
- **Leading indicators (e.g., inspection quality via $p$ charts) enhance proactive safety management** compared to reactive lagging indicators.
- **Continuous and breakthrough improvements** should be guided by control chart analysis to reduce incidents and improve safety outcomes.

---

### Keywords

- Control Chart, Safety Performance, Statistical Control, Common Cause Variation, Special Cause Variation, Exponential Distribution, Weibull Distribution, Negative Binomial Distribution, Poisson Distribution, Leading Indicators, $p$ Chart, Time Between Occurrence (TBO), Number of Incidents (NOI), Binomial Distribution, Upper Control Limit (UCL), Lower Control Limit (LCL), Central Line (CL).
