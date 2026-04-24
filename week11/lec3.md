### Summary of Lecture 53: Risk-Based Maintenance 1 (Part 1)

This lecture introduces **risk-based maintenance (RBM)** within the broader context of **prescriptive safety analytics**, highlighting its importance as a risk control system in industrial maintenance. The lecture covers maintenance policies, strategies, and methodologies, emphasizing how RBM differs from traditional maintenance approaches by incorporating risk concepts that combine failure probability and failure consequence.

---

### Core Concepts and Definitions

- **Maintenance Objective:** Ensure equipment/system operates without failure.
- **Reliability-Centered Maintenance (RCM):** Focuses only on failure prevention without considering failure consequences.
- **Risk-Based Maintenance (RBM):** Considers both failure probability and consequences (risk = failure × consequence), making it a broader and more comprehensive approach than RCM.
- **Risk Components:** 
  - Failure probability (likelihood)
  - Consequence of failure (cost, safety, environmental impacts)

---

### Evolution of Maintenance Philosophies (Timeline)

| Generation | Period          | Philosophy/Approach                                      | Key Features                                         |
|------------|-----------------|---------------------------------------------------------|-----------------------------------------------------|
| 1st        | 1940s - 1950s   | Reactive Maintenance                                    | Fix-it-when-broke, corrective, routine maintenance |
| 2nd        | 1950s - 1980s   | Planned Preventive Maintenance                          | Time-based, scheduled maintenance                    |
| 3rd        | 1980s - 1990s   | Condition-Based Maintenance                             | Proactive, monitoring health/condition of equipment |
| 4th        | 1990s - Present | Computerized Maintenance Management + Risk-Based Maintenance | Data-driven, risk-based inspection & maintenance, Total Productive Maintenance (TPM), Industry 4.0 integration |

---

### Inspection and Maintenance Strategies in Industry

- **Inspection Strategies:**
  - Risk-based proactive inspections for safety-critical systems (often daily)
  - Responsibility inspections for non-critical systems (weekly or less frequent)
  - Spot inspections, scheduled inspections (monthly/quarterly)
  - Regulatory inspections and external audits (6 months to 1 year)
  
- **Maintenance Strategies:**
  - Risk-based proactive maintenance aligned with inspection outcomes
  - Scheduled maintenance per SOPs (monthly to yearly)
  - Manufacturer-based maintenance standards (2-5 years)
  - Corrective maintenance upon failure (random)

*Note:* Strategy choice depends on equipment criticality, safety considerations, budget, and failure consequences.

---

### Risk-Based Maintenance Methodology

RBM integrates **risk assessment** and **maintenance planning**:

1. **Risk Assessment Phases:**
   - Hazard analysis
   - Likelihood (failure probability) estimation
   - Consequence assessment (financial, safety, environmental, operational losses)
   - Risk estimation (risk = probability × consequence)
   - Risk acceptance (based on standards and organizational criteria)

2. **Maintenance Planning:**
   - Prioritize inspection and maintenance activities based on quantified risk
   - High-risk components receive more frequent and thorough attention
   - Decisions made on acceptable risk levels (e.g., ALARP principle)

---

### Case Study: Blast Furnace Gas Utility System

- System divided into manageable subsystems; focus on **gas expansion turbine subsystem**
- Key turbine components identified: rotor, stator, guide vanes, blades, bearings, castings, governing system, bulbs
- Failure scenarios mapped for each component (e.g., rotor damage due to overspeed)
- Failure probabilities and consequences estimated using fault tree analysis and literature data

| Component          | Failure Probability (1/year) | Consequence (Loss Index) | Risk (Failure × Consequence)           |
|--------------------|------------------------------|--------------------------|---------------------------------------|
| Governing System   | Highest probability, large value | Lower consequence value     | Highest risk (priority for maintenance) |
| Bulbs              | Lower failure probability        | Highest consequence         | Medium risk                           |
| Other components   | Various                         | Various                    | Various                              |

- Risk prioritization indicated **governing system** as the critical maintenance focus due to highest risk.
- Used **Melchers (2001) ALARP risk acceptance criteria** to classify risk levels:

| Risk Level             | Risk Range (per year)        | Action Required                      |
|------------------------|------------------------------|------------------------------------|
| Unacceptable           | > $10^{-3}$                  | Risk must be reduced                |
| Alarm Region           | $10^{-5}$ to $10^{-3}$       | Risk reduction if reasonably practicable |
| Acceptable             | $10^{-6}$ to $10^{-5}$       | Risk acceptable                    |
| Negligible             | < $10^{-7}$                  | Risk negligible                    |

---

### Maintenance Scheduling and Risk Reduction

- For the governing system, main risk contributors identified as:
  - Oil cooler
  - Oil filter
  - Servo motor

- Fault tree analysis revealed the **top event failure probability** as 0.27 (existing), which must be reduced to $2 \times 10^{-3}$ to meet acceptable risk levels.
- Reverse fault tree analysis (simulation-based) estimated the required failure probability reductions for each basic event.
- Maintenance frequency recommendations:
  
| Component    | Current Maintenance Interval (Days) | Required Maintenance Interval (Days) to Reduce Risk |
|--------------|------------------------------------|----------------------------------------------------|
| Oil Cooler   | 132                                | Significantly reduced (more frequent maintenance)  |
| Oil Filter   | 73                                 | More frequent                                       |
| Servo Motor  | 145                                | More frequent                                       |

- Assumption: Maintenance effectiveness is the primary factor in reducing failure probabilities (acknowledged as a theoretical assumption).
- Emphasized need for **realistic evaluation** and consideration of other risk reduction measures if maintenance alone is insufficient.

---

### Key Insights and Conclusions

- **Risk-based maintenance offers a systematic approach to prioritize maintenance activities based on quantified risk, incorporating both probability and consequence of failure.**
- **RBM is a planning tool that guides maintenance scheduling and inspection frequency to optimize safety and operational reliability.**
- **The evolution from reactive to risk-based maintenance reflects increasing sophistication, aided by condition monitoring and digital technologies (Industry 4.0).**
- **Real-world application requires collaboration with plant experts to identify failure modes, probabilities, and consequences.**
- The case study demonstrates practical application of RBM, highlighting the importance of fault tree analysis and risk acceptance criteria in decision making.
- **Maintenance schedules must be adapted to achieve risk reduction targets, but practical constraints and assumptions must be carefully evaluated.**
- The methodology presented serves as a guideline and can be improved with more extensive data and refinement.
- Emphasizes the need for comprehensive **maintenance and inspection databases** to link leading and lagging indicators with failure risk.

---

### Keywords

- Risk-Based Maintenance (RBM)
- Reliability-Centered Maintenance (RCM)
- Failure Probability
- Consequence of Failure
- Fault Tree Analysis (FTA)
- Risk Assessment
- ALARP Principle
- Condition-Based Maintenance (CBM)
- Risk Acceptance
- Maintenance Planning
- Blast Furnace Gas Utility System
- Maintenance Scheduling

---

### Summary Table: Risk Acceptance Levels (Melchers, 2001)

| Risk Level     | Risk Range (per year)       | Description                      |
|----------------|-----------------------------|---------------------------------|
| Unacceptable   | $> 10^{-3}$                 | Immediate risk reduction needed |
| Alarm Region   | $10^{-5}$ to $10^{-3}$      | Risk reduction if reasonably practicable |
| Acceptable     | $10^{-6}$ to $10^{-5}$      | Risk considered acceptable       |
| Negligible     | $< 10^{-7}$                 | Risk is negligible               |

---

This lecture provides a foundational understanding of risk-based maintenance, emphasizing its role as a key risk control system and planning tool in industrial safety and reliability management.
