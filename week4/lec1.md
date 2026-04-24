### Summary of Video Content: Probability Distributions in Safety and Risk Analytics

This lecture, part of a safety and risk analytics course (Module 4: Descriptive Safety Analytics), focuses on **probability distributions** relevant to modeling incident occurrences and their timing. The discussion spans foundational concepts of probability, discrete and continuous distributions, parameter estimation, data fitting techniques, and hypothesis testing using real-world incident data.

---

### Key Concepts and Highlights

- **Context and Objective:**
  - The lecture addresses how to **fit probability distributions to observed data** related to safety incidents.
  - Two types of data are emphasized:
    - **Time between occurrences (continuous data)**
    - **Number of occurrences per time unit (discrete data)**
  - Examples are drawn from incident data categorized by types and time intervals.

- **Basic Probability Theory:**
  - Probability is defined as a real-valued function $p$ on events, ranging from 0 to 1.
  - Two main probability interpretations:
    - **Frequentist approach:** Probability as the ratio of favorable outcomes to total outcomes.
    - **Bayesian approach:** Conditional probability, with Bayes’ theorem used to update probabilities given new information.
  - Conditional probability formula:
    $$
    P(A|B) = \frac{P(A \cap B)}{P(B)}
    $$
  - Bayesian inference concepts like prior, likelihood, and posterior probabilities are introduced, important for classification tasks.

- **Random Variables and Distributions:**
  - A **random variable** $X$ can be:
    - **Discrete:** Takes countable values; described by Probability Mass Function (PMF).
    - **Continuous:** Takes values in an interval; described by Probability Density Function (PDF).
  - Key parameters of distributions:
    - Mean ($\mu$)
    - Variance ($\sigma^2$)
  - Formulas for mean and variance:
    - Discrete:
      $$
      \mu = \sum x_i p(x_i), \quad \sigma^2 = \sum (x_i - \mu)^2 p(x_i)
      $$
    - Continuous:
      $$
      \mu = \int x f(x) dx, \quad \sigma^2 = \int (x - \mu)^2 f(x) dx
      $$

- **Discrete Probability Distributions Covered:**
  - **Poisson distribution:**
    - Models count of events in fixed intervals.
    - Parameter: $\lambda$ (mean number of events).
    - PMF:
      $$
      P(X = x) = \frac{e^{-\lambda} \lambda^x}{x!}
      $$
    - Property: mean = variance = $\lambda$.
  - **Negative Binomial distribution:**
    - Models number of successes in a sequence of independent trials.
    - Parameter: $p$ (success probability).
    - Used when data is overdispersed relative to Poisson.

- **Continuous Probability Distributions Covered:**
  - **Exponential distribution:**
    - Models time between events.
    - Parameter: $\lambda$ (rate).
    - CDF:
      $$
      F(t) = 1 - e^{-\lambda t}
      $$
    - PDF:
      $$
      f(t) = \lambda e^{-\lambda t}
      $$
    - Mean and variance:
      $$
      E[T] = \frac{1}{\lambda}, \quad Var(T) = \frac{1}{\lambda^2}
      $$
  - **Weibull distribution:**
    - Two-parameter model: $\eta$ (scale, characteristic life) and $\beta$ (shape).
    - CDF:
      $$
      F(t) = 1 - e^{-(t/\eta)^\beta}
      $$
    - PDF:
      $$
      f(t) = \frac{\beta}{\eta} \left(\frac{t}{\eta}\right)^{\beta - 1} e^{-(t/\eta)^\beta}
      $$
    - Widely used in reliability analysis.

---

### Data Fitting and Hypothesis Testing

- **Data Preparation:**
  - Incident timing data must be sorted in ascending order before fitting.
  - Two types of incident data examples:
    - Time between occurrences of a specific incident.
    - Number of incidents per month over 21 months.

- **Fitting Distributions Using R:**
  - R code (developed by the lecturer) is provided to:
    - Fit data to distributions (exponential, Weibull, Poisson, negative binomial).
    - Compute parameters.
    - Perform goodness-of-fit tests.
    - Generate diagnostic plots: histogram, empirical vs theoretical CDF, QQ plot, PP plot.

- **Goodness-of-Fit Testing:**
  - **Anderson-Darling test** used for continuous distributions.
    - Null hypothesis: data follows the specified distribution.
    - Example results:
      - Exponential fit: $\lambda = 0.0206$, p-value = 0.0893 (marginally fail to reject null → reasonable fit).
      - Weibull fit: p-value = 0.1266 (better fit than exponential).
  - **Dispersion test** used for Poisson fit in discrete data.
    - Null hypothesis: mean = variance (property of Poisson).
    - Example: Test rejects Poisson fit (p < 0.05).
  - Negative binomial distribution tested as alternative:
    - p-value = 0.6714 → fail to reject null hypothesis → fits data well.

- **Visual Diagnostics:**
  - QQ plots should show points roughly along the line $y = x$.
  - PP plots compare empirical and theoretical probabilities.
  - Empirical vs theoretical CDF overlays also inform fit quality.
  - Minor deviations expected in real-world data; statistical tests provide quantitative confirmation.

---

### Summary Table of Distributions and Parameters

| Distribution           | Type       | Parameters                 | Mean ($E[X]$)             | Variance ($Var(X)$)           | Typical Use Case                    |
|------------------------|------------|----------------------------|---------------------------|-------------------------------|-----------------------------------|
| Exponential            | Continuous | $\lambda$ (rate)            | $1 / \lambda$             | $1 / \lambda^2$                | Time between events                |
| Weibull (2-param)      | Continuous | $\eta$ (scale), $\beta$ (shape) | *Formula depends on params* | *Formula depends on params*     | Reliability, lifetime modeling    |
| Poisson                | Discrete   | $\lambda$ (rate)            | $\lambda$                 | $\lambda$                     | Count of events in interval       |
| Negative Binomial      | Discrete   | $p$ (success probability)   | Depends on params         | Depends on params             | Overdispersed count data          |

---

### Core Takeaways

- **Probability distributions are fundamental to modeling safety incidents**, capturing both timing and frequency aspects.
- **Correct identification and fitting of distributions enable risk quantification** such as estimating probabilities of incident occurrence.
- **Exponential and Weibull distributions are key continuous models** for time-based data in reliability and safety.
- **Poisson and Negative Binomial distributions are primary discrete models** for count data, with mean-variance relationships guiding model choice.
- **Statistical tests (Anderson-Darling, dispersion test) and visualization (QQ, PP plots) are essential to validate model fit**.
- Real-world incident data may not perfectly fit ideal models; **model acceptance depends on both quantitative and visual evidence**.
- The lecture emphasizes **practical application with R programming for distribution fitting and testing**, encouraging hands-on learning.

---

### Additional Notes

- Certain theoretical aspects like **censoring** and **three-parameter Weibull** distributions are acknowledged but not covered.
- The lecturer encourages consulting external resources for in-depth understanding of statistical tests and distribution theory.
- R code is proprietary to the lecturer’s development and requires troubleshooting if errors arise.

---

This comprehensive overview captures the essential content, concepts, and practical applications described in the lecture on probability distributions within safety and risk analytics.
