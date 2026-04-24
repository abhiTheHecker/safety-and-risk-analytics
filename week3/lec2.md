[00:00:00]  
### Introduction to Missing Data Handling  
- The lecture focuses on **missing data handling** within the broader topic of **safety data quality assessment and pre-processing** (Module 3).  
- Content sources include the paper by Chima Jr. (2014) titled *A review of missing data handling methods in educational research* and other references.  
- Key concepts introduced:  
  - Missing data problem  
  - Types of missing data  
  - Handling missing data with examples  

[00:01:29]  
### Understanding Missing Data in Safety Datasets  
- Dataset structure: Rows represent **observations/cases**, columns represent **variables/attributes**.  
- Example dataset:  
  - First column: Incident path (10 documented paths).  
  - Second column: Incident causing mechanism (e.g., process-related, equipment-related, human-related, environment-related).  
  - Third column: Risk control system status, divided into **Preventive Risk Control System (PRCS)** and **Mitigative Risk Control System (MRCS)** with categories like inspection, maintenance, competency, operating procedures, emergency arrangements.  
  - Columns **P** and **C** represent **probability** and **consequence** of the incident path occurring, respectively. These are numeric but scored on a 0-10 scale (not 0 to 1).  
- Missing data indicated by **question marks or blanks** in the dataset, representing absence or invalid data entries.

[00:05:49]  
### Missing Data Patterns and Their Impact  
- Missingness pattern represented by a **binary matrix** where:  
  - 1 = observed data present  
  - 0 = missing data  
- For this dataset:  
  | Variable | Missing Values Count | Missing Present (0s) |
  |----------|---------------------|---------------------|
  | Incident Causing Mechanism (ICM) | 0 | No |
  | PRCS | 2 | Yes |
  | MRCS | 1 | Yes |
  | P (Probability) | 2 | Yes |
  | C (Consequence) | 3 | Yes |  
- **Consequences of missing data:**  
  - Loss of efficiency in data analysis  
  - Increased complexity in handling and interpretation  
  - Bias due to differences between complete and incomplete data subsets  
- Missing data may arise from a **different data generation process** than fully observed data, complicating analysis and assumptions.

[00:09:32]  
### Differentiating Missing Data from Zero Values  
- Important distinction:  
  - **Zero (0) values are valid observed data**, not missing data.  
  - Missing data is explicitly represented by blanks or question marks.  
  - Misinterpretation of zeros as missing values should be avoided.

[00:10:10]  
### Common Causes of Missing Data in Safety Research  
- Reasons for missing data include:  
  - Poor trial management or data collection follow-up  
  - Failure to fill questionnaires completely  
  - Leave study without apparent reason  
  - Inconsistency with other recorded data leading to deletion  
  - Misunderstanding or undervaluing certain data points  
  - Missing historical records or changes  
  - Non-response (total or item-specific)  
  - Non-coverage or incomplete sampling  
- Understanding the **source of missingness** is crucial, especially when working with secondary data sources.

[00:12:20]  
### Mechanisms of Missing Data Generation  
- Missing data is classified by its **missingness mechanism**, which affects how it can be handled. The three fundamental mechanisms are:  
  - **Missing Completely at Random (MCAR):** Missingness is unrelated to any data, observed or unobserved.  
  - **Missing at Random (MAR):** Missingness depends only on observed data, not on unobserved (missing) data.  
  - **Not Missing at Random (NMAR):** Missingness depends on unobserved data or has complex unknown dependencies.  
- These definitions are based on the probability of missingness, $P(R | Y_0, Y_m)$, where:  
  - $R$ is the indicator variable for missingness (1 if observed, 0 if missing)  
  - $Y_0$ is the observed data  
  - $Y_m$ is the missing data  
- The missing data vector $Y$ is partitioned into $Y_0$ and $Y_m$.

[00:15:36]  
### Formal Definition of Missing Data Types via Probability  
- **MCAR:**  
  $$P(R | Y_0, Y_m) = P(R)$$  
  Missingness is independent of observed and missing data.  
- **MAR:**  
  $$P(R | Y_0, Y_m) = P(R | Y_0)$$  
  Missingness depends only on observed data.  
- **NMAR:**  
  Missingness depends on missing data itself or unobserved factors, so no simplification applies.

[00:21:13]  
### Examples Illustrating Missing Data Mechanisms  
- MCAR example: Computer malfunction causing data loss—random and unrelated to data values.  
- MAR example: Survey participants over a certain age refuse to answer a question; age is observed, so missingness depends on observed data.  
- NMAR example: Organizations withholding critical incident path data due to social perception—missingness depends on unobserved factors or the missing values themselves.

[00:23:25]  
### Guidelines for Handling Missing Data Based on Missingness Types  
| Missingness Type | Recommended Handling | Notes |
|------------------|---------------------|-------|
| MCAR | List-wise deletion (remove incomplete cases) if sample size and power permit | Deletion does not bias results under MCAR |
| MAR | List-wise deletion if sample remains representative after deletion; otherwise imputation | Imputation methods needed if deletion affects power |
| NMAR | Model missing data mechanism explicitly in estimation process | Standard deletion or imputation methods may fail |

- **Power of hypothesis tests** must be evaluated to decide if deletion is acceptable. Power relates to the probability of correctly rejecting a false null hypothesis and avoiding errors (Type I and II).

[00:28:44]  
### Missing Data Handling Methods Overview  
- Two broad categories:  
  1. **Deletion Methods**  
     - **List-wise deletion:** Remove entire cases with any missing value.  
     - **Pairwise deletion:** Use all available data pairs for analysis; cases deleted only when missingness affects the variables considered.  
  2. **Imputation Methods**  
     - Replace missing values with estimated or plausible values.  

- Deletion methods are appropriate if missingness is MCAR/MAR and missing data is limited.  
- Imputation methods become necessary when deletion leads to loss of representativeness or statistical power.

[00:29:32]  
### Details on Deletion Methods  
- **List-wise deletion:**  
  - Analyze only cases with complete data on all variables.  
  - Can cause substantial data loss if missingness is common.  
- **Pairwise deletion:**  
  - Use all cases that have data for the specific variables analyzed.  
  - Preserves more data but can complicate analysis due to varying sample sizes per test.  
- Example from dataset:  
  - Several incident paths missing data in either $P$ or $C$ columns would be deleted under list-wise deletion, reducing the usable sample size.

[00:31:40]  
### Imputation Methods for Missing Data  
| Imputation Method | Description | Applicability & Notes |
|-------------------|-------------|----------------------|
| Mean Imputation | Replace missing values with mean of observed values for that variable | Simple; works best under MCAR |
| Zero Imputation | Assign zero based on logical justification (e.g., low consequence for high probability events) | Requires domain knowledge |
| Regression Imputation | Predict missing values using regression on other variables with complete data | Suitable for numeric data |
| Expectation-Maximization (EM) Algorithm | Iterative estimation maximizing likelihood of data with missingness | Effective but computationally intensive |
| Multiple Imputation | Generate multiple complete datasets via simulation; combine results to capture variability | Robust but laborious |
| Hot Deck Imputation | Impute missing value by matching similar cases based on other variables | Relies on identifying similar cases |
| Dummy Variable Adjustment | Create indicator variables for missingness and include in analysis | Helps model missingness explicitly |
| Single Random Imputation | Combines regression and multiple imputation by randomly drawing predicted values from residuals | Balances advantages of both methods |

[00:36:05]  
### Example of Regression Imputation  
- Suppose variables $Y$, $X_1$, and $X_2$ where $Y$ has missing values.  
- Fit regression:  
  $$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \epsilon$$  
- Predict missing $Y$ values using observed $X_1$, $X_2$ and regression coefficients.  
- Replace missing $Y$ values with predicted values.

[00:37:40]  
### Expectation-Maximization (EM) Algorithm  
- Iterative process:  
  1. Initialize missing data with starting values.  
  2. Expectation step: Estimate expected values based on current data.  
  3. Maximization step: Maximize likelihood to update parameters.  
  4. Repeat until convergence (no further improvement).  
- Suitable for complex missing data patterns and maximum likelihood estimation.

[00:38:53]  
### Hot Deck Imputation Explained  
- For a missing value in a variable, find a "similar" case(s) based on other attributes.  
- Use the value from the matched case to impute the missing data.  
- Example from dataset:  
  - Missing MRCS value for an incident path matched with equipment-related cases having emergency arrangements, then imputed accordingly.

[00:41:05]  
### Dummy Variable Adjustment  
- For variables with missing data, create a corresponding dummy variable indicating presence (1) or absence (0) of data.  
- Use both original and dummy variables in subsequent analysis.  
- Helps model the missingness effect explicitly, improving model robustness.

[00:42:25]  
### Single Random Imputation  
- Combination of regression imputation and multiple imputation:  
  - Perform regression to estimate missing values.  
  - Randomly draw predicted values from residual distribution to reflect uncertainty.  
- Provides a balance between bias and variance, capturing data variability better than mean or regression imputation alone.

[00:43:43]  
### Summary and Key Takeaways  
- **Missing data is inevitable** in large datasets and significantly impacts analysis quality.  
- Understanding **missingness mechanisms (MCAR, MAR, NMAR)** guides appropriate handling strategies.  
- **Deletion methods** are simple but only suitable under MCAR or when sample size remains adequate.  
- **Imputation methods** provide more sophisticated solutions, especially under MAR or when deletion causes bias or loss of power.  
- NMAR requires modeling missingness within the estimation process for valid inference.  
- The choice of method depends on data characteristics, missingness pattern, and domain knowledge.  
- Practical application involves iterative evaluation of missing data impact on hypothesis testing power and model validity.

[00:44:26]  
### References  
- The lecture draws heavily on:  
  - Chima Jr. (2014) *A review of missing data handling methods in educational research*  
  - Other relevant academic sources and literature on missing data methods.

[00:45:07]  
### Conclusion  
- This lecture provided a comprehensive overview of missing data handling in safety and risk analytics, covering:  
  - Missing data definitions and patterns  
  - Missingness mechanisms with formal probabilistic definitions  
  - Practical examples and implications  
  - Detailed methodologies for deletion and imputation techniques  
- Understanding and applying these methods is crucial for **robust safety data analysis and risk modeling**.  
- The session encourages further exploration of advanced imputation techniques and domain-specific adaptations.  
- The lecturer expressed gratitude for engagement and attention.
