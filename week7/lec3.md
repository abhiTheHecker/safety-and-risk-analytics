### Summary of Lecture 33: Bowtie Quantification Part 2 – Accident Scenarios and Accident Paths

This lecture is part of the **Safety and Risk Analytics** course, focusing on **Bowtie quantification**, specifically on **accident scenarios (accident paths)** within Module 7 on risk quantification. The main objective is to explain how the **cut sets method** is used to generate accident paths or scenarios, combining fault tree analysis and bowtie modeling.

---

### Key Concepts and Definitions

- **Cut Sets:** Minimal combinations of basic events whose simultaneous occurrence leads to the top undesired event (top event).  
- **Fault Tree and Bowtie Integration:** Fault trees identify cut sets for the top event, while bowtie analysis extends this to system response and protection layers (pivotal events).  
- **Pivotal Events (PB1, PB2, PB3):** These represent the system’s protective responses or mitigations following the initiating event (top event of fault tree). They can either succeed or fail, influencing the accident scenarios.  
- **Accident Scenarios:** Different possible outcomes following the initiating event depending on the success or failure of pivotal events. Not necessarily serious accidents but termed “accident scenarios” for analysis.  
- **Accident Paths:** The specific combinations of basic events (including failures and successes) that lead to each accident scenario.

---

### Fault Tree Cut Sets Recap

- The **top event** occurs if both $IE_1$ and $IE_2$ occur:
  - $IE_1$ occurs if $B_1$ OR $B_2$ occur.
  - $IE_2$ occurs if BOTH $B_3$ AND $B_4$ occur.
- Minimal cut sets for the top event:
  - $C_1 = \{B_1, B_3, B_4\}$
  - $C_2 = \{B_2, B_3, B_4\}$

---

### Pivotal Events and Their Cut Sets

| Pivotal Event | Gate Type | Basic Events | Cut Sets (Minimal)                    |
|---------------|-----------|--------------|-------------------------------------|
| $PB_1$        | AND       | $B_5, B_6$   | $\{B_5, B_6\}$                      |
| $PB_2$        | OR        | $B_7, B_8$   | $\{B_7\}$, $\{B_8\}$                |
| $PB_3$        | OR        | $B_9, B_{10}$| $\{B_9\}$, $\{B_{10}\}$             |

- **AND gate:** Cut sets include all basic events combined.
- **OR gate:** Cut sets include each basic event individually.

---

### Accident Scenario Structure and Quantification

- There are **three pivotal events ($PB_1$, $PB_2$, $PB_3$)** representing layers of protection, each can succeed or fail.
- Assuming independence and a **binary success/failure state**, the full combination space is $2^3 = 8$ branches (all possible success/failure combinations).
- The lecture assumes a **simplified model**, where if any protection layer succeeds, no further protection layers need to activate, reducing the number of accident scenarios to **four**:

| Scenario | Description                                      | Protection Success/Failure Pattern                                   | Loss Expectation            |
|----------|------------------------------------------------|---------------------------------------------------------------------|----------------------------|
| AS1      | $PB_1$ succeeds (first protection layer works) | $PB_1$ success                                                      | Minimal or no loss          |
| AS2      | $PB_1$ fails, $PB_2$ succeeds                   | $PB_1$ failure, $PB_2$ success                                     | Higher loss than AS1        |
| AS3      | $PB_1$ and $PB_2$ fail, $PB_3$ succeeds        | $PB_1$ failure, $PB_2$ failure, $PB_3$ success                     | Even higher loss            |
| AS4      | All pivotal events fail                          | $PB_1$, $PB_2$, $PB_3$ failure                                    | Maximum loss scenario       |

---

### Accident Paths via Cut Sets and Success/Failure Logic

- **Accident paths** combine cut sets of the fault tree top event ($E$) with success/failure cut sets of pivotal events.
- Success probabilities are derived using **De Morgan's theorem**, converting failure cut sets to success path sets by complementing basic events and switching AND/OR gates accordingly:
  - For example, success of $PB_1$ (denoted $\overline{PB_1}$) corresponds to the union (OR gate) of the complements of $B_5$ and $B_6$:
  
  $$
  \overline{PB_1} = \overline{B_5} + \overline{B_6}
  $$
  
- Accident scenario 1 ($AS_1$) occurs if:
  
  $$
  E \times \overline{PB_1}
  $$
  
  which expands into four unique basic event combinations (paths).

- Similarly, accident scenario 2 ($AS_2$) can be formulated as:
  
  $$
  E \times PB_1 \times \overline{PB_2}
  $$
  
  resulting in two combinations of basic events.

- Each accident scenario is represented as a **product (AND) of the fault tree top event and pivotal event failure/success states**, generating a set of basic event combinations (accident paths).

---

### Quantitative Combinatorial Summary of Accident Paths

| Accident Scenario | Number of Basic Event Combinations (Paths) |
|-------------------|--------------------------------------------|
| AS1               | 4                                          |
| AS2               | 2                                          |
| AS3               | 4                                          |
| AS4               | 8                                          |
| **Total**         | **18**                                     |

- These combinations represent **all possible basic event combinations leading to each accident scenario**.

---

### Additional Important Points

- The **independence assumption** among basic events and pivotal events simplifies calculations.
- The **success probability** of pivotal events is simply:
  
  $$
  P(\text{Success}) = 1 - P(\text{Failure})
  $$
  
- Accident path generation using cut sets helps in detailed component-level risk analysis.
- The lecture contrasts bowtie-based accident paths with **ontology-based accident paths** used for workplace-wide hazard analysis, noting no direct one-to-one correlation but complementary use.
- The approach is particularly useful for **small systems or equipment-specific safety analysis**.

---

### Key Insights

- **Cut set method is a powerful tool for decomposing complex fault trees and bowtie models into manageable basic event combinations representing accident scenarios and paths.**
- **Pivotal events model system protective responses, enabling layered accident scenario analysis.**
- **Applying De Morgan’s theorem to cut sets allows switching between failure and success event representations, critical for quantifying protection effectiveness.**
- **Simplified assumptions (e.g., independence, binary states, single successful protection layer) reduce complexity but may need adjustment for real-world systems.**
- **Bowtie accident path analysis complements ontology-based methods, providing detailed component-specific insights.**

---

### Conclusion

This lecture provides a **conceptual and methodological framework** for generating and quantifying accident scenarios and paths using the cut set method within bowtie models. By integrating fault tree top event analysis with pivotal event quantification and success/failure logic, practitioners can map detailed combinations of basic events leading to varied accident outcomes. This structured approach supports enhanced safety and risk analytics at the system or equipment level.


