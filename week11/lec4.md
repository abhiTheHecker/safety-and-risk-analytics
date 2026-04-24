### Summary: Risk-Based Maintenance Policy Selection Using Analytic Hierarchy Process (AHP)

This lecture (Lecture 54, Module 11) focuses on the **selection of maintenance policies** for equipment using **multi-criteria decision-making (MCDM) techniques**, specifically the **Analytic Hierarchy Process (AHP)** and its fuzzy variant. It builds upon the previously introduced **risk-based maintenance (RBM)** framework and demonstrates how to select the most appropriate maintenance strategy for equipment by considering multiple criteria such as **risk and cost**.

---

### Core Concepts and Methodology

- **Maintenance Policies Considered**:
  - Corrective Maintenance (CM)
  - Time-Based Maintenance (TBM)
  - Shutdown Maintenance (SM)
  - Condition-Based Maintenance (CBM)

- **Criteria for Selection**:
  - **Risk**: The impact of equipment failure on safety and operation.
  - **Cost**: The expense associated with implementing a maintenance policy.

- **Approach**:
  - The system is divided into manageable **sections and equipment units**.
  - For each equipment, develop a **hierarchical structure** of criteria and alternatives.
  - Use **pairwise comparisons** in AHP to calculate:
    - **Weights of criteria** ($w_r$ for risk, $w_c$ for cost, where $w_r + w_c = 1$).
    - **Local scores ($s_{pq}$)** for each maintenance policy relative to each criterion.
  - Compute **global scores** for each policy by summing the weighted local scores:
  
  $$
  \text{Global Score}_q = \sum_{p \in \{r,c\}} w_p \times s_{pq}
  $$
  
  - The policy with the highest global score is selected as the best maintenance strategy for that equipment.
  - Repeat the process for all equipment and sections.

- **Fuzzy AHP** extends this by incorporating uncertainty in expert judgments through fuzzy numbers, allowing a range of possible values rather than crisp single values.

---

### Case Study: Application of AHP for One Equipment

- A case study on one equipment (out of 13 in the section) was presented.
- **Data sourcing**:
  - Due to initial data scarcity, expert opinions were used.
  - Experts answered two key questions:
    - Which criterion (risk or cost) is more important, and by how much?
    - For each criterion, how do maintenance policies compare in terms of risk reduction and cost?

- **Pairwise comparison results**:
  - Risk was found to be **strongly more important** than cost, with weights:
  
  $$
  w_r = 0.833, \quad w_c = 0.167
  $$
  
- **Local scores for risk** (normalized geometric means):
  
  | Maintenance Policy       | Local Score (Risk) |
  |-------------------------|--------------------|
  | Corrective Maintenance   | *Lower*            |
  | Time-Based Maintenance   | *Higher*           |
  | Shutdown Maintenance     | *Moderate*         |
  | Condition-Based Maint.   | **Highest (0.622)**|
  
- **Local scores for cost**:
  
  | Maintenance Policy       | Local Score (Cost)  |
  |-------------------------|--------------------|
  | Corrective Maintenance   | **Highest** (lowest cost) |
  | Time-Based Maintenance   | Lower              |
  | Shutdown Maintenance     | Lowest             |
  | Condition-Based Maint.   | Moderate           |

- **Global scores** (weighted sum of local scores) indicated:

  - **Condition-Based Maintenance (CBM)** had the highest global score (~0.538 in crisp AHP).
  - Ranking: CBM > TBM > SM > CM for this equipment.

- **Interpretation**:
  - CBM is the **best maintenance policy considering both risk and cost** for this equipment.
  - However, this result is specific to the equipment and criteria weighting; other equipment could have different optimal policies.

---

### Fuzzy AHP Insights

- Fuzzy AHP was applied to capture uncertainty in expert judgments.
- After defuzzification, weights were similar to crisp AHP:

  $$
  w_r \approx 0.832, \quad w_c \approx 0.168
  $$

- Fuzzy global scores slightly differed but **did not change the ranking** of policies.
- Fuzzy analysis provided an **uncertainty range** for global scores (e.g., CBM score ranged from 0.3 to 2.883), highlighting the possible variation behind crisp values.
- This shows fuzzy AHP is valuable for reflecting uncertainties in decision-making.

---

### Process Flowchart (Outline)

1. **Divide the system** into sections and equipment.
2. For each equipment:
   - Identify maintenance policies.
   - Develop hierarchy of criteria and alternatives.
   - Perform pairwise comparisons for criteria and alternatives.
   - Calculate local scores per criterion.
   - Compute global scores by weighting local scores.
   - Select the best policy based on global scores.
3. Repeat for all equipment and sections.
4. Compare proposed policies with existing policies; update if necessary.

---

### Key Insights and Conclusions

- **Multi-criteria decision-making using AHP** effectively supports the selection of maintenance policies by balancing risk and cost.
- **Condition-Based Maintenance (CBM)** often emerges as the preferred policy when risk is heavily weighted.
- The **weighting of criteria critically influences** the policy selection outcome.
- **Fuzzy AHP enhances decision-making** by incorporating uncertainty in expert judgments, providing more robust insights.
- The approach can be extended to:
  - Incorporate more criteria or maintenance policies.
  - Use multiple expert opinions via aggregation.
  - Combine with goal programming for optimization.
  - Utilize sensor data and historical maintenance records for more data-driven decisions.
- Ultimately, the goal is to **improve system safety, reduce risk, and optimize maintenance costs**, benefiting people, property, and the environment.

---

### References and Further Reading

- Urundajan Maiti (2010), Risk-Based Maintenance Policy Selection using AHP and Goal Programming.
- Lectures 51 to 54 in this module series on Predictive Safety Analytics.

---

### Summary of Quantitative Data

| Parameter                         | Value / Description                                 |
|---------------------------------|---------------------------------------------------|
| Number of equipment in case study| 13 (only 1 discussed in detail)                    |
| Criteria weights (Risk, Cost)     | $w_r=0.833$, $w_c=0.167$ (crisp AHP)               |
| Local score of CBM (Risk)         | 0.622                                              |
| Local score of CM (Cost)          | Highest (lowest cost)                               |
| Global score of CBM (Crisp AHP)   | 0.538                                              |
| Global score of CBM (Fuzzy AHP)   | ~0.569 (defuzzified)                               |
| Risk importance ratio             | Risk is ~4.5 times more important than cost        |
| Uncertainty range for CBM score   | 0.3 to 2.883 (fuzzy AHP)                           |

---

This lecture comprehensively demonstrates how **AHP and fuzzy AHP provide structured, data-supported approaches** to select maintenance policies that optimize risk and cost considerations in industrial equipment management.
