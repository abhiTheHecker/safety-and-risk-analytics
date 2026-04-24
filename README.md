# Safety and Risk analytics

This website provides a summary of the safety and risk analytics course from NPTEL. Hopefully this'll help others who have a hard time finding resources on this.

**NOTE**: Some of this stuff may be wrong due to me using AI to make this, so please verify


# Course Cheatsheet: Formulas & Important Concepts

This cheatsheet compiles important formulas, definitions, and key concepts across the 12 weeks of course material.

## Week 1

### Formulas
- $$\text{Safety} = \frac{1}{\text{Risk}}$$

### Key Concepts & Insights
- **Predictive (Foresight)**: Forecasting what will happen in the future if current trends continue.
- **Key Insight:** Hazard and accident are two sides of the same coin — hazard represents the potential condition, while accident is the realized undesired event.
- **Risk**: Expected loss or damage associated with the occurrence of a possible undesired event; a measure of hazard potential.
- **Population Exposure**: The measure of how populations or systems are exposed to risk over time or events.
- **Diagnostic (Insight)**: Understanding why something happened.
- **Incident**: A broader term than accident; includes any undesired event, with or without loss.
- **Incident**: An unplanned event that could lead to accidents or operational failures.
- **Probability Distribution**: Describes the likelihood of different outcomes, crucial for calculating expected losses and risk probabilities.
- **Conclusion:** The global and Indian safety statistics reveal alarming rates of accidents and fatalities, underscoring the urgent need for improved safety and risk management practices.
- **Accident**: An unplanned event or series of events resulting in death, injury, occupational illness, or damage to property/environment.
- **Quantity Parameters**: Quantitative measures like probability, frequency, and magnitude of loss used for numerical risk evaluation.
- **Cognitive Analytics**: A 360-degree, enterprise-wide view integrating data, insights, predictions, and actions.
- **Key Insight:** The integration of these analytics enables a comprehensive and dynamic approach to safety management, moving beyond static, reactive methods.
- **Mid-Control System**: An intermediate level of control aimed at monitoring and adjusting processes to maintain safety.
- **Expected Loss/Damage**: The statistically anticipated amount of loss calculated using probability and impact of possible incidents.
- **Descriptive (Hindsight)**: Understanding what happened in the past.
- **Sediment (Extracted Data)**: Residual or extracted information from incidents used to analyze and forecast future risks.
- **Instrumentation**: Tools and devices used for measuring, monitoring, and controlling processes.
- **Safety Ontology**: A structured framework for understanding safety-related concepts, their relationships, and controls.
- **Quality Parameters**: Qualitative factors affecting risk such as expert judgment, reliability of data, and impact severity.
- **Expert Opinion**: Knowledge provided by experienced individuals that supplements or compensates for incomplete data.
- **Safety**: The opposite of risk; inversely proportional to risk. Often expressed as $$ \text{Safety} = \frac{1}{\text{Risk}} $$
- **Preventive Control**: Control measures designed to stop incidents before they occur.
- **Hazard**: Any real or potential condition causing injury, illness, death, damage, or loss to personnel, equipment, property, or environment.
- **Prescriptive (Recommendation)**: Determining the best course of action to mitigate or prevent incidents.
- **Risk**: The measure of potential loss or damage expected from an incident or event.
- **Random Variable**: A variable whose values are outcomes of a random phenomenon, used to model uncertain events in risk assessment.

---

## Week 2

### Formulas
- $$y = f(x) + f(x,z)$$

---

## Week 3

### Formulas
- $$P(R | Y_0, Y_m) = P(R)$$
- $$P(R | Y_0, Y_m) = P(R | Y_0)$$
- $$d(i, i') = \sum_{j=1}^n \frac{1}{c_j} \left( \frac{z_{ij}}{r_i} - \frac{z_{i'j}}{r_{i'}} \right)^2$$
- $$b_i = \frac{(v_i - \min A)}{\max A - \min A} \times (\text{new\_max} - \text{new\_min}) + \text{new\_min}$$
- $$U = f(G, X, F)$$
- $$b_i = \frac{v_i}{10^j}$$
- $$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \epsilon$$
- $$b_i = \frac{v_i - \min A}{\max A - \min A} \times (\text{new\_max} - \text{new\_min}) + \text{new\_min}$$
- $$z_i = \frac{v_i - \mu}{\sigma}$$

### Key Concepts & Insights
- **Attribute Construction**: Creating new features by combining existing attributes
- **Normalization**: Rescaling numeric data into a standard range (e.g., 0–1 or -1 to +1)
- **Discretization**: Conversion of continuous variables into discrete categories or bins
- **Generalization**: Aggregating data or concepts into hierarchical higher-level categories
- **Aggregation**: Summarizing data using statistics like mean, median, mode, standard deviation
- **Z-Score Normalization**: Standardization method producing mean 0 and SD 1
- **Data Transformation**: Process of converting data into formats that improve mining efficiency and interpretability
- **Smoothing**: Technique to reduce noise/errors in data

---

## Week 4

### Formulas
- $$\text{Proportion}_{ij} = \frac{n_{ij}}{n}$$
- $$s^2 = \frac{1}{n-1} \sum_{i=1}^n (y_i - \bar{y})^2$$
- $$\bar{y} = \frac{1}{n} \sum_{i=1}^n y_i$$
- $$RR = \frac{\pi_1}{\pi_2}$$
- $$\Delta = \pi_1 - \pi_2$$
- $$IQR = Q_3 - Q_1$$
- $$OR = \frac{\omega_1}{\omega_2} = \frac{\pi_1/(1-\pi_1)}{\pi_2/(1-\pi_2)}$$
- $$\omega_i = \frac{\pi_i}{1 - \pi_i}$$

### Key Concepts & Insights
- **Stratification**: Dividing data into distinct layers to gain clearer insights and avoid misleading aggregation.
- **Pareto Chart**: Prioritization of causes
- **Control Chart**: Run chart enhanced with control limits (UCL, LCL) to identify statistically significant deviations.
- **Assignable Cause Variation**: Variation caused by specific, identifiable factors outside normal system behavior, requiring action.
- **Histogram**: Data distribution and behavior
- **Common Cause Variation**: Inherent variability in a system or process due to its design or normal operation.
- **Cause and Effect Diagram**: Root cause identification
- **Check Sheet**: Data collection and frequency tally
- **Run Chart**: Plot of data points over time showing trends and variability without control limits.

---

## Week 5

### Formulas
- $$WSCI = \frac{L(\theta_{bm})}{L(\theta)}$$
- $$\text{Benchmark Mean} = \bar{\theta} + d \times \sigma$$
- $$L(y) = k_t y^2$$
- $$L(y) = k_t \frac{1}{y^2}$$

### Key Concepts & Insights
- **Maintenance**: - Number of maintenance work requests forecasted
- **Inspection**: - % of inspection scope clearly defined for safety-critical elements

---

## Week 6

### Formulas

### Key Concepts & Insights
- **$\theta_d$**: Topic proportion vector for document $d$: fraction of each topic present in document $d$
- **Perplexity**: Measures model's ability to predict unseen data
- **Information Extraction**: Automatically populating structured databases from unstructured documents by detecting key components.
- **$z_{dn}$**: Topic assignment of the $n^{th}$ word in document $d$ (hidden variable)
- **Information Retrieval**: Extracting relevant pieces of information from large unstructured document collections.
- **Part of Speech (POS) Tagging**: Assigning grammatical categories (noun, verb, adjective, etc.) to words to resolve ambiguity.
- **Stop Word Removal**: Eliminating common words and punctuation that carry little semantic value (e.g., "the," "is," commas).
- **$\beta_k$**: Topic-word distribution vector for topic $k$: probability of each word in vocabulary for topic $k$
- **Document Standardization**: Converting documents into a uniform format (e.g., XML) readable by computer programs.
- **Tokenization**: Breaking sentences into meaningful units called tokens (mostly words).
- **Classification**: Assigning new documents to known categories using supervised learning with labeled training data.
- **Named Entity Recognition**: Identifying entities such as persons, organizations, and locations within text.
- **Phrase Recognition**: Grouping tokens into meaningful phrases (e.g., "bad road," "risk control system").
- **Document ($d$)**: A sequence of $N_d$ words, where $d = 1, 2, \ldots, D$
- **Topic ($k$)**: Probability distribution over the vocabulary; each topic is a mixture of words
- **Coherence**: Measures semantic similarity of words within topics
- **Vocabulary ($V$)**: Set of all unique words across the corpus
- **Document Collection**: Gathering large numbers of safety and risk-related documents.
- **Corpus**: Collection of $D$ documents
- **Parsing**: Structuring sentences in a tree format showing syntactic relations between words.
- **Stemming and Lemmatization**: Reducing words to their base or root form (e.g., "users," "using" → "use").
- **Clustering**: Grouping documents without predefined categories based on content similarity.
- **$w_{dn}$**: Observed $n^{th}$ word in document $d$

---

## Week 7

### Formulas
- $$P(AS_j) = P(e) \times \prod_i P(PV_i \text{ success/failure})$$
- $$Z = \left(\frac{1}{CP} - 1\right)^{1/3}$$
- $$P(\text{IE}) = P(b_1) + P(b_2) - P(b_1) \times P(b_2)$$
- $$P =$$
- $$R = P \times C$$
- $$3.38 \times 10^{-6}$$
- $$\text{Risk} = p \times c$$
- $$P(\text{Top event}) = P(\text{IE}_1) \times P(\text{IE}_2)$$
- $$P(\text{IE}_1) = P(b_1) + P(b_2) - P(b_1) \times P(b_2)$$
- $$P(PV_2 | PV_1 \text{ failure})$$
- $$\{b_1, b_3, b_4\} \quad \text{and} \quad \{b_2, b_3, b_4\}$$

### Key Concepts & Insights
- **Total**: **18**

---

## Week 8

### Formulas
- $$OR_j = e^{\beta_j}$$
- $$\pi = \frac{e^{X^T \beta}}{1 + e^{X^T \beta}}$$
- $$Gini(t) = 1 - \sum_{i=0}^{C-1} p(i|t)^2$$
- $$Error(t) = 1 - \max_i p(i|t)$$
- $$\text{Odds} = \frac{\pi}{1-\pi} = e^{X^T \beta}$$
- $$\eta_i = \log\left(\frac{\pi_i}{1 - \pi_i}\right) = X_i^T \beta$$
- $$Entropy(t) = -\sum_{i=0}^{C-1} p(i|t) \log_2 p(i|t)$$
- $$\pi_i = \frac{e^{X_i^T \beta}}{1 + e^{X_i^T \beta}}$$
- $$\log\left(\frac{\pi}{1-\pi}\right) = X^T \beta$$
- $$g(\mu) = \eta = X\beta$$

### Key Concepts & Insights
- **Entropy**: $$Entropy(t) = -\sum_{i=0}^{C-1} p(i
- **Misclassification Error**: $$Error(t) = 1 - \max_i p(i
- **Tree Growing**: Starting from the root node, recursively split nodes based on predictor variables to increase homogeneity.
- **Prediction**: Use the model to classify new observations, either by assigning a class label or by estimating class probabilities.
- **Gini Index**: $$Gini(t) = 1 - \sum_{i=0}^{C-1} p(i
- **Stopping**: Stop splitting when leaf nodes are sufficiently homogeneous or no further improvement is possible.

---

## Week 9

### Formulas
- $$\frac{TP}{TP + FP}$$
- $$\frac{TP}{TP + FN}$$
- $$\frac{1}{2} \|\mathbf{w}\|^2$$
- $$y_i (\mathbf{w}^\top \mathbf{x}_i + b) \geq 1$$
- $$\frac{TP + TN}{TP + TN + FP + FN}$$
- $$S(X) = \frac{\text{Number of transactions containing } X}{\text{Total number of transactions } N}$$
- $$L(\mathbf{w}, b, \lambda) = \frac{1}{2} \|\mathbf{w}\|^2 - \sum_{i=1}^n \lambda_i [y_i(\mathbf{w}^\top \mathbf{x}_i + b) - 1]$$
- $$\text{class}(\mathbf{z}) = \text{sign}(\mathbf{w}^\top \mathbf{z} + b)$$
- $$\text{sign}(\mathbf{w}^\top \mathbf{z} + b)$$
- $$\frac{TN}{TN + FP}$$
- $$S(X \implies Y) = \frac{|\text{transactions containing } X \cup Y|}{N}$$
- $$y_i (\mathbf{w} \cdot \mathbf{x}_i + b) \geq 1 - \xi_i, \quad \xi_i \geq 0$$
- $$\min_{\mathbf{w}, b} \frac{1}{2} \|\mathbf{w}\|^2 \quad \text{subject to constraints}$$
- $$X \implies Y$$
- $$C(X \implies Y) = \frac{S(X \cup Y)}{S(X)} = \frac{|\text{transactions containing } X \cup Y|}{|\text{transactions containing } X|}$$
- $$X \implies F \setminus X$$
- $$d = \frac{2}{\|\mathbf{w}\|}$$

### Key Concepts & Insights
- **Linearly Non-Separable (Soft Margin)**: Some points in or beyond margin, possible misclassification
- **Precision**: $$ \frac{TP}{TP + FP} $$
- **Linearly Separable (Hard Margin)**: No data points within margin; perfect separation
- **Specificity (True Negative Rate)**: $$ \frac{TN}{TN + FP} $$
- **Nonlinear Case**: Classes not separable by linear hyperplane in original feature space
- **Accuracy**: $$ \frac{TP + TN}{TP + TN + FP + FN} $$
- **Rule Support**: Proportion of transactions containing both itemsets $X$ and $Y$
- **Recall (Sensitivity)**: $$ \frac{TP}{TP + FN} $$

---

## Week 10

### Formulas

### Key Concepts & Insights
- **Case-Control Study**: Special longitudinal retrospective study comparing two or more groups (e.g., trained vs. untrained).
- **Cohort Study**: Prospective case-control design following groups over time to observe outcomes.
- **Longitudinal**: Data collected over multiple time points, can be:
- **Cross-sectional**: Collects data at a single point in time from a population/sample (e.g., maintenance workers' safety behavior).

---

## Week 11

### Formulas
- $$CI = \frac{\lambda_{\max} - n}{n - 1}$$
- $$CR = \frac{CI}{RI}$$

---

## Week 12

### Formulas

### Key Concepts & Insights
- **Causal Modeling**: Analytical approach aiming to understand cause-effect relationships between variables.
- **Endogenous Variables**: Variables influenced by one or more other variables in the model (analogous to dependent variables).
- **Indirect Effect**: Impact mediated through one or more intervening variables along a path.
- **Relative (Comparative) Fit Index**: Compares model fit against a null or baseline model.
- **Direct Effect**: The immediate impact of one variable on another through a direct path in the model.
- **Path Model**: A graphical and statistical model representing hypothesized causal and correlational relationships among variables. It uses path diagrams with arrows indicating direction and type of relationships.
- **Non-Recursive Model**: Models with bi-directional causal effects between variables, leading to more complex estimation.
- **Recursive Model**: Path models where causality flows in one direction without feedback loops (no bi-directional causation).
- **Parsimonious Fit Index**: Penalizes model complexity; balances fit with number of estimated parameters.
- **Total Effect**: Sum of direct and all indirect effects of a variable on another.
- **Exogenous Variables**: Variables not influenced by other variables within the model (analogous to independent variables).
- **Absolute Fit Index**: Measures how well the model explains data variance (similar to explained variance).

---
