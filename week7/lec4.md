### Summary of Lecture 34: Bow Tie Quantification Part 3 — Accident Path Quantification

This lecture focuses on **quantifying accident paths** within the framework of bow tie analysis, particularly under the risk quantification module. It builds upon previous lectures covering basic event quantification and fault tree analysis, emphasizing how combinations of basic events lead to specific accident scenarios.

---

### Core Concepts and Process Overview

- **Accident Path Definition:** An accident path is a specific combination of basic events (failures or faults) that, when occurring together, lead to an accident scenario.
- **Bow Tie Structure:** Accident scenarios (AS) such as AS4 are generated from fault trees that identify initiating and pivotal events. Each accident scenario consists of multiple paths formed by combinations of basic events.
- **Objective:** Quantify the probability of each basic event and subsequently calculate the probability of each accident path and the overall accident scenario probability.

---

### Quantification of Basic Events

The lecture presents three primary sources for quantifying probabilities of basic events:

1. **Reliability Handbook Data:**  
   - Provides probability distributions and parameters for failure events (e.g., lognormal, exponential distributions).  
   - Example: $b_1$ follows a lognormal distribution with parameters $\mu$, $\sigma$; $b_2$ follows exponential with parameter $\lambda$.

2. **Historical Records:**  
   - Empirical failure data from operational history used to fit probability distributions.  
   - Examples include $b_3$, $b_4$, $b_5$ quantified with probability of failure within 24 hours as $0.39$, $0.14$, and $0.39$ respectively.

3. **Expert Opinion (Linguistic Data):**  
   - Experts provide qualitative judgments (e.g., low, medium, high) on failure likelihood.  
   - These linguistic terms are transformed into **trapezoidal fuzzy numbers** to quantify uncertainty.  
   - Aggregation of multiple experts’ opinions uses minimum, maximum, and average of trapezoidal parameters ($a_1$, $a_2$, $a_3$, $a_4$).

---

### Fuzzy Logic and Defuzzification

- **Trapezoidal Fuzzy Number:** Defined by four parameters: $a_1 \leq a_2 \leq a_3 \leq a_4$, representing the shape of the membership function.
- **Aggregation Method:**  
  - $a_1$ is the minimum of expert values.  
  - $a_4$ is the maximum.  
  - $a_2$ and $a_3$ are averaged across experts.
- **Defuzzification:**  
  - Converts fuzzy numbers into crisp values.  
  - The **center of gravity method** is used to obtain a single representative possibility value for each basic event.

---

### From Possibility to Probability

- **Distinction:**  
  - *Possibility* reflects expert judgment of what may happen (all potential opportunities).  
  - *Probability* requires evidence and reflects what will likely happen.
- **Conversion Formula (Onishawa, 1988):**  
  $$ P = 
  \begin{cases} 
  1 & \text{if } CP = 0 \\
  10^{-Z} & \text{if } CP \neq 0
  \end{cases} $$
  
  where
  
  $$ Z = \left(\frac{1}{CP} - 1\right)^{1/3} $$

  - Here, $CP$ is the defuzzified possibility value.
- This method generates probability values from expert-based possibility numbers, accounting for the difference between "may happen" and "will happen" concepts.

---

### Path and Scenario Probability Calculation

- There are **10 basic events** ($b_1$ to $b_{10}$) with quantified probabilities from different data sources.
- Each accident scenario (e.g., AS4) consists of **eight distinct paths**, each a combination of basic events.
- **Path Probability:**  
  - Calculated by multiplying the probabilities of each basic event in the path (assuming event independence).  
  - Reflects the likelihood of that particular accident path occurring.
- **Scenario Probability:**  
  - Sum of all path probabilities for the accident scenario.  
  - For AS4, total probability is approximately $$3.38 \times 10^{-6}$$.

---

### Key Insights

- **Quantifying accident paths requires integrating diverse data sources:** reliability data, historical failure records, and expert opinions.
- **Fuzzy logic offers a robust approach** to handle qualitative expert judgments and convert them into usable quantitative inputs.
- **Possibility and probability are fundamentally different:** Possibility is broader and less strict, while probability requires evidentiary support.
- **Aggregated expert opinion can be systematically combined** using trapezoidal fuzzy numbers and defuzzification.
- **Multiplying basic event probabilities to find path probabilities assumes independence**, which is a simplification but useful for comparative risk assessment.
- The approach prioritizes **comparative quantification over precise absolute values**, acknowledging model assumptions and simplifications.

---

### Quantitative Data Table: Example Basic Event Parameters and Probabilities

| Basic Event | Data Source          | Distribution Type | Parameters             | Probability (within 24 hr) | Notes                             |
|-------------|----------------------|-------------------|------------------------|----------------------------|----------------------------------|
| $b_1$       | Reliability Handbook | Lognormal         | $\mu$, $\sigma$        | *Not specified*            | Hypothetical example             |
| $b_2$       | Reliability Handbook | Exponential       | $\lambda$              | *Not specified*            | Hypothetical example             |
| $b_3$       | Historical Records   | Fitted Distribution| *Not specified*        | 0.39                       | Empirical data                   |
| $b_4$       | Historical Records   | Fitted Distribution| *Not specified*        | 0.14                       | Empirical data                   |
| $b_5$       | Historical Records   | Fitted Distribution| *Not specified*        | 0.39                       | Empirical data                   |
| $b_6$ to $b_{10}$ | Expert Opinion    | Linguistic (fuzzy) | Aggregated trapezoidal fuzzy numbers | Converted to probabilities via defuzzification and Onishawa formula | Transformed qualitative data |

---

### Conclusion

The lecture comprehensively demonstrates a **stepwise methodology for quantifying accident paths** in bow tie analysis:

- Identify basic events and their combinations forming accident scenarios.
- Use multiple data sources to estimate event probabilities.
- Handle expert uncertainty through fuzzy logic and defuzzification.
- Convert possibility values to probabilities for risk quantification.
- Compute path probabilities by combining basic event probabilities.
- Aggregate path probabilities to estimate the overall accident scenario probability.

This method enables meaningful **risk comparison across scenarios** despite assumptions and data uncertainties, supporting better-informed safety management decisions.

---

### References Cited

- Kumamoto and Henley (Reliability Engineering)
- Ericsson (Industrial Safety Engineering)
- Onishawa (1988) — Possibility to Probability Conversion Formula
- NPTEL Lecture Series on Industrial Safety Engineering
