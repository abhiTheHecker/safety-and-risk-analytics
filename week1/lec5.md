### Summary of Quantitative Risk Assessment Lecture

This lecture, part of a Safety and Risk Analytics course, focuses on the **quantitative approaches to risk assessment**, emphasizing how to **numerically quantify risk** rather than relying on qualitative descriptions. The key content covers the definition of risk, risk parameters, risk distribution, and advanced concepts like prior, evidence, and posterior distributions in risk quantification. The lecture also highlights the use of **Monte Carlo simulation** and Bayesian updating in safety analytics.

---

### Key Concepts and Definitions

- **Risk Quantification**: Moving beyond qualitative terms (e.g., "low probability, high severity") to numerical values that allow arithmetic operations, such as calculating expected loss:
  
  $$
  \text{Expected Loss} = \text{Probability} \times \text{Consequence}
  $$

- **Point Estimate vs. Interval Estimate**:
  - Point estimate: Single numeric value (e.g., probability = 0.5, consequence = 10,000, expected loss = 5,000).
  - Interval estimate: Recognizes uncertainty and variability, representing risk as a **probability distribution** rather than a single value.

- **Risk Distribution**: Risk is not fixed but varies within a range, modeled by probability distributions to capture uncertainty and variability.

- **ALARP Principle**: "As Low As Reasonably Practicable" - a decision framework to reduce risk to an acceptable or tolerable level.

---

### Risk Quantification Parameters and Data Sources

- Risk parameters include:
  - Probability of failure or incident occurrence.
  - Consequence or loss (monetary, health, environmental, etc.).
  - Detectability and other factors (not detailed here).

- Data sources:
  - Manufacturer’s prior data (failure distributions, mean failure time, standard deviation).
  - Experimental or accelerated life testing data.
  - Maintenance and operational evidence (incident reports, audit data).
  - Expert opinions, especially when data are scarce or unreliable.

---

### Three Situations in Risk Quantification

| Situation | Prior Distribution | Evidence (Recent Data) | Approach to Quantification |
|-----------|--------------------|-----------------------|----------------------------|
| 1. Unknown Unknown | Unknown | Not Available | Rely on expert opinion to build probability distributions |
| 2. Unknown Prior, Known Evidence | Unknown | Available | Use evidence-based data (incident reports, maintenance data) to estimate distributions |
| 3. Known Prior and Known Evidence | Known | Available | Use Bayesian updating to combine prior knowledge with evidence to form posterior distributions |

- **Prior Distribution**: Initial knowledge about failure probabilities, often from manufacturer data.
- **Evidence**: Actual operational or incident data collected over time.
- **Posterior Distribution**: Updated probability distribution obtained by combining prior and evidence using **Bayes’ theorem**:

  $$
  \text{Posterior} \propto \text{Prior} \times \text{Likelihood (Evidence)}
  $$

---

### Quantification Process Using Expert Opinion

- When prior or evidence is unavailable, use expert elicitation:
  - Gather opinions from $k$ experts on probability of incident paths and loss magnitudes.
  - Each expert provides different values, creating a distribution rather than a single value.
  - Loss categories include production loss, asset loss, human health & safety loss, environmental loss, and intangible losses such as branding and knowledge loss.
  
- Resulting probability distributions of both incident occurrence and consequence are combined to form a **risk distribution** using **Monte Carlo simulation**:
  
  - This method simulates many scenarios by sampling from the distributions of probability and consequence, producing a distribution of possible risk outcomes.
  - This approach captures uncertainty and variability, unlike simple point multiplication.

---

### Data-Driven Quantification with Known Evidence

- Evidence-based quantification uses data such as:
  - Incident reports (number of incidents, time between occurrences).
  - Observation or audit reports.
  
- Two ways to handle incident data:
  - **Time between occurrences ($t$):** Continuous variable representing intervals between incidents.
  - **Number of occurrences per time period:** Discrete variable counting incidents in fixed intervals.

- Consequences are calculated for each incident or time period, enabling estimation of probability and consequence distributions directly from data.

---

### Combined Bayesian Approach (Prior + Evidence)

- When both prior and evidence are known:
  - Update prior distributions with evidence data to form posterior distributions of incident probability.
  - Consequence distribution is typically derived from evidence data; prior for consequence is *optional*.
  - Multiply posterior probability distribution by consequence distribution via Monte Carlo simulation to obtain risk distribution.

---

### Importance of Risk Distribution over Point Estimates

- Point estimates do not capture the natural variability and uncertainty in risk.
- Risk can vary widely; distributions provide a fuller picture, enabling better risk-based decision-making.
- Using cumulative distribution functions (CDFs), decision-makers can assess probabilities of risk exceeding given thresholds.
- Confidence bands on risk curves express uncertainty, crucial for regulatory and operational decisions.

---

### Risk Zones and Decision Framework

- Risk results are classified into three zones:
  - **Intolerable Zone:** Risk too high, immediate action needed.
  - **Tolerable Zone:** Risk is acceptable if further reduction is impractical.
  - **Acceptable Zone:** Risk is sufficiently low.
  
- The ALARP principle guides reducing risk to the tolerable or acceptable zones through control measures.

---

### References and Further Reading

- Papers on:
  - Overall consequence modeling in chemical industries (Journal of Hazardous Materials).
  - Use of Monte Carlo simulation in accident analysis and prevention.
  - Integrated approaches combining fuzzy set theory and Monte Carlo simulation.

---

### Key Takeaways

- **Quantitative risk assessment requires numerical probability and consequence data, ideally represented as probability distributions rather than point values.**
- **Expert opinion plays a critical role when empirical data or prior distributions are unavailable.**
- **Bayesian updating effectively combines prior knowledge with new evidence to refine risk estimates.**
- **Monte Carlo simulation is essential for combining probabilistic distributions of risk parameters to produce a realistic risk distribution.**
- **Understanding risk distributions, uncertainty, and variability is fundamental for informed, risk-based decision making aligned with ALARP principles.**

---

This lecture forms the foundation for subsequent modules on risk analytics and data treatment, emphasizing the transition from qualitative to quantitative safety and risk management.
