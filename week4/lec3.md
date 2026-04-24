### Summary of Lecture 19: Safety Data Visualization Tools (Part 1)

This lecture is part of the Safety and Risk Analytics course focusing on **descriptive safety analytics** and specifically on **data visualization tools** widely used in quality control and safety management domains. The lecture covers four of the seven classic quality control visualization tools originally introduced by Kaoru Ishikawa, a professor at Tokyo University, aimed at supporting Statistical Process Control (SPC). These tools are:

- Check Sheet
- Histogram
- Pareto Chart
- Cause and Effect Diagram (Fishbone Diagram)

---

### Key Concepts and Tools Discussed

#### 1. Check Sheet
- **Definition**: A structured, simple form used for **collecting and analyzing data** in real-time, especially during online quality or safety control.
- **Application in Safety**: Used to record incidents, unsafe acts, unsafe conditions, or inspection results systematically over a time period.
- **Purpose**:
  - Facilitates repeated observations at the same location, machine, process, or job function.
  - Helps track **frequency of incidents** by different causes, locations, or job groups.
- **Design Considerations**:
  - Define what constitutes an incident or observation clearly.
  - Specify the observation time period (daily, weekly, etc.).
  - Use check marks or tally marks to record occurrences for easy counting.
  - Trial runs help refine the form for usability.
- **Example**: Documenting incidents related to different risk control systems monthly, using tally marks to count incidents as they occur, allowing easy summation and categorization.

#### 2. Histogram
- **Definition**: A graphical tool to represent **continuous or numerical data** by grouping observations into intervals (bins) and plotting their frequency.
- **Use Case**: Primarily for continuous data such as time between incidents or failure durations; categorical data are better represented by bar charts.
- **Construction**:
  - Determine data range from minimum to maximum.
  - Divide range into equal or suitable **class intervals (bins)**.
  - Count observations in each bin (frequency).
  - Plot bins on the x-axis and frequency or relative frequency on the y-axis.
- **Interpretation**:
  - Shows the shape and behavior of the incident generation or failure process.
  - Can indicate underlying probability distributions (e.g., exponential, Weibull).
- **Example**: Monthly incident frequency due to maintenance failure distributed over time intervals (e.g., 0–90 days, 91–180 days).
- **Additional Notes**: Relative frequencies can be used to approximate empirical probabilities.

#### 3. Pareto Chart
- **Background**: Based on the **Pareto Principle (80/20 rule)** discovered by Vilfredo Pareto, noting that 80% of effects come from 20% of causes.
- **Purpose**: Identifies the **most significant causes** contributing to the majority of problems/incidents.
- **Structure**:
  - X-axis: Categories of problems (e.g., different risk control system failures).
  - Y-axis: Frequency or magnitude of incidents.
  - Includes a cumulative frequency line to visualize the impact of combined causes.
- **Interpretation**:
  - Helps prioritize problem-solving efforts by focusing on critical few causes.
  - For example, in a plant, two risk control systems might cause 80% of incidents.
- **Use**:
  - Effective in safety management to screen and focus on root causes.
  - Often used in research to highlight key issue areas.
  
#### 4. Cause and Effect Diagram (Fishbone Diagram)
- **Purpose**: To systematically identify and display potential **causes behind an incident or effect**.
- **Structure**:
  - The "head" represents the effect (incident).
  - Major "bones" represent broad cause categories (e.g., Equipment, Human, Procedure, Materials, Process).
  - Smaller branches show sub-causes and further breakdowns.
- **Usage**:
  - Requires team brainstorming and investigation.
  - Helps dissect complex problems into manageable causes.
  - Widely used in quality control, safety management, and business problem-solving.
- **Automation Potential**:
  - Modern analytics and machine learning aim to automate cause-effect diagram creation using incident data.
  - Challenges include standardizing cause categories, handling data quality issues (e.g., inconsistent naming/spelling), and integrating new causes dynamically.
- **Outcome**:
  - Enables management to visualize causes clearly.
  - Facilitates root cause analysis and targeted interventions.
  
---

### Summary Table of Visualization Tools Covered

| Tool                   | Purpose                                | Data Type          | Key Feature                                  | Application in Safety                          |
|------------------------|--------------------------------------|--------------------|----------------------------------------------|-----------------------------------------------|
| **Check Sheet**        | Data collection and frequency tally  | Categorical/Discrete| Real-time tally marks, simple form           | Record incidents, unsafe acts, inspection data|
| **Histogram**          | Data distribution and behavior       | Continuous/Numeric | Frequency distribution in intervals (bins)  | Incident times, failure durations              |
| **Pareto Chart**       | Prioritization of causes              | Categorical        | Frequency + cumulative frequency curve       | Identify critical risk control failures        |
| **Cause and Effect Diagram** | Root cause identification         | Qualitative        | Fishbone structure with cause categories     | Visualize incident causes and sub-causes       |

---

### Key Insights
- The **seven quality control tools**, initially developed for quality management, are highly applicable to **safety analytics**.
- **Check sheets** provide a foundational tool to **systematically collect safety data**.
- **Histograms** help understand the **distribution and nature of safety incidents**, revealing underlying processes.
- The **Pareto chart** is critical for **focusing safety efforts on the most impactful causes**.
- The **cause and effect diagram** is essential for **investigating and visualizing root causes** in complex safety incidents.
- Automation of these tools, especially the cause and effect diagram through **machine learning and analytics**, is promising but challenging due to data standardization and complexity.
- These tools require **team collaboration** and careful design but are immensely valuable in improving safety management and risk reduction.

---

### References Cited
- Taguchi (2005)
- Montgomery (Quality Control and Statistical Process Control literature)
- Unpublished project work (for data examples)

---

### Conclusion
This lecture thoroughly presents the first four of the seven classical quality control data visualization tools and their adaptation to safety analytics. The tools range from simple data collection (check sheets) to complex causal analysis (cause and effect diagrams), providing a **powerful framework for safety data interpretation and decision-making**. The next lecture will continue with the remaining three tools.


