### Summary: Classification and Regression Tree (CART) Case Study on Injury Severity in Underground Coal Mines

This lecture presents a **real-world case study** applying the **Classification and Regression Tree (CART)** method to analyze injury severity data from an underground coal mine. The study is part of predictive safety and risk analytics, focusing on how various factors influence injury severity and how CART can predict injury severity categories effectively.

---

### Case Description and Data Overview

- The data originates from a **real underground coal mine** operating three shifts a day, six days a week, with approximately 920 workers and an average daily production of 100 metric tons.
- The dataset includes **224 manually reviewed injury records**, later bootstrapped to 500 observations for machine learning purposes.
- Each injury record contains:
  - Severity of actual and potential injury
  - Date and time of incident
  - Name and job designation of injured personnel
  - Activity carried out during injury
  - Injured body parts
  - Medium or hazard causing injury
  - Cause attributes (person, system, or person-system interaction)

- The injury severity is recorded in categories: **First aid, Minor, Near miss**.
- The **potential severity** (risk level) is also recorded to capture what could have happened versus what actually occurred.

---

### Variables and Derived Concepts

- **Derived variable:** Classification of accident causes into four categories:
  1. Person responsible (victim)
  2. System responsible (equipment or co-workers)
  3. Person-system interface (interaction causing injury)
  4. Other/system effects reducing potential severity

- Other important predictor variables:
  - Job designation (e.g., dealer, loader, roof bolter)
  - Activity type (maintenance, operation, travel)
  - Medium of injury (hazard type such as ground, machinery, material)
  - Body parts affected (varying severity depending on the part injured)
  - Risk level (potential severity at incident time)

---

### Objectives of the Study

- **Primary objective:** Predict injury severity categories using CART.
- **Secondary objective:** Understand the **relative importance of predictor variables** influencing injury severity.
- The study aims to provide insights to reduce injury severity by identifying key factors.

---

### CART Model Development and Results

- The dataset was split into **training (403 observations)** and **test (97 observations)** sets.
- CART applied **binary splitting** using impurity measures (entropy, Gini index, or misclassification error) to develop the classification tree.
- **Key splits in the tree:**
  1. **Body parts** (most significant first split)
  2. **Risk level**
  3. **Cause attribute**
  4. Body parts again (fourth split)
- Some predictor variables like activity or medium of injury did not appear in this particular tree due to binary splitting and categorical complexity; recategorization might change this.

---

### Variable Importance (Normalized to 100%)

| Predictor Variable    | Importance (%) | Notes                                        |
|----------------------|----------------|----------------------------------------------|
| Body parts           | 100            | Greatest influence on reducing impurity      |
| Job designation      | 43             | Significant influence on injury severity     |
| Risk level           | 19.3           | Moderate importance                           |
| Cause attribute      | 6.4            | Lesser but notable influence                  |
| Activity, Medium of injury | *Not used*    | Did not appear in final tree; could be influenced by splitting strategy |

---

### Model Performance and Insights

- **Confusion matrix results:**

| Injury Severity | Accuracy (%) | Notes                                  |
|-----------------|--------------|--------------------------------------|
| Minor           | 85.7         | Relatively high correct classification|
| Near miss       | 100          | Perfect classification in test        |
| First aid       | 53           | Lower accuracy, indicating difficulty |

- Overall accuracy: **63.9%** correct classification.
- The model demonstrates **acceptable performance** but highlights real-world challenges such as:
  - Complexity of categorical data
  - Need for domain expertise in preprocessing and variable derivation
  - Possible improvement by variable recategorization or alternative algorithms (logistic regression, SVM, etc.)

---

### Key Insights and Conclusions

- **Body parts injured is the most critical predictor** of injury severity, consistent with the intuition that injury location significantly influences severity.
- **Job designation matters**, indicating that certain roles are more prone to severe injuries.
- The **risk level (potential severity)** helps explain the relationship between what could have happened and what actually happened, showing the effectiveness of safety systems.
- CART provides not only prediction but also **classification rules** that can guide safety improvements.
- The study emphasizes the importance of **robust accident reporting and data collection** in hazardous industries like mining.
- The approach and findings are relevant beyond mining and can be adapted to other domains needing injury risk analysis.
- The lecture encourages exploring other machine learning methods alongside CART for enhanced predictive accuracy.

---

### Recommendations for Future Work

- Re-examine categorical variables by reducing categories for improved model complexity management.
- Use other machine learning techniques (e.g., logistic regression, support vector machines) for comparative analysis.
- Incorporate domain-specific expert knowledge in data preprocessing to enhance model performance.
- Extend the methodology to other industries with similar injury and risk data.

---

### References

- Kanjori Atoll, 2010, *Applied Ergonomics*, paper on injury severity modeling using predictive analytics.
- The dataset and study form part of a PhD thesis and have been well received by mining safety professionals.

---

This case study demonstrates the **practical application of CART** in safety analytics, providing actionable insights into injury severity prediction and contributing to occupational risk reduction in underground coal mining.
