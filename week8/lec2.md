### Summary of Lecture on Logistic Regression (Lecture 38)

This lecture provides a detailed explanation of **logistic regression**, its place within the **generalized linear model (GLM)** framework, and its application in **predictive safety and risk analytics**. The lecture covers foundational concepts, mathematical formulation, parameter estimation, model interpretation, evaluation, and variants of logistic regression.

---

### Key Concepts and Structure

- **Logistic Regression Overview**  
  - Primarily used for **classification problems** where the dependent variable ($y$) is **categorical**.  
  - Can be used for **binary classification** (two classes) or extended to **multiclass classification** (polytomous and ordinal logistic regression).  
  - Falls under supervised learning in predictive analytics.

- **Generalized Linear Model (GLM)**  
  Logistic regression is a special case of GLM, which models the relationship between a dependent variable $y$ and predictors $x$ via a **link function**. GLM is flexible to handle both **normal** and **non-normal** distributions of $y$.

  GLM consists of three components:  
  1. **Random component:** Distribution of $y$ (e.g., normal, binomial, Poisson).  
  2. **Systematic component:** Linear predictor $\eta = X\beta$, where $X$ is the matrix of predictors and $\beta$ is the vector of coefficients.  
  3. **Link function:** Connects the mean of $y$ ($\mu$) to the linear predictor:  
     $$ g(\mu) = \eta = X\beta $$

- **Distributions and Link Functions in GLM**  
  | Distribution Type       | Nature of $y$                  | Link Function $g(\mu)$                              |
  |------------------------|------------------------------|----------------------------------------------------|
  | Normal                 | Continuous                   | Identity: $g(\mu) = \mu$                            |
  | Binomial (Binary $y$)  | Binary (0/1)                 | Logistic: $g(\mu) = \log\left(\frac{\pi}{1-\pi}\right)$ where $\pi = P(y=1)$ |
  | Poisson                | Count data                   | Logarithmic: $g(\mu) = \log(\mu)$                   |
  | Negative Binomial      | Overdispersed count data      | *Not specified*                                     |

---

### Logistic Regression Model Formulation

- For binary classification, the dependent variable $y \in \{0,1\}$.  
- The **logistic link function** transforms the probability $\pi_i = P(y_i=1)$:  
  $$ \eta_i = \log\left(\frac{\pi_i}{1 - \pi_i}\right) = X_i^T \beta $$
- Solving for $\pi_i$:  
  $$ \pi_i = \frac{e^{X_i^T \beta}}{1 + e^{X_i^T \beta}} $$
- Here, $X_i$ is the vector of predictor variables, which can be continuous or categorical, and $\beta$ is the coefficient vector.

---

### Parameter Estimation

- Parameters $\beta$ are estimated using **Maximum Likelihood Estimation (MLE)**.  
- The likelihood function is constructed based on the logistic probability model for all $n$ independent observations.  
- No closed-form solution for $\beta$; numerical methods like **Newton-Raphson** or other optimization algorithms are used.

---

### Interpretation of Coefficients and Odds Ratios

- The **odds** of the event $y=1$ is:  
  $$ \text{Odds} = \frac{\pi}{1-\pi} = e^{X^T \beta} $$
- The **odds ratio (OR)** for a one-unit increase in predictor $x_j$ is:  
  $$ OR_j = e^{\beta_j} $$
- Interpretation:  
  - If $\beta_j = 0$, predictor $x_j$ has **no effect** on odds.  
  - If $\beta_j > 0$, odds of $y=1$ **increase** with $x_j$.  
  - If $\beta_j < 0$, odds of $y=1$ **decrease**, increasing odds of $y=0$.

---

### Model Evaluation and Hypothesis Testing

- **Testing individual predictors:**  
  - Null hypothesis $H_0: \beta_j = 0$ vs. alternative $H_a: \beta_j \neq 0$.  
  - Test statistics: **Wald test** or **Z-test**, both relying on estimated coefficients and their standard errors.  
  - Significance helps identify important predictors.

- **Model fit testing:**  
  - Use goodness-of-fit tests such as **Pearson chi-square** or **deviance (likelihood ratio) tests**.  
  - Null hypothesis: model fits the data well.  
  - A **large p-value** indicates good fit; **small p-value** indicates poor fit.

---

### Predictive Performance and Confusion Matrix

- When applying the model to test data, predictions can be evaluated using a **confusion matrix**:  

  | Actual \ Predicted | Positive (Yes) | Negative (No) |
  |--------------------|----------------|---------------|
  | Positive (Yes)     | True Positive  | False Negative|
  | Negative (No)      | False Positive | True Negative |

- Common performance metrics derived from confusion matrix:  
  - **Accuracy:** $\frac{TP + TN}{Total}$  
  - **Precision:** $\frac{TP}{TP + FP}$  
  - **Recall (Sensitivity):** $\frac{TP}{TP + FN}$  
  - **Specificity:** $\frac{TN}{TN + FP}$  
- Values range from 0 to 1, with values closer to 1 indicating better performance.

---

### Variants of Logistic Regression

- **Binary Logistic Regression:** Two-class outcomes ($y=0$ or $1$).  
- **Polytomous (Multinomial) Logistic Regression:** For more than two **unordered** classes (e.g., types of accidents: dual mandax, fall from hydraulic axis).  
- **Ordinal Logistic Regression:** For more than two **ordered** classes (e.g., risk levels: low, medium, high).

---

### Additional Notes

- Logistic regression outputs **probabilities** for each class, which can be thresholded (commonly at 0.5) to assign class labels.  
- Threshold selection can vary when more than two classes exist.  
- Model validation via **training and testing datasets** is crucial to assess generalizability and predictive accuracy.  
- Logistic regression remains a cornerstone method in **machine learning classification tasks** due to its interpretability and effectiveness.

---

### Core Mathematical Relations

- Logistic function:  
  $$ \pi = \frac{e^{X^T \beta}}{1 + e^{X^T \beta}} $$
- Log-odds link function:  
  $$ \log\left(\frac{\pi}{1-\pi}\right) = X^T \beta $$
- Odds ratio for predictor $x_j$:  
  $$ OR_j = e^{\beta_j} $$

---

### References and Final Remarks

- The lecture emphasizes the importance of understanding the GLM framework to appreciate logistic regression's flexibility.  
- Parameter estimation and model evaluation are crucial for reliable inference and prediction.  
- Logistic regression is widely applicable in predictive analytics, especially in safety and risk-related classification problems.  
- Variants exist to handle different response variable structures, expanding logistic regression's applicability.

---

**End of Summary**
