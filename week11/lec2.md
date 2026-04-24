### Summary of Lecture 52: Risk-Based Decision Making 2 — Risk Prioritization Using Analytic Hierarchy Process (AHP)

This lecture focuses on **risk prioritization** in safety analytics by applying the **Analytic Hierarchy Process (AHP)**, particularly a **fuzzy AHP (F-AHP)** approach. The main objective is to demonstrate how to prioritize potential incident paths (PIPs) or alternatives in risk management using expert opinions supplemented with historical data. The lecture explains the methodology and provides an illustrative example to highlight the practical application of F-AHP in safety decision-making.

---

### Core Concepts and Methodology

- **Analytic Hierarchy Process (AHP)**:
  - A multi-criteria decision-making tool developed in 1977.
  - Structures decision problems into a **hierarchical model**:
    - **Goal** (e.g., prioritize incident paths or safety barriers)
    - **Criteria** (e.g., probability, consequence, detectability)
    - **Alternatives** (e.g., different incident paths or safety barriers)
  - Suitable for domains such as safety, quality, reliability, and supply chain management.
  
- **Criteria for Safety Risk Prioritization**:
  - **Probability (P)**: Likelihood of incident occurrence.
  - **Consequence (C)**: Severity or impact of the incident.
  - **Detectability (D)**: Ease of detecting/preventing the incident.
  - These criteria are weighted differently based on their importance rather than assuming equal weights.

- **Fuzzy Analytic Hierarchy Process (F-AHP)**:
  - Experts provide qualitative judgments in **linguistic terms** (e.g., equally important, weakly important).
  - Linguistic terms are converted into **trapezoidal fuzzy numbers** to handle uncertainty and imprecision in expert opinions.
  - Steps involved:
    1. Construct a **pairwise comparison matrix** using linguistic variables.
    2. Convert linguistic terms into **fuzzy trapezoidal numbers**.
    3. **Defuzzify** the fuzzy matrix to obtain crisp values.
    4. Calculate **eigenvalues and eigenvectors** of the defuzzified matrix.
    5. Compute the **Consistency Ratio (CR)** to check the consistency of expert judgments (acceptable if CR < 0.1).
    6. Derive **fuzzy weights** for each criterion, followed by normalization so weights sum to 1.

- **Pairwise Comparison Matrix Properties**:
  - Reciprocal property: If element $(i,j)$ shows the importance of criterion $i$ over $j$, then the element $(j,i)$ is the fuzzy reciprocal.
  - Matrix size $n \times n$ corresponds to the number of criteria.

- **Calculations**:
  - **Consistency Index (CI)** formula:  
    $$ CI = \frac{\lambda_{\max} - n}{n - 1} $$
    where $\lambda_{\max}$ is the maximum eigenvalue of the comparison matrix.
  - **Consistency Ratio (CR)**:  
    $$ CR = \frac{CI}{RI} $$
    where $RI$ is the Random Inconsistency Index based on matrix size $n$.
  - Fuzzy weights are computed using geometric means of fuzzy numbers and then defuzzified.

---

### Example Application

- A **safety officer** wants to prioritize 10 potential incident paths (PIPs) based on the three criteria: $P$, $C$, and $D$.
- Experts provided pairwise comparisons in linguistic terms, converted to fuzzy trapezoidal numbers using a predefined scale (e.g., equally important = (1,1,1,1), weakly important = (2, 2.5, 3.5, 4)).
- After defuzzification and eigenvalue analysis:
  - $\lambda_{\max} = 3.09$ for the $3 \times 3$ matrix.
  - $CI = 0.0445$, $RI = 0.58$ for $n=3$.
  - $CR = 0.077 < 0.1$, confirming consistency of expert judgments.
- Normalized weights obtained:
  | Criterion     | Weight  |
  |---------------|---------|
  | Probability ($P$)    | 0.283   |
  | Consequence ($C$)    | 0.645   |
  | Detectability ($D$)  | 0.072   |
- These weights reflect **unequal importance** of criteria, emphasizing consequence as most critical.
- Each PIP is evaluated by multiplying fuzzy scores of criteria by their respective weights.
- Defuzzified risk scores are normalized and scaled (multiplied by 100 for clarity).
- Ranking example (hypothetical data):
  | PIP  | Normalized Risk Score | Rank |
  |-------|----------------------|-------|
  | PIP9  | 100                  | 1     |
  | PIP10 | 69                   | 2     |
  | PIP3  | 59                   | 3     |
  | ...   | ...                  | ...   |
- The ranking helps prioritize which incident paths require immediate focus given limited resources.

---

### Key Insights

- **Fuzzy AHP effectively incorporates expert uncertainty** through linguistic terms and fuzzy numbers, enhancing decision-making quality in safety risk prioritization.
- **Weights of criteria are rarely equal**; consequence often carries more weight than probability or detectability.
- The **consistency check (CR)** ensures reliability of expert inputs before finalizing weights.
- The approach is flexible and can be adapted to:
  - Prioritize **incident paths** for risk reduction.
  - Select the **best safety barriers or control measures** based on multiple criteria such as cost, effectiveness, and maintainability.
- The method supports combining **expert opinion with historical data** for more robust risk assessment.
- Scaling normalized risk scores (e.g., multiplying by 100) improves differentiation and interpretability for decision-makers.

---

### Potential Extensions and Applications

- Extend fuzzy AHP to include **selection of safety barriers** or **hazard control measures** by defining appropriate criteria.
- Use historical accident data to validate or recalibrate weights and rankings.
- Apply the method to other domains requiring **multi-criteria risk prioritization** where data uncertainty exists.
- Combine with other multi-criteria decision methods (e.g., TOPSIS, ANP) when dealing with complex interdependencies.

---

### Summary Table: Steps in Fuzzy AHP for Risk Prioritization

| Step                          | Description                                                                                       |
|-------------------------------|---------------------------------------------------------------------------------------------------|
| 1. Define Goal                | Prioritize potential incident paths or safety alternatives.                                      |
| 2. Identify Criteria          | Typically probability ($P$), consequence ($C$), and detectability ($D$).                          |
| 3. Pairwise Comparison Matrix | Experts compare criteria pairwise using linguistic terms.                                        |
| 4. Fuzzification              | Convert linguistic terms to trapezoidal fuzzy numbers.                                           |
| 5. Defuzzification            | Convert fuzzy numbers to crisp values for computation.                                          |
| 6. Eigenvalue Calculation     | Calculate $\lambda_{\max}$ and eigenvectors from defuzzified matrix.                             |
| 7. Consistency Check          | Compute Consistency Ratio (CR); accept if CR < 0.1, else revise expert inputs.                   |
| 8. Weight Calculation         | Compute fuzzy weights via geometric mean, then normalize.                                       |
| 9. Risk Scoring and Ranking   | Multiply criteria weights with incident path scores, defuzzify, normalize, and rank the paths.  |

---

### Conclusion

The lecture demonstrates the practical application of **Fuzzy AHP** in **risk-based decision making** for safety analytics, emphasizing its ability to handle uncertainty in expert inputs and prioritize risks effectively. The approach balances expert judgment with quantitative rigor, ensuring informed and consistent safety decisions, which is crucial when data is imprecise or incomplete. The method's flexibility allows adaptation to diverse safety risk management scenarios, from incident path prioritization to safety barrier selection.

---

### Keywords

- Analytic Hierarchy Process (AHP)  
- Fuzzy AHP (F-AHP)  
- Pairwise Comparison Matrix  
- Trapezoidal Fuzzy Numbers  
- Defuzzification  
- Consistency Ratio (CR)  
- Risk Prioritization  
- Potential Incident Paths (PIP)  
- Probability, Consequence, Detectability  
- Multi-Criteria Decision Making (MCDM)  

---

### References

*Not specified in detail, but the lecture refers to foundational works on AHP and fuzzy set theory as well as failure mode and effect analysis (FMEA) methodologies.*
