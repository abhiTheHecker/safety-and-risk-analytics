[00:00:00]  
**Introduction to Data Quality in Safety and Risk Analytics**  
- The lecture focuses on **data quality assessment and pre-processing** within safety and risk analytics.  
- Emphasizes the critical principle: **"Garbage in, garbage out"** — poor quality data leads to poor model results, whether statistical, machine learning, or data mining models.  
- Understanding and ensuring **data quality dimensions** is essential for meaningful analytics outcomes in safety and risk contexts.  
- The foundational reference for data quality dimensions is the paper by **Wang and Strong (1996)**.

[00:01:24]  
**Four Broad Categories of Data Quality (Wang and Strong, 1996)**  
- Intrinsic Data Quality  
- Contextual Data Quality  
- Representational Data Quality  
- Accessibility Data Quality  

These categories encompass multiple dimensions that define the overall quality of data.

[00:02:20]  
**Specific Dimensions Under Each Quality Category**  
- **Intrinsic Data Quality:**  
  - Believability  
  - Accuracy  
  - Objectivity  
  - Completeness  
  - Traceability  
  - Reputation  
  - Variety of Data Sources  

- **Contextual Data Quality:**  
  - Value-added  
  - Relevancy  
  - Timeliness  
  - Appropriate Amount  
  - Flexibility  

- **Representational Data Quality:**  
  - Interpretability  
  - Representational Consistency  
  - Concise Representation  
  - Ease of Understanding  

- **Accessibility Data Quality:**  
  - Accessibility  
  - Cost-effectiveness  
  - Security  

[00:03:13]  
**Qualitative vs Quantitative Assessment of Data Quality**  
- Many data quality dimensions are **subjective and qualitative**, requiring qualitative schemes for assessment.  
- For example, **believability** depends on the credibility of data sources, collection process, and storage, which is often subjective.  
- Qualitative expert judgment is necessary in many cases, especially in safety data involving human factors.

[00:04:05]  
**Intrinsic Data Quality: Believability**  
- Defined as the extent to which data are accepted as **true, real, and credible**.  
- Example: Behavioral safety data collected via observations, interviews, or sensor data.  
- Observed data (e.g., from cameras, sensors) tend to be more believable than interview data.  
- Believability depends on:  
  - The method of data collection  
  - The data source (e.g., workers, supervisors, experts)  
  - Potential biases like fear or misunderstanding affecting responses  

[00:06:32]  
**Intrinsic Data Quality: Accuracy**  
- Defined as the extent to which data are **correct, reliable, certified, and free of error**.  
- Examples of highly accurate instruments: Vernier calipers, calibrated pressure gauges.  
- Human error introduces uncertainty; measurement accuracy varies by instrument and calibration frequency.  
- Accuracy here refers to **measurement accuracy**, not modeling accuracy.  
- Measurement scales can be hardware-based or software-based.  

[00:08:37]  
**Additional Intrinsic Dimensions**  
- Objectivity: Data should be **unbiased and impartial**.  
- Completeness: Data should cover the **entire scope and boundary** of the task.  
- Traceability: Data should be **well documented, verifiable, and attributable** to a source.  
- Reputation: Trust in the data depends on the **source’s credibility**—primary data collection is more trusted than secondary sources.  
- Variety: Data availability from **multiple sources** adds value and robustness.

[00:10:40]  
**Contextual Data Quality**  
- Depends heavily on the **context and goal** of the data use.  
- Dimensions include:  
  - **Value-added:** Data should provide **benefits or advantages** in analysis or decision-making.  
    - Example: Risk control or maintenance data that improve inspection processes or workplace safety.  
  - **Relevancy:** Data must be **applicable to the task at hand**.  
    - Example: Production data may not be relevant when assessing safety performance; incident data might be more relevant.  
  - **Timeliness:** Data should be **current and appropriate to the timeframe** of the analysis.  
    - Example: Behavioral data from 10 years ago may not reflect current workforce attitudes or technology changes.  
  - **Ease of Operation, Flexibility, and Appropriate Amount:** Data should be manageable and adaptable to analysis needs.  

[00:15:59]  
**Representational Data Quality**  
- Ensures data are easily interpretable and understandable. Key dimensions:  
  - **Interpretability:** Data should be in an **appropriate language and units**, with clear data definitions.  
    - Challenges include data in different languages or inconsistent hazard definitions.  
  - **Ease of Understanding:** Data should not require excessive explanation.  
  - **Representational Consistency:** Data must be consistently represented without spelling errors, unit mismatches, or inconsistent wording—often a problem in human-entered data.  
  - **Concise Representation:** Particularly for textual or event data, representation should be **succinct yet comprehensive**, enabling clear separation of pre-event, event, and post-event details.

[00:21:22]  
**Accessibility Data Quality**  
- Covers issues related to the **availability and security** of data:  
  - **Accessibility:** Data should be **easily and quickly retrievable**.  
  - **Cost-effectiveness:** The cost of data collection should be justified by the benefits of analysis.  
  - **Security:** Data must be **protected from unauthorized access**, especially when shared across organizations or third parties.

[00:24:09]  
**Practical Data Quality Assessment**  
- When working with actual safety incident or accident data:  
  - Confirm that **attributes or variables are clearly defined**.  
  - For **categorical data**, check for inconsistent category naming or spelling variations.  
  - For **numeric data**, it is easier to assess quality through numerical ranges and consistency.  
  - Safety and risk data often combine **numeric and non-numeric (textual) data**, complicating assessment.  
- A practical approach is to use **expert judgment** on each data quality dimension, scoring on a scale (e.g., 1 to 5), to quantify quality.  
- Multiple experts can provide aggregated scores for more robust assessment.

[00:27:27]  
**Contextual Quality Depends on Goal Clarity**  
- The **goal or objective** of the analysis is critical to evaluate contextual data quality.  
- Example: Behavioral safety data might be valuable for understanding behavior but not suitable for accident prediction if no accident linkage data exist.  
- Clear goal definition allows better assessment of whether data are contextually suitable.

[00:29:29]  
**Concept of Information Quality (Pipino and Kennedy, 2002; 2014)**  
- Data is collected to produce **meaningful information and insights**.  
- The **quality of information** depends on:  
  - **Goal ($G$):** The objective of analysis (description, prediction, classification, decision-making).  
  - **Data ($X$):** The dataset collected for the goal.  
  - **Analysis Technique ($F$):** Methods used to extract insights from data.  
  - **Utility ($U$):** The usefulness or value of the insights derived.  

Expressed as a function:  
$$ U = f(G, X, F) $$

- High-quality information means that the data and methods aligned with the goal produce **useful and accurate insights**, measured by performance metrics like accuracy or precision.

[00:34:12]  
**Selecting Data and Evaluating Utility**  
- Choose data attributes based on their **utility for the intended goal**.  
- Some variables may have **predictive power**, others explanatory power.  
- Data collected for prediction may be less useful for decision-making or optimization, and vice versa.  
- Understanding these distinctions is critical for effective safety and risk analytics.

[00:35:32]  
**Phases of Information Quality Assessment**  

| Phase | Description                                                                                       |
|-------|-------------------------------------------------------------------------------------------------|
| 1     | Understand data attributes, types, and constants; quantify data quality through dimensions.      |
| 2     | Assess quality of goals and objectives that the data is intended to address.                      |
| 3     | Evaluate the effectiveness of analysis methods in achieving the objectives with the data.        |
| 4     | Combine assessments from previous phases to obtain final scores reflecting overall information quality. |

- This phased approach integrates **data quality, goal clarity, and analysis capability** to provide a comprehensive evaluation of data's usefulness.

[00:36:51]  
**Summary and Final Remarks**  
- Data quality in safety and risk analytics is multi-dimensional and depends on intrinsic, contextual, representational, and accessibility factors.  
- Many dimensions are qualitative and require expert judgment for assessment.  
- The **alignment of data, goals, and analysis method** determines the ultimate **information quality** and usefulness of insights.  
- Understanding these concepts is essential for improving safety outcomes through reliable analytics.  
- The lecture concludes with thanks for the audience's attention and patience.

---

**Key Takeaways:**  
- **Data quality is foundational** to valid safety and risk analytics.  
- **Four categories and multiple dimensions** provide a structured way to assess data quality.  
- **Goal clarity is critical** to interpret and assess data quality contextually.  
- **Information quality is a function of goal, data, and analytic method**, guiding the utility of insights.  
- Qualitative assessment and expert input are often necessary to evaluate complex data quality dimensions.
