### Summary of Bow Tie Quantification Lecture

This lecture focuses on the **quantification of bow tie diagrams**, a crucial tool in **risk quantification and safety analytics**. It builds on the previous discussion of bow tie construction, emphasizing methods to quantify probabilities related to the **basic events, top events, and accident scenarios** within a bow tie framework.

---

### Core Concepts and Process Outline

- **Bow Tie Structure**: Combines **fault tree analysis (FTA)** and **event tree analysis (ETA)**. The fault tree describes how **basic events (failures)** can lead to a **top event** (initiating event), while the event tree models system responses and accident scenarios following the top event.

- **Basic Event Quantification**:  
  - Basic events are the fundamental failures or initiating causes represented in the fault tree by circles.
  - Probability of basic events can be obtained from:
    - **Reliability handbooks**
    - **Historical failure data**
    - **Expert opinions**
    - **Text analytics (topic modeling on safety reports)** (*Not widely documented, research ongoing*)
  - Approaches vary depending on data type:
    - **Quantitative data**: Probabilistic methods like **Monte Carlo simulation**.
    - **Qualitative data**: Possibilistic methods using **fuzzy set theory** with trapezoidal fuzzy numbers.

- **Top Event Quantification**:
  - Calculated using fault tree logic from the probabilities of basic events.
  - Two main methods:
    - **Gate-by-gate method**
    - **Cut set method** (focus on minimal cut sets)
  - **Minimal cut sets** are subsets of basic events that, if all occur, guarantee the top event.
  - The **MOCUS algorithm** (top-down) is used to generate minimal cut sets:
    - AND gates increase the number of elements per cut set.
    - OR gates increase the number of cut sets.
  - Combining minimal cut sets with logical gates simplifies fault tree computations.

- **Inventory (Event Tree) Quantification**:
  - Starts from the **top event as the initiating event**.
  - Pivotal events represent **success or failure of safety barriers** or protection layers.
  - Two cases considered:
    - **Dependent system response**: Probability of failure of a safety barrier depends on previous barrier’s outcome; modeled using **conditional probabilities**.
    - **Independent system response**: Barrier failure probabilities independent of others; simpler to model and preferred for robust safety design.
  - Event tree paths represent **accident scenarios**, with probabilities calculated by multiplying probabilities along the path.

---

### Quantification Data Sources and Methods

| Data Source              | Type         | Quantification Approach                  | Notes                                        |
|-------------------------|--------------|----------------------------------------|----------------------------------------------|
| Reliability handbooks   | Quantitative | Statistical distributions (e.g., log-normal, exponential, Weibull) | Data fitting techniques applied               |
| Historical failure data | Quantitative | Statistical fitting, Monte Carlo simulation | Time-to-failure data used                      |
| Expert opinion          | Qualitative  | Linguistic scales converted to fuzzy numbers; defuzzification to probability | Aggregation of multiple experts enhances reliability |
| Text analytics          | Qualitative  | Topic modeling, feature extraction, term-document matrix to estimate frequencies | Emerging approach; requires large corpus & domain knowledge |

---

### Numerical and Algorithmic Details

- **Basic Event Probability from Experts**:  
  - Linguistic inputs (e.g., "low", "medium") converted to trapezoidal fuzzy numbers.  
  - Aggregated fuzzy sets from multiple experts are defuzzified (e.g., center of gravity method).  
  - Possibility measures converted to probability values via research-based schemes.

- **MOCUS Algorithm for Cut Set Generation**:  
  - **AND gate**: increases the number of elements (columns) in a cut set, no increase in number of cut sets.  
  - **OR gate**: increases the number of cut sets (rows).  
  - Recursive substitution of gates by their inputs until only basic events remain.  
  - Results in minimal cut sets such as:  
    $$ \{b_1, b_3, b_4\} \quad \text{and} \quad \{b_2, b_3, b_4\} $$  
  - Minimal cut sets represent minimal combinations of basic events causing the top event.

- **Event Tree Probability Calculation**:  
  - For independent pivotal events $PV_i$, accident scenario $AS_j$ probability is:  
  $$ P(AS_j) = P(e) \times \prod_i P(PV_i \text{ success/failure}) $$  
  - For dependent case, conditional probabilities replace marginal probabilities:  
  $$ P(PV_2 | PV_1 \text{ failure}) $$  
  - Independent design preferred for reliability and simplicity.

---

### Key Insights

- **Bow tie quantification requires integration of fault tree and event tree analyses**, linking basic event probabilities to accident scenarios.  
- **Reliable quantification depends heavily on the quality and type of input data**, whether quantitative or qualitative.  
- **Minimal cut sets simplify complex fault trees, facilitating top event probability computation.**  
- **Conditional probability modeling is essential for dependent safety barrier performance, but independent designs are preferred for robustness.**  
- **Emerging use of text analytics can potentially enhance basic event probability estimation but is currently limited by data and research availability.**  
- **Monte Carlo simulations are widely used for interval estimation and capturing uncertainty in probabilities.**

---

### Summary Timeline Table (Process Flow)

| Step                        | Description                                           | Tools/Methods            |
|-----------------------------|-------------------------------------------------------|-------------------------|
| 1. Basic Event Identification | Identify basic events (failures) in fault tree          | Fault tree construction  |
| 2. Basic Event Probability Estimation | Obtain probabilities from data/expert/text analytics     | Reliability data, fuzzy sets, text mining |
| 3. Top Event Probability Calculation | Use minimal cut sets to compute top event probability     | MOCUS algorithm, gate-by-gate, cut set method |
| 4. Event Tree Construction   | Model system response layers after top event           | Event tree logic         |
| 5. Pivotal Event Probability Estimation | Quantify success/failure of safety barriers             | Fault tree, conditional/independent probabilities |
| 6. Accident Scenario Probability Calculation | Multiply probabilities along event tree paths             | Probability multiplication, Monte Carlo simulation |

---

### Conclusion

This lecture provides a comprehensive overview of **bow tie quantification**, emphasizing the importance of integrating fault tree and event tree analyses, the role of data quality in basic event probability estimation, and the use of algorithms like **MOCUS** for minimal cut set generation. It highlights the preference for **independent safety barrier designs** and introduces **text analytics** as a novel, though still developing, tool for risk quantification.


