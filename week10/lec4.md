### Summary of Lecture 50: Intervention Design in Prescriptive Safety Analytics

This lecture focuses on **intervention design** within the domain of **prescriptive safety analytics**, emphasizing the systematic approach to reducing accident probabilities and mitigating their impacts through informed safety interventions.

---

### Core Concepts and Frameworks Discussed

- **Prescriptive Safety Analytics** aims to move beyond descriptive and predictive analytics to recommend actionable safety interventions that prevent accidents or minimize their consequences.
- The lecture introduces a **methodological framework borrowed from product design and quality management**, particularly:
  - **Axiomatic Design (AD)**
  - **Quality Function Deployment (QFD)**

These frameworks, traditionally used in product design for ensuring quality and customer satisfaction, are adapted here for **systematic safety intervention design**.

---

### Axiomatic Design Explained

- Developed by Professor Suh (MIT, 1990), axiomatic design provides a **scientific, systematic basis for design**, involving four domains:

| Domain                 | Description                                                         |
|------------------------|---------------------------------------------------------------------|
| Customer Domain        | Customer attributes/requirements (e.g., safety needs of workers)    |
| Functional Domain       | Functional requirements derived from customer needs                 |
| Physical Domain         | Design parameters that fulfill functional requirements              |
| Process Domain          | Actual process variables or implementation of design parameters     |

- The design process involves **mapping customer requirements to functional requirements, then to design parameters, and finally to process variables**.
- This mapping often requires **decomposition and zigzagging** between domains to refine abstract requirements into actionable interventions.
- The goal is to achieve an **uncoupled or decoupled design**, where each functional requirement corresponds to a unique design parameter, optimizing clarity and reducing complexity.

---

### Application of Axiomatic Design in Safety Intervention

- **Customer**: Workers or personnel exposed to hazards.
- **Customer Requirements**: Safe working environment, reduced injury frequency.
- **Functional Requirements**: Measures to reduce injury frequency, e.g., preventing specific types of accidents.
- **Design Parameters**: Safety barriers, risk control systems tailored to functional requirements.
- **Process Variables**: Specific interventions or prescriptions implemented on the ground.

- The lecture illustrates how to **break down high-level safety goals into detailed functional requirements and design parameters**, with examples from road and workplace accidents (e.g., preventing road-related incidents, slip/trip/fall injuries, material handling injuries).

---

### Quantitative Modeling Using Axiomatic Design

- Functional requirements ($\mathbf{FR}$) and design parameters ($\mathbf{DP}$) are related via a **design matrix** $A$:

$$
\mathbf{FR} = A \mathbf{DP}
$$

- Design types based on matrix $A$ structure:
  - **Uncoupled Design**: $A$ is diagonal.
  - **Decoupled Design**: $A$ is triangular.
  - **Coupled Design**: $A$ has no special structure (least desirable).

- The **ideal design is uncoupled or decoupled**, facilitating independent control of functional requirements.

---

### Integration with Quality Function Deployment (QFD)

- After identifying functional requirements and design parameters, the lecture applies **QFD principles**, particularly the **House of Quality**, adapted here as the **House of Safety**.
- This framework helps to **prioritize interventions based on their effectiveness and risk reduction contribution**.
- Five categories of hazard control interventions ($H_1$ to $H_5$) are used:

| Category             | Description                                    | Effectiveness Score |
|----------------------|------------------------------------------------|---------------------|
| $H_1$                | Elimination of hazard                          | 9                   |
| $H_2$                | Substitution                                  | 7                   |
| $H_3$                | Engineering controls                          | 5                   |
| $H_4$                | Administrative controls                       | 3                   |
| $H_5$                | Personal protective equipment (PPE)          | 1                   |

- Using **incident data and risk assessment**, the risk associated with each functional requirement is quantified.
- The **priority weight for each intervention** is calculated by combining its effectiveness score and the risk importance of the related functional requirement.
- Example interventions include:
  - No flat tires to ensure better grip (substitution)
  - Fluorescent warning signs (engineering control)
  - Awareness programs (administrative control)
  - Communication of vehicle parking rules (administrative control)

---

### Practical Insights and Recommendations

- The process requires **expert knowledge** to accurately identify and decompose requirements and design parameters.
- The effectiveness of the framework depends on:
  - Quality and volume of incident/safety data.
  - Expertise of the team performing the analysis.
  - Proper classification and scoring of interventions.
- The **framework supports decision-making** by providing a **quantified prioritization of safety interventions**.
- It is emphasized that safety interventions should ideally follow the **hierarchy of hazard control effectiveness**, prioritizing elimination and substitution.
- The methodology is adaptable to various domains, such as plant safety, road safety, and workplace hazard control.

---

### Summary Table: Key Steps in Safety Intervention Design Framework

| Step                        | Description                                                                                              |
|-----------------------------|----------------------------------------------------------------------------------------------------------|
| 1. Identify Customer Domain | Define customer (workers) requirements (e.g., reduce injury frequency).                                   |
| 2. Derive Functional Req.   | Determine functional requirements addressing causes of injury (e.g., prevent road-related incidents).    |
| 3. Define Design Parameters | Specify design solutions (e.g., safety barriers, control systems).                                       |
| 4. Map Process Variables    | Detail process-level interventions (e.g., signage, training, PPE).                                       |
| 5. Classify Interventions   | Categorize interventions into $H_1$ to $H_5$ hazard control categories.                                  |
| 6. Quantify Risk & Effectiveness | Use incident data to calculate risk; assign effectiveness scores to interventions.                       |
| 7. Prioritize Interventions | Compute priority weights via House of Safety matrix for decision support.                                |

---

### Conclusion

- The lecture demonstrates the **novel application of axiomatic design and quality function deployment to safety intervention design**, providing a structured and data-driven approach to prescriptive safety analytics.
- This approach offers a **decision support system that guides safety managers in selecting and prioritizing interventions** based on risk reduction potential and intervention effectiveness.
- While complex and requiring expert input, the framework has significant potential to **improve safety outcomes in industrial and workplace environments**.
- Further development and application depend on assembling expert teams and capturing comprehensive safety data, enabling quantification and optimization of interventions.

---

### References and Further Reading

- Verma, Abhishek (2020). *Data analytics based decision support methodology for safety management in a steel plant* (PhD thesis).
- Axiomatic Design principles by Professor Suh (MIT).
- Quality Function Deployment (QFD) methodologies in product and safety design.

---

This summary captures all key points and frameworks described in the lecture while respecting the original content and avoiding unsupported extrapolations.
