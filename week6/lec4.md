### Summary: Document Classification Using K-Nearest Neighbor (KNN) in Safety and Risk Analytics

This lecture (Lecture 29, Module 6) focuses on **document classification** within the domain of **safety and risk analytics**, specifically using the **K-Nearest Neighbor (KNN)** algorithm. The context is classifying safety-related text documents such as incident reports, inspection records, and audit documents based on their textual content and associated metadata.

---

### Core Concepts and Workflow

- **Text Analytics in Safety**:  
  Text analytics problems, including classification, are pivotal for safety and risk management. Classification involves developing a predictive model that maps input features ($\mathbf{x}$) to a target class ($y$). For example, given elements of an incident path—hazardous elements, initiating events, pivotal events—the goal is to predict the **severity class** (e.g., fatal, serious, reportable).

- **Predictors and Classes**:  
  - Predictor variables ($\mathbf{x}$): Hazardous elements, initiating events, workplace inspection features, customer characteristics in loan repayment scenarios, etc.  
  - Target variable ($y$): Incident severity, workplace safety status (safe/unsafe), document class (e.g., incident, inspection, audit), or loan repayment status.

- **Training and Testing**:  
  The dataset is split into a **training set** (with known classes) and a **test set** (classes unknown). The model is trained on the training set and evaluated on the test set by comparing predicted classes to actual classes, measuring error and performance.

- **Text Document Classification**:  
  Documents are represented as vectors using **Term Frequency-Inverse Document Frequency (TF-IDF)**. This transforms textual data into a numeric matrix, enabling computation of similarity measures between documents.

- **Similarity Measure**:  
  The **cosine similarity** between two document vectors $\mathbf{d}_j$ and $\mathbf{d}_k$ is computed as:  
  $$
  \text{cosine similarity}(\mathbf{d}_j, \mathbf{d}_k) = \frac{\mathbf{d}_j \cdot \mathbf{d}_k}{\|\mathbf{d}_j\| \|\mathbf{d}_k\|}
  $$
  where $\cdot$ denotes dot product and $\|\cdot\|$ denotes vector norm.

- **K-Nearest Neighbor Algorithm**:  
  - For a new document, compute cosine similarity with all training documents.  
  - Select the top $k$ documents with the highest similarity.  
  - Assign the new document to the class with the majority vote among these $k$ neighbors.  
  - Tie situations may need additional decision logic or more data.

---

### Example Case Study: Classification of 10 Safety Narratives

- **Dataset**:  
  10 safety-related narratives/documents, labeled manually into classes such as:  
  - Process Safety  
  - Construction Safety  
  - Road Safety  
  - Workplace Safety  

- **Training/Test Split**:  
  - Training set: 8 documents (IDs 1, 2, 4, 5, 7, 8, 9, 10)  
  - Test set: 2 documents (IDs 3 and 6)

- **Procedure**:  
  1. Compute TF-IDF vectors for each document.  
  2. Calculate cosine similarity of each test document with all training documents.  
  3. For each test document, identify top $k$ nearest neighbors based on similarity.  
  4. Classify the test document by majority vote of neighbors' classes.

- **Results**:  
  - Document 3 was classified as **Road Safety**, aligning with manual labeling.  
  - Document 6 had a tie between **Workplace Safety** and **Road Safety**, illustrating ambiguity in classification with limited data.

---

### Key Insights

- **Supervised Classification**:  
  The classification here is supervised because the class labels ($y$) for training data are known. Unsupervised approaches (e.g., clustering) are mentioned for future discussion.

- **Importance of Data and Preprocessing**:  
  - Proper text preprocessing (stopword removal, stemming, lemmatization, POS tagging) is essential before vectorization.  
  - The quality and quantity of data significantly affect classifier performance and reliability.

- **Utility of KNN and Cosine Similarity**:  
  - KNN is intuitive, relying on similarity metrics to classify new documents.  
  - Cosine similarity is effective for text data due to the high dimensionality and sparsity of document vectors.

- **Limitations and Considerations**:  
  - Tie cases require additional information or larger datasets to resolve.  
  - Classification accuracy depends on the choice of $k$ and the representativeness of training data.  
  - Results from small datasets should be interpreted cautiously.

---

### Illustrative Table: KNN Classification Example (Test Document 3)

| Neighbor Document ID | Similarity to Document 3 | Known Class         |
|---------------------|-------------------------|---------------------|
| 9                   | 0.949                   | Workplace Safety    |
| 7                   | 0.933                   | Road Safety         |
| 5                   | 0.907                   | Road Safety         |
| 1                   | *Not specified*         | Process Safety      |
| 2                   | *Not specified*         | Construction Safety |

- Majority vote for Document 3: **Road Safety** (2 votes vs. 1 each for others)

---

### Summary of Mathematical Notations

| Symbol                    | Meaning                                  |
|---------------------------|------------------------------------------|
| $\mathbf{x}$              | Predictor variables (e.g., TF-IDF vectors) |
| $y$                       | Target class to predict                   |
| $\mathbf{d}_j, \mathbf{d}_k$ | Document vectors $j$ and $k$               |
| $\cdot$                   | Dot product                              |
| $\|\mathbf{d}_j\|$        | Norm (magnitude) of vector $\mathbf{d}_j$|
| $k$                       | Number of nearest neighbors in KNN      |

---

### Conclusion

This lecture demonstrates how **KNN-based document classification** can be applied in safety and risk analytics to categorize diverse safety documents efficiently. The approach relies heavily on converting text into numerical vectors (TF-IDF), computing cosine similarity, and leveraging neighbor-based classification. While the method is straightforward and interpretable, it requires sufficient and well-preprocessed data to ensure meaningful and accurate classification outcomes. The lecture also points to the importance of supervised learning and the potential for other machine learning techniques in this domain.

---

### References Cited in Lecture

- Conceptual foundations from standard texts on pattern recognition and machine learning.  
- Practical implementation hints using Python for TF-IDF computation and KNN classification.  
- Prior lectures on text analytics and document vectorization.

---

This summary is strictly based on the provided transcript and omits any external or speculative information.
