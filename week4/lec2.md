### Summary of Lecture 18: Sample and Statistics in Descriptive Safety Analytics

This lecture provides a comprehensive overview of **sample and statistics concepts** within the framework of **descriptive safety analytics**, focusing on both **numerical** and **categorical data**. The discussion covers foundational terminology, data summarization techniques, and basic inferential ideas relevant to safety performance evaluation.

---

### Core Concepts

#### Population, Sample, and Sampling
- **Population**: The complete set of elements or measurements pertaining to a system, process, or facility within defined boundaries (space, time, or both). For example, the **safety performance of all workers in a department over one year** constitutes a population.
- **Sample**: A **representative subset** of the population selected to reflect the general characteristics of the population. A sample must maintain the diversity of the population (e.g., age groups, job types) to be valid.
- **Sampling**: The **process of collecting a representative sample**. Scientific sampling methods include:
  - **Random sampling**: Every element has an equal probability of selection, minimizing bias.
  - **Stratified sampling**: Population divided into strata, then samples collected randomly within each stratum.
  - **Convenience sampling**: *Not typically representative; generally discouraged in statistics.*

#### Statistics vs. Parameters
- **Parameter**: A fixed aggregate measure that describes a population (e.g., population mean $\mu$, population variance $\sigma^2$).
- **Statistic**: A measure computed from a sample (e.g., sample mean $\bar{y}$, sample variance $s^2$). Sample statistics are **random variables** and vary between samples.
- **Statistical Inference**: Drawing conclusions about population parameters based on sample statistics.

---

### Descriptive Statistics for Numerical Data

- **Variable $y$**: Represents a numeric measure such as safety performance.
- **Sample size**: Denoted by $n$ with observations $y_1, y_2, \ldots, y_n$.
- **Range**: Difference between maximum and minimum values.
- **Central Tendency Measures**:
  - **Mean ($\bar{y}$)**: Average of observations,
    $$\bar{y} = \frac{1}{n} \sum_{i=1}^n y_i$$
  - **Median**: Middle value dividing data into two equal halves.
  - **Mode**: Most frequently occurring value or value range.
- **Variability Measures**:
  - **Five-number summary**: Minimum, first quartile ($Q_1$), median ($Q_2$), third quartile ($Q_3$), maximum.
  - **Interquartile Range (IQR)**:
    $$IQR = Q_3 - Q_1$$
  - **Sample variance ($s^2$)**:
    $$s^2 = \frac{1}{n-1} \sum_{i=1}^n (y_i - \bar{y})^2$$
  - **Sample standard deviation ($s$)**: Square root of sample variance.
  
- Example: Time between incident occurrences (measured in hours) with:
  - Mean = 48.523
  - Median = 35.454
  - Mode = 3
  - Variance = 46
  - Five-number summary showing a wide range and interquartile spread.
  
  Interpretation: The difference between mean and median indicates **skewness**, implying the data is not symmetric.

---

### Descriptive Statistics for Categorical Data

- Categorical data involves **qualitative variables** with distinct categories (e.g., types of incidents, risk control systems).
- **Contingency tables (cross-tabulation)** summarize joint frequencies of two or more categorical variables.

| Example: Incident Type (4 categories) vs. Risk Control System (4 categories) |  |
|---|---|
| Frequency counts $n_{ij}$ for category $i$ in incident and $j$ in control system | Counts of observations in each cell |

- **Marginal totals**: Row sums $(n_{i+})$ and column sums $(n_{+j})$ representing distributions for each categorical variable independently.
- **Proportions**: Frequency divided by total observations $n$ gives relative frequency or probability estimates.
  
  $$\text{Proportion}_{ij} = \frac{n_{ij}}{n}$$

- **Probabilities**:
  - Marginal probabilities: $P(X=i) = \frac{n_{i+}}{n}$, $P(Y=j) = \frac{n_{+j}}{n}$
  - Joint probabilities: $P(X=i, Y=j) = \frac{n_{ij}}{n}$
  - Independence: Joint probability equals the product of marginal probabilities if variables are independent.

---

### Measures for 2x2 Contingency Tables

- **Difference of proportions**:
  $$\Delta = \pi_1 - \pi_2$$
  where $\pi_i$ is the proportion of success in group $i$.
  
  *Limitation*: Difference of proportions can be misleading when probabilities are close or low.

- **Relative risk (Risk Ratio)**:
  $$RR = \frac{\pi_1}{\pi_2}$$
  Provides a more intuitive comparison of risks between groups.

- **Odds and Odds Ratio**:
  - Odds for group $i$:
    $$\omega_i = \frac{\pi_i}{1 - \pi_i}$$
  - Odds ratio (OR) comparing two groups:
    $$OR = \frac{\omega_1}{\omega_2} = \frac{\pi_1/(1-\pi_1)}{\pi_2/(1-\pi_2)}$$
    
  The **odds ratio is a powerful measure** in risk assessment, especially useful in logistic regression contexts and comparing effectiveness (e.g., different inspection types or locations).

---

### Additional Notes on Categorical Data Analysis

- Partial tables and multi-way contingency tables can handle more than two categorical variables.
- Descriptive analytics on categorical data includes frequencies, proportions, marginal totals, joint distributions, and measures of association.
- Understanding cross-tabulations and their graphical representations is crucial for interpreting safety data patterns.
- Recommended reading: *"Aggarwal's Categorical Data Analysis"* for advanced topics.

---

### Key Insights

- **Representative sampling** is crucial to valid descriptive and inferential statistics in safety analytics.
- **Sample statistics estimate population parameters but vary between samples**, so understanding variability is essential.
- **Numerical data summary** requires measures of central tendency and variability to capture data distribution features.
- **Categorical data analysis relies heavily on contingency tables and probability concepts** to understand relationships between categories.
- **Odds ratio and relative risk provide meaningful comparisons in 2x2 contingency tables**, often preferred over simple difference of proportions.
- Descriptive statistics form the **foundation for more advanced risk analytics and modeling techniques**.

---

### References Mentioned

| Reference Type | Title / Author / Notes |
|----------------|-----------------------|
| Book | *Aggarwal's Categorical Data Analysis* – Recommended for deep understanding of categorical data methods. |
| Book | *Montgomery's Design and Analysis of Experiments* – Recommended for numerical variable statistics and experimental design. |

---

This lecture lays the foundational understanding of **descriptive analytics in safety and risk contexts**, highlighting the importance of proper sampling, data summarization, and categorical data analysis for meaningful safety performance insights.
