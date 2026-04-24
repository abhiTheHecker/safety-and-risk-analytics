### Summary of Lecture 31: Bow Tie Construction in Risk Quantification

This lecture focuses on **bow tie construction**, a comprehensive and versatile technique widely used for **risk quantification** in safety-critical systems. It builds upon prior modules centered on safety and analytics, shifting emphasis to a purely analytical approach to understanding and quantifying risk.

---

### Core Concepts and Definitions

- **Bow Tie Methodology** combines two key risk assessment tools:
  - **Fault Tree Analysis (FTA)**: Deductive, graphical, and mathematical tool used to analyze causes of a **top event** (a critical system-level failure).
  - **Event Tree Analysis (ETA)** (referred to as inventory): Captures the consequences and system behavior **after** the top event occurs.

- **Top Event**: The critical undesired event at the system level (e.g., pressure cooker explosion, system shutdown).
- **Intermediate Events**: Events between the top event and basic events; these can be further decomposed.
- **Basic Events**: Root causes or bottom-level events with known probabilities.
- **Preventive Measures**: Actions aimed at avoiding occurrence of the top event.
- **Mitigating Measures**: Actions to minimize losses if the top event happens.

---

### Fault Tree Analysis (FTA)

- Developed in the early 1960s at Bell Laboratories.
- Uses **deductive logic** to trace from the top event down to root causes.
- Comprised of:
  - **Event Symbols**: Represent events at different levels, such as:
    - **Circle**: Basic event with known probability.
    - **Rectangle**: System or subsystem event that can be further decomposed.
    - **Diamond**: Event with limited knowledge, difficult to break down.
    - **Oval**: Conditional event.
    - **House**: Non-occurrence or special conditional events.
    - **Triangle**: Represents repeated subtrees to reduce complexity.
  - **Gate Symbols**: Logical connectors between events, including:
    - **AND gate**: Top event occurs if *all* input events occur.
    - **OR gate**: Top event occurs if *any one* input event occurs.
    - **Priority AND gate**: All inputs must occur in a specific order.
    - **Exclusive OR gate**: Top event occurs if *exactly one* input event occurs.
    - **Inhibit gate**: Input event occurs *only if* an attached condition is true.
    - **Voting (M out of N) gate**: Top event occurs if at least $m$ out of $n$ inputs occur.

- Fault trees are constructed by identifying:
  1. The **top event**.
  2. Immediate causes (intermediate events).
  3. Linking causes with logical gates.
  4. Continuing decomposition until basic events (circles) are reached.

---

### Classification of Causes in Fault Trees

- **INS Concept**: Immediate, Necessary, and Sufficient causes used for system-level top events.
- **SSC Concept**:
  - **SS**: State of the system.
  - **SC**: State of the component.
- **PSC Concept** (for component-level events):
  - **P**: Primary causes – component's own failures (e.g., aging, random failures).
  - **S**: Secondary causes – unknown causes (e.g., excessive stress, human error).
  - **C**: Common causes – shared environmental or neighboring component effects.

---

### Event Tree Analysis (Inventory)

- Captures system behavior **after** the initiating event (top event in fault tree).
- It is a **binary decision tree**, modeling the progression of events through pivotal events (intermediate protective measures).
- Pivotal events represent system responses aiming to prevent escalation toward the accident.
- If all protective layers fail, an accident occurs.
- Example: Gas leakage may be detected by a sensor, manual checks, and ignition prevention. Failure of all leads to fire accident.

---

### Bow Tie Construction

- **Bow tie** integrates fault tree (failure path before top event) and event tree (consequence path after top event).
- Allows comprehensive visualization of:
  - Causes leading to top event.
  - System response and possible accident outcomes after top event.
- Advantages:
  - Clearly shows **failure paths** and **accident paths**.
  - Highlights **layers of protection** and where they may fail.
  - Useful for **precisely defined safety-critical systems**.
- Challenges:
  - Requires extensive **domain knowledge** and system design understanding.
  - Data-intensive; needs detailed probabilities for events across fault and event trees.
  - Construction is difficult without expertise; quantification depends on quality and availability of data.

---

### Application and Data Analytics

- Bow tie enables **risk quantification** through combined fault and event tree probabilities.
- Data analytics is critical to:
  - Identify relevant data for each event.
  - Quantify probabilities of occurrence and failure scenarios.
  - Support decision-making for safety improvements.
- Proposed concept: **Bow Tie Analytics**, leveraging data-driven methods to enhance risk assessment.
- Effective bow tie implementation requires:
  - Domain-specific bow tie construction.
  - Systematic data collection schemes aligned with bow tie structure.
  - Integration of analytics to quantify and monitor risk scenarios.

---

### Key Insights

- **Bow tie is a powerful risk quantification and visualization tool** combining fault and event tree analyses.
- It maps both **failure causes** and **consequence mitigation paths** around a critical event.
- Construction and quantification demand **deep domain knowledge** and **comprehensive data**.
- Bow tie analytics represents an emerging field linking traditional safety methods with modern data analytics.
- Recommended primarily for **safety-critical, well-defined systems** where precise accident path modeling is essential.

---

### References and Further Reading

- Industrial Safety Engineering (NPTEL course) for detailed exploration of bow tie construction.
- Original fault tree development at Bell Laboratories (1961-62).
- Safety ontology and accident path modeling literature.

---

### Summary Table: Fault Tree Symbols and Gates

| Symbol Type   | Symbol Shape | Description                                                                 | Usage Context                      |
|---------------|--------------|-----------------------------------------------------------------------------|----------------------------------|
| Event Symbols | Circle       | Basic event with known probability                                          | Bottom level event                |
|               | Rectangle    | System or subsystem event, decomposable                                    | Intermediate event               |
|               | Diamond      | Event with limited knowledge, hard to break down                           | Uncertain event                  |
|               | Oval         | Conditional event                                                          | Dependent on condition           |
|               | House        | Non-occurrence or special conditional event                               | Non-occurring event              |
|               | Triangle     | Repeated subtrees to reduce fault tree size                               | Reused components or subsystems  |
| Gate Symbols  | AND          | Top event occurs if all input events occur                                | All conditions must fail         |
|               | OR           | Top event occurs if any input event occurs                                | Any one condition fails          |
|               | Priority AND | All inputs occur in a specified order                                     | Sequence-sensitive failures      |
|               | Exclusive OR | Exactly one input event occurs, not both                                  | Mutually exclusive events        |
|               | Inhibit      | Input event occurs only if attached condition holds                       | Conditional logic                |
|               | Voting (M/N) | Top event occurs if at least $m$ out of $n$ input events occur            | Redundancy or majority voting    |

---

This lecture lays the foundation for applying bow tie methodology in risk quantification, emphasizing the interplay between **fault tree (cause analysis)** and **event tree (consequence analysis)** to form a comprehensive risk assessment framework essential in safety-critical industries.
