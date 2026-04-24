### Summary of Lecture 40: Classification and Regression Tree (CART)

This lecture provides a comprehensive overview of the **Classification and Regression Tree (CART)** methodology, focusing particularly on its application as a classification tree model within predictive safety and risk analytics.

---

### Core Concepts and Definitions

- **CART** is a **decision tree-based classification model** that uses a **binary recursive partitioning algorithm**.
- The tree is constructed by **splitting nodes into exactly two branches** repeatedly until certain stopping criteria related to node homogeneity are met.
- It is a **supervised learning algorithm** that requires:
  - Predictor variables: $X = (X_1, X_2, ..., X_p)$
  - Class variable (response): $Y$ (categorical for classification)
- The tree consists of three types of nodes:
  - **Root node:** Starting node with no incoming edges and only outgoing edges.
  - **Internal nodes:** Nodes with both incoming and outgoing edges that are further split.
  - **Leaf nodes:** Terminal nodes with incoming edges but no further splits (no outgoing edges), ideally homogeneous in class.

---

### CART Process Model

The CART development process follows three major steps:

| Step           | Description                                                                                   |
|----------------|-----------------------------------------------------------------------------------------------|
| **Tree Growing**   | Starting from the root node, recursively split nodes based on predictor variables to increase homogeneity. |
| **Stopping**       | Stop splitting when leaf nodes are sufficiently homogeneous or no further improvement is possible.        |
| **Prediction**     | Use the model to classify new observations, either by assigning a class label or by estimating class probabilities. |

- Splitting continues as long as improvement in homogeneity is observed and stopping criteria are not met.
- Stopping criteria include:
  - All observations in a node belong to the same class.
  - All observations have identical attribute values, making further splits non-informative.

---

### Splitting Mechanism and Impurity Measures

- At each node, the algorithm evaluates all possible splits across all predictor variables.
- For categorical variables with multiple categories, all possible binary splits (combinations) are considered.
- For continuous variables, splits are created by thresholding (e.g., $X < t$ vs. $X \geq t$).

**Key concept:** Choosing the *best split* depends on maximizing the *improvement* in node purity, measured by impurity functions.

#### Common impurity measures used:

| Impurity Measure       | Definition                                                                                              |
|-----------------------|---------------------------------------------------------------------------------------------------------|
| **Entropy**           | $$Entropy(t) = -\sum_{i=0}^{C-1} p(i|t) \log_2 p(i|t)$$ where $p(i|t)$ is the proportion of class $i$ at node $t$. |
| **Gini Index**        | $$Gini(t) = 1 - \sum_{i=0}^{C-1} p(i|t)^2$$ measuring class impurity at node $t$.                         |
| **Misclassification Error** | $$Error(t) = 1 - \max_i p(i|t)$$ representing the fraction of misclassified observations at node $t$.     |

- The **best split** is the one that **maximizes impurity reduction (gain)**:
  
  $$
  Gain = I(parent) - \sum_{j=1}^k \frac{n_j}{n} I(child_j)
  $$

  where:
  - $I(\cdot)$ is the impurity measure,
  - $n$ is the number of observations at the parent node,
  - $n_j$ is the number of observations in child node $j$,
  - $k$ is the number of child nodes (here $k=2$ for binary splits).

---

### Example: Age as a Predictor for Chronic Disease

- Target variable $Y$: Status of chronic disease (Yes/No).
- Predictor variable: Age groups (Young, Middle-aged, Old).
- Total observations: 76 workers (55 with disease, 21 without).
- CART evaluates all possible binary splits for age categories:
  - Split 1: Young vs. (Middle-aged + Old)
  - Split 2: Middle-aged vs. (Young + Old)
  - Split 3: Old vs. (Young + Middle-aged)
- For each split, the **Gini index** (or other impurity measures) is calculated for child nodes, weighted by the number of observations.
- The split with the **lowest weighted impurity sum** is selected.
- In the example, the third split (Old vs. Young + Middle-aged) provides the minimum impurity and is chosen.

---

### Prediction and Model Evaluation

- After tree construction, CART can predict:
  - **Class label** (point prediction) for new observations.
  - **Class probabilities** (distribution prediction), giving the probability that the new observation belongs to each class.
- Distributional predictions are preferred as they provide more information about uncertainty.

---

### Overfitting and Underfitting in CART

- **Overfitting** occurs when the tree fits the training data too closely but performs poorly on test data.
- **Underfitting** occurs when the tree is too simple, failing to capture underlying patterns.
- Effective CART modeling requires:
  - Proper stopping criteria.
  - Validation using separate test data.
  - Balance between model complexity and generalization.
- Understanding overfitting/underfitting is crucial but was left for further study and self-review.

---

### Key Insights and Takeaways

- CART uses **binary recursive partitioning** to build classification trees.
- **Node impurity measures** (entropy, Gini, misclassification error) guide the selection of splits.
- The goal is to **maximize impurity reduction (gain)** at each split.
- CART handles both **categorical and continuous predictors**, converting continuous variables into categorical splits.
- The **final tree** consists of root, internal, and leaf nodes, where leaf nodes represent homogeneous groups.
- CART provides interpretable **rule-based classifications** and can identify **important predictor variables**.
- **Model validation on test data** is essential to avoid overfitting and ensure predictive accuracy.

---

### Summary Table: CART Model Components

| Component               | Description                                                      |
|------------------------|------------------------------------------------------------------|
| Algorithm Type         | Binary recursive partitioning                                   |
| Nodes                  | Root (start), Internal (splittable), Leaf (terminal, homogeneous) |
| Inputs                 | Predictor variables $X$, Class variable $Y$ (categorical)       |
| Outputs                | Decision tree, class labels, class probabilities, important predictors |
| Splitting Criterion    | Maximize impurity reduction via entropy, Gini index, or error  |
| Stopping Criteria      | Homogeneous leaf nodes or no further improvement possible       |
| Prediction             | Class assignment or class probability distribution              |
| Risks                  | Overfitting and underfitting (requires careful model tuning)    |

---

This lecture provides a detailed foundation for understanding how CART models are constructed, evaluated, and applied for classification problems, emphasizing the importance of impurity measures and the recursive binary splitting process.
