### Summary of Lecture 41: Classification and Regression Tree (CART) – A Case Study on Underground Coal Mine Injury Severity

This lecture presents a **real-world case study** applying Classification and Regression Tree (CART) methodology to analyze injury severity in underground coal mines. The data originate from an actual coal mining plant operating with three shifts per day, six days a week, and an average daily production of 100 metric tons. The workforce consisted of approximately 920 personnel. The study focuses on understanding and predicting injury severity using CART and evaluating the importance of various predictor variables.

---

### Case Description and Data Overview

- The dataset consists of **224 manually reviewed injury records** from underground coal mines.
- Records contain detailed information on:
  - **Severity of injury** (actual and potential)
  - Date and time of incident
  - Name and job designation of injured personnel
  - Activity at the time of injury
  - Body parts injured
  - Medium or hazard causing injury
  - Cause attributes (person, system, or system-person interaction)

- The mining industry maintains **robust incident recording schemes** to track accident causes and severity, facilitating safety improvements over time.
- The study builds upon prior work (Kanjori Atoll, 2010, *Applied Ergonomics*) but uses a larger dataset and advanced machine learning techniques like CART, which were less common at the time of the original research.

---

### Objectives of the Study

- **Predict injury severity categories** based on recorded variables.
- **Understand the relative importance** of predictor variables influencing injury severity.
- The model aims to classify injury severity into three categories: **first aid, minor, and near miss**.

---

### Key Variables and Their Role

| Variable                  | Description                                           | Number of Categories |
|---------------------------|-------------------------------------------------------|---------------------|
| Severity                  | Actual injury severity (first aid, minor, near miss)  | 3                   |
| Job Designation           | Occupation of injured worker (e.g., dealer, loader)   | 6                   |
| Risk Level                | Injury potential risk level at time of incident       | 3                   |
| Activity                  | Task during injury (maintenance, operation, travel)   | *Not specified*     |
| Body Parts                | Injured body parts (head, toe, etc.)                   | 4                   |
| Hazard                    | Type of hazard (ground, machinery, material-related)  | *Not specified*     |
| Cause Attributes          | Source of accident cause (person, system, interaction)| *Not specified*     |

- A **derived variable**, cause attribute, classifies accident causes into:
  - Person responsible (victim)
  - System responsible (co-worker or system failure)
  - Person-system interaction

---

### CART Model Development and Data Preparation

- Original 224 records were **bootstrapped to 500 observations** to improve machine learning performance.
- Dataset split into:
  - **Training set**: 403 observations (approximately 75%)
  - **Test set**: 97 observations (approximately 25%)
- CART uses **binary splitting** and impurity measures (entropy, Gini index, misclassification error) to grow the classification tree.
- The model development revealed that:
  - **Body parts injured** was the **most important variable** for splitting.
  - Followed by **job designation**, **risk level**, and **cause attribute**.
  - Some variables such as activity and medium of injury did not appear in the final splits due to binary splitting complexity and variable categorization.

---

### CART Model Insights and Results

- **Variable Importance Scores (relative to body parts as 100%)**

| Variable         | Importance Score (%) | Interpretation                                     |
|------------------|---------------------|--------------------------------------------------|
| Body Parts       | 100                 | Greatest impact on injury severity prediction    |
| Job Designation  | 43                  | Significant but less than body parts             |
| Risk Level       | 19.3                | Moderate influence                                |
| Cause Attribute  | 6.4                 | Minor but relevant                                |
| Activity & Medium| *Not included*       | Not selected in tree splits (may show effect upon recategorization) |

- Confusion matrix results indicated:
  - **Overall accuracy:** ~63.9%
  - **Minor injury classification accuracy:** ~85.7%
  - **Near miss classification accuracy:** 100%
  - **First aid classification accuracy:** ~53%
- The model shows reasonable predictive power but requires domain-specific preprocessing, variable recoding, and expert input to improve classification accuracy.

---

### Practical Conclusions and Recommendations

- **Body parts injured** is the **key predictor** for injury severity, underscoring the importance of protective measures for vulnerable body parts such as the head.
- **Job designation** differentiation suggests certain occupations face higher injury severity risks.
- Injury potential (risk level) has a predictive role but is less influential than body parts or job designation.
- **Binary branching CART models have limitations**:
  - Some variables may be excluded due to splitting criteria.
  - Recategorization of variables could improve model performance and insight extraction.
- The study highlights the utility of CART in mining safety analytics but recommends combining it with other machine learning algorithms (logistic regression, SVM) and domain knowledge for enhanced outcomes.
- The approach and findings are applicable beyond mining to other industrial safety and risk assessment domains.

---

### Key Insights

- **CART effectively identifies important predictors** and offers classification rules for injury severity in underground coal mines.
- Injury severity depends heavily on **which body part is affected**, reaffirming the need for targeted safety interventions.
- Predictive models built on historical injury data can guide **risk control and accident prevention strategies**.
- Despite moderate accuracy, the model provides **valuable insights for practical safety improvements**.
- The case study exemplifies how **machine learning can augment traditional safety analytics** in hazardous industries.

---

### References

- Kanjori Atoll, 2010, *Applied Ergonomics* (Original PhD work and publication referenced)
- The lecture encourages exploring additional machine learning techniques and applying the methodology to other domains.

---

This comprehensive lecture demonstrates the practical application of CART in mining safety, emphasizing **data-driven injury severity prediction** and the importance of **variable selection and preprocessing** for effective model building.
