### Summary

This lecture presents two real-world case studies demonstrating the application of **Support Vector Machine (SVM)** techniques in the safety domain: 

1. **Fuel Oil Transfer System Safety Prediction**
2. **Underground Coal Mine Injury Severity and Body Part Prediction**

Both cases involve classification and prediction problems using SVM with carefully selected predictor variables, data preparation techniques, and evaluation metrics.

---

### 1. Fuel Oil Transfer System Safety Prediction

#### System Overview
- Fuel is stored in a **double bottom tank**, then pumped to a **settling tank** for purification via sedimentation.
- Fuel is heated, centrifuged for further purification, transferred to a **daily service tank**, mixed in a **mixing tank**, and finally pumped to the engine.
- The system operates in a cycle, with unburned fuel returning to mixing, aiming to ensure complete combustion.
  
#### Objective
- Predict incidents or accidents **caused by maintenance failures** in the fuel transfer system.
- The **response variable $y$** is binary:
  - $y = 1$ if an incident is due to maintenance failure
  - $y = 0$ otherwise

#### Predictor Variables
- Four predictors derived from **leading** and **lagging safety indicators**:
  
| Indicator Type | Variable | Description |
|----------------|----------|-------------|
| Leading        | $x_1$    | Percentage of maintenance work requests completed on time |
| Leading        | $x_2$    | Percentage availability of necessary tools and manpower for maintenance |
| Lagging        | $x_3$    | Number of unscheduled maintenance activities |
| Lagging        | $x_4$    | Number of unsafe conditions due to insufficient maintenance |

#### Data Description
- Data collected over **36 months (3 years)**, resulting in 36 observations.
- To overcome small sample size, **bootstrap sampling** was applied to generate ~300 observations.
- Split data into training (70%, 210 observations) and testing (30%, 90 observations) sets.
- Class distribution in training and testing sets was maintained randomly to reflect real proportions.

#### Methodology
- Applied **linear SVM** classification.
- Three models tested:
  - Using only leading indicators ($x_1, x_2$)
  - Using only lagging indicators ($x_3, x_4$)
  - Using combined leading and lagging indicators ($x_1, x_2, x_3, x_4$)
- Model performance evaluated using **confusion matrix**, accuracy, sensitivity, specificity, precision, and **ROC curve** (AUC).

#### Key Results
- Using **only leading indicators**:
  - Accuracy > 80%
  - Correctly predicted 33/38 incidents and 45/52 non-incidents in test data.
- Using **only lagging indicators**:
  - Accuracy between 70% to 80%, slightly lower than leading indicators.
- Using **combined indicators**:
  - Accuracy improved to over 90%
  - Misclassification errors reduced significantly.
- **ROC curve analysis** confirmed better performance with combined indicators.
- Practical implication: 
  - Early identification of maintenance-related risks via leading indicators enables preventive actions.
  - Lagging indicators serve as fallout measures but are less predictive alone.

---

### 2. Underground Coal Mine Injury Severity and Body Part Prediction

#### Objective
- Predict two outcomes based on incident data:
  1. **Injury Severity** (e.g., fasted injury, minor injury, near miss)
  2. **Body Part Affected** (e.g., upper extremities, lower extremities, head, others)

#### Data Description
- Incident data collected over **13 months**, 224 observations.
- Bootstrapped to 500 observations to maintain statistical characteristics.
- All predictor variables are **categorical**:
  
| Variable Type      | Examples                       |
|--------------------|-------------------------------|
| Injury severity    | Fasted, Minor, Near miss       |
| Job designation    | Different roles in mine        |
| Activity carried out| Specific mining tasks          |
| Body parts injured | Upper extremities, Lower extremities, Head, etc. |
| Medium of injury   | Cause agent or injury medium   |
| Causal attributes  | Factors contributing to injury |

#### Data Transformation
- Used **Multiple Correspondence Analysis (MCA)** to convert categorical variables into numerical principal component scores.
- MCA generates principal components explaining variability across categories.
- First two principal components retained for prediction tasks.

#### Methodology
- Used **nonlinear SVM** with **radial kernel** on transformed data.
- Split data into 70% training and 30% testing sets.
- Separate models trained for:
  - Injury severity prediction
  - Body part injured prediction

#### Key Results
| Prediction Task      | Accuracy with 1st PC | Accuracy with 2nd PC |
|---------------------|---------------------|---------------------|
| Injury Severity     | 74.67%              | 80%                 |
| Body Part Injured   | ~51% - 57%          | ~51% - 57%          |

- Injury severity prediction showed reasonable accuracy (~75-80%).
- Body part injury prediction showed poor accuracy (~50%), indicating missing important predictors (e.g., exact **location of the person** relative to injury source).
- The difference in performance between components suggests that variability explained by MCA components does not always correlate with predictive power.
  
#### Insights
- The **categorical nature** of predictors necessitates transformation via MCA for SVM use.
- Injury severity depends on multiple factors but can be predicted reasonably.
- Body part prediction needs more detailed spatial or contextual data.
- Injury severity and body part injured are treated as **separate response variables**, with potential for hierarchical modeling.
- Misclassification in safety-critical prediction demands careful variable selection and model evaluation.

---

### Key Insights and Conclusions

- **Support Vector Machines (SVM)** are effective for classification and prediction in safety-critical industrial applications.
- Combining **leading and lagging indicators** improves predictive accuracy for maintenance-related incidents.
- **Bootstrapping** is a useful method to augment limited real-world safety data for machine learning.
- **Multiple Correspondence Analysis (MCA)** enables transformation of categorical safety data into numeric features suitable for nonlinear SVM.
- Prediction of injury severity is feasible, but accurate prediction of specific affected body parts requires inclusion of additional contextual variables such as location.
- The approach highlights the importance of **feature engineering**, **data quality**, and **domain knowledge** in safety analytics.
- The study underscores the practical utility of SVM in safety risk management, allowing for proactive measures to mitigate incidents based on predictive analytics.

---

### Timeline Table: Fuel Oil Transfer System Process Flow

| Step No. | Process Stage               | Description                                                |
|----------|-----------------------------|------------------------------------------------------------|
| 1        | Double Bottom Tank           | Fuel storage                                              |
| 2        | Settling Tank               | Fuel purification via sedimentation                      |
| 3        | Heater                     | Fuel heated by centrifugal pump                           |
| 4        | Centrifuge                 | Fuel purified by centrifugal action                       |
| 5        | Daily Service Tank         | Purified fuel stored for daily use                        |
| 6        | Mixing Tank                | Fuel mixed and viscosity checked                          |
| 7        | Fuel Injector              | Fuel pumped to engine and injected                        |
| 8        | Combustion Cycle           | Checks for unburned fuel, recycles if necessary          |

---

### Glossary of Key Terms

| Term                     | Definition                                                                                      |
|--------------------------|------------------------------------------------------------------------------------------------|
| Support Vector Machine (SVM) | A supervised machine learning algorithm used for classification and regression tasks.         |
| Leading Indicators       | Proactive safety metrics indicating preventive actions or controls in place.                   |
| Lagging Indicators       | Reactive metrics reflecting outcomes or incidents after they occur.                            |
| Bootstrap Sampling       | Statistical resampling technique to increase data size while preserving original data traits.  |
| Multiple Correspondence Analysis (MCA) | Dimensionality reduction technique for categorical data, yielding numerical principal components. |
| Radial Kernel            | A kernel function used in nonlinear SVM to map input space into higher dimensions for better separation. |
| Confusion Matrix         | A table summarizing model prediction results: true positives, false positives, true negatives, false negatives. |
| ROC Curve                | Receiver Operating Characteristic curve, plotting true positive rate against false positive rate to evaluate model performance. |

---

### References Mentioned
- Conjuri et al., 2010 (Underground coal mine incident data source)
- Lecture series and previous discussions on SVM theory and metrics

---

This lecture effectively demonstrates how SVM can be leveraged for **predictive safety analytics** in complex industrial environments, emphasizing the integration of domain-specific indicators, data transformation, and rigorous model evaluation to enhance operational safety and risk management.
