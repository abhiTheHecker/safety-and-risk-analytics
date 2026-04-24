### Summary of Lecture 28: Preprocessing of Text Data (Part 2)  
**Subject:** Safety and Risk Analytics – Analysis of Safety Reports and Narratives  

This lecture continues the discussion on **text data preprocessing**, focusing specifically on generating **word vectors**, extracting **features**, and quantifying their importance using various statistical measures. The context is safety reports and narratives, where the goal is to transform unstructured text into structured, analyzable data for safety and risk analytics.

---

### Key Concepts and Processes

- **Word Vector Formation:**  
  After preprocessing steps such as tokenization, stop word removal, and lemmatization, each document or narrative is represented as a **word vector**, which is a collection of meaningful words or phrases (features) extracted from the text.

- **Features and Dictionary:**  
  - **Features** are meaningful tokens or combinations of tokens that hold significance in the domain (e.g., "metal," "leak," or "leakage of metal").  
  - A **dictionary** is the collection of all such features derived from the word vectors.  
  - Feature generation can involve single words or multi-word phrases, where multi-word features often provide better semantic insight.

- **Document-Term Matrix (DTM) or Term-Document Matrix (TDM):**  
  - Rows represent documents, columns represent terms/features.  
  - Cells contain values such as binary presence (1 or 0), term frequency (TF), or weighted values like TF-IDF.  
  - This matrix converts unstructured text into a structured format usable in machine learning.

---

### Association Measure for Feature Generation

- **Association Measure ($AM_t$)** quantifies the strength of association between words in a multi-word feature or phrase $t$.  
- Formula:

  $$
  AM_t = \text{size}(t) \times \log_{10}(\text{frequency}(t)) \times \frac{\text{frequency}(t)}{\sum_{i \in t} \text{frequency}(i)}
  $$

  where:  
  - $\text{size}(t)$ = number of words in feature $t$  
  - $\text{frequency}(t)$ = occurrences of feature $t$ in the document collection  
  - $\sum_{i \in t} \text{frequency}(i)$ = sum of frequencies of individual words in $t$  

- Example: For the phrase "trip and fall," size is 2, frequency 2 (out of 10 documents). The association measure was calculated as 0.2, indicating some degree of significance.

- **Insight:** Association measure helps identify meaningful multi-word features by evaluating how strongly words co-occur relative to their individual frequencies.

---

### Term Frequency (TF) and Inverse Document Frequency (IDF)

- **Term Frequency (TF):**  
  - Number of times a term $j$ occurs in a document $d$, denoted as $tf_{j,d}$.  
  - Higher TF indicates greater relevance but is not linearly proportional to importance.

- **Inverse Document Frequency (IDF):**  
  - Measures term rarity across the document corpus.  
  - Calculated as:

    $$
    idf_j = \log\left(\frac{N}{df_j}\right)
    $$

    where $N$ = total number of documents, $df_j$ = number of documents containing term $j$.

  - Rare terms have higher IDF, implying more informativeness.

- **TF-IDF:**  
  - Combines TF and IDF to assign a weighted importance score to terms:

    $$
    tfidf_{j,d} = tf_{j,d} \times idf_j
    $$

- **Insight:** TF-IDF balances term frequency and rarity to highlight terms more informative for distinguishing documents.

---

### Representations and Data Structures

| Representation Type    | Description                                                              | Cell Values                                        | Use Case/Notes                                  |
|-----------------------|--------------------------------------------------------------------------|---------------------------------------------------|------------------------------------------------|
| Binary Spreadsheet     | Indicates presence (1) or absence (0) of terms in documents             | 1 if term present, else 0                          | Simple, does not consider frequency             |
| Term Frequency Matrix  | Counts occurrences of each term per document                            | Number of times term appears ($tf_{j,d}$)         | Captures frequency but not informativeness      |
| TF-IDF Matrix         | Weighted matrix reflecting term importance considering corpus frequency | $tfidf_{j,d} = tf_{j,d} \times idf_j$             | Widely used in machine learning and text mining |

- **Sparse Vectors:**  
  To save storage, term frequency matrices (which contain many zeros) can be converted into sparse vector representations that record only non-zero entries.

---

### Domain-Specific Feature Extraction

- Features are selected based on **domain knowledge** in safety engineering (e.g., hazardous elements, incident causing mechanisms, threats).  
- Example features: "tundish car," "concrete slab," "trip and fall."  
- Application: Grouping terms according to the **hazard triangle vertices** (hazardous element, incident causing mechanism, threat) for safety risk analytics.

---

### Feature Selection Using Information Gain

- **Information Gain (IG)** quantifies the importance of a feature based on how well it helps classify documents into categories (e.g., unsafe condition vs. unsafe act).  
- IG is calculated using Shannon’s information theory concepts, involving:

  - $L(\text{label})$: entropy of the class labels  
  - $L_j$: entropy after splitting data based on presence/absence of term $j$  
  - $IG = L(\text{label}) - L_j$

- Probabilities are estimated using document counts with/without the term and class membership, adjusted by smoothing factors.

- **Insight:** IG helps select features that best discriminate between classes, enhancing model performance.

---

### Timeline of Analytical Steps in Text Preprocessing

| Step                            | Description                                                                       |
|--------------------------------|-----------------------------------------------------------------------------------|
| Text Preprocessing              | Tokenization, stop word removal, lemmatization, POS tagging, parsing             |
| Word Vector Generation          | Extracting tokens and phrases as vectors representing each document               |
| Feature Extraction              | Identifying meaningful single/multi-word features using association measures     |
| Construction of Term-Document Matrix (TDM) | Creating matrix with documents as rows, terms/features as columns, with frequencies or binary values |
| TF-IDF Computation              | Weighting term frequencies by inverse document frequencies                        |
| Feature Selection               | Applying Information Gain to select discriminative features                       |
| Domain-Specific Mapping         | Grouping features into hazard triangle categories (hazardous element, etc.)      |

---

### Important Insights and Conclusions

- **Preprocessing converts unstructured text into structured word vectors**, enabling quantitative analysis.  
- **Multi-word features often provide more meaningful context** than single words, especially in domain-specific applications like safety analytics.  
- **Association measures help identify significant word combinations**, aiding feature generation.  
- **TF-IDF is a critical weighting scheme**, balancing term frequency with rarity to emphasize informative terms.  
- **Sparse vector representations optimize storage by avoiding zero entries** in large term frequency matrices.  
- **Domain knowledge is essential** for meaningful feature selection and mapping features to relevant safety concepts.  
- **Information gain provides a formal method to select features** that improve classification accuracy by quantifying their discriminative power.  
- Practical application includes **generating hazard triangles from narrative data using text analytics and machine learning**, which is feasible but requires expert input and algorithmic rigor.

---

### References

- West et al., 2010 (Source for association measure and information gain formulas)  
- Shannon Information Theory (Basis for entropy and information gain calculations)

---

This lecture lays the groundwork for transforming raw safety narratives into structured data, extracting meaningful features, and selecting the most relevant ones for analytics, classification, and risk assessment in safety engineering domains.
