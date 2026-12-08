# AIC354 — Machine Learning Fundamentals (Assignment 03)

**Student:** M. Sameed Nasir  
**Registration No:** `SP24-BCS-031` (`SP24-BCS-A`)  
**Course Instructor:** Mam Raheela Shahzadi  
**Institution:** COMSATS University Islamabad, Sahiwal Campus  

📄 **[Download / View Completed Assignment (`Assignment-03.pdf`)](./Assignment-03.pdf)**

---

## 1. Introduction to Clustering and Artificial Neural Networks

### Unsupervised Clustering
**Clustering** is an unsupervised machine learning technique that discovers natural structure within unlabelled data by grouping similar observations together while keeping dissimilar records separate. Rather than relying on predefined class labels, clustering algorithms organize data using feature similarity, tree hierarchies, or local point density:

| Algorithm | Core Mechanism | Preset `K` Required? | Cluster Shape | Outlier Handling |
| :--- | :--- | :---: | :--- | :--- |
| **K-Means** | Iterative centroid distance minimization | Yes (via Elbow Method) | Spherical / convex | Sensitive (outliers shift centroids) |
| **Hierarchical** | Bottom-up merging or top-down splitting (Dendrogram) | No (cut tree at gap) | Flexible (depends on linkage) | Sensitive in Single Linkage |
| **DBSCAN** | Local density via radius `ε` and `MinPts` | No (auto-discovered) | Arbitrary / irregular shapes | Built-in (`Noise` isolation) |

![Unsupervised Clustering Comparison](Images/Clustering.png)

### Artificial Neural Networks (ANN) & Backpropagation
An **Artificial Neural Network (ANN)** is a supervised learning architecture built from interconnected neurons arranged into an **input layer**, one or more **hidden layers**, and an **output layer**. Incoming features are scaled by learnable **weights** (`w`), shifted by **biases** (`b`), and transformed by non-linear **activation functions** (such as `ReLU` in hidden layers and `Sigmoid` for binary classification). Training proceeds iteratively through four stages:
1. **Forward Propagation:** Input features pass layer by layer (`z = ∑ wᵢxᵢ + b`) to produce a predicted output `ŷ`.
2. **Loss Calculation:** A differentiable loss function (such as Binary Cross-Entropy) quantifies how far prediction `ŷ` deviates from the true target `y`.
3. **Backpropagation:** Using the calculus **Chain Rule**, error gradients (`∂L/∂w`, `∂L/∂b`) are propagated backward from the output layer through hidden layers to assign error responsibility to each parameter.
4. **Gradient Descent Update:** Weights and biases are nudged opposite to their gradients using learning rate `η` (`w ← w − η · ∂L/∂w`, `b ← b − η · ∂L/∂b`) to reduce error across epochs.

![Artificial Neural Network and Backpropagation](Images/ANN-Backpropagation.png)

---

## 2. Summary of Key Concepts Learned

- **Customer Segmentation with K-Means:** Standardized behavioural features prevent large-scale variables (like annual income) from dominating smaller counts; plotting **Within-Cluster Sum of Squares (WCSS)** across candidate values of `K` reveals the optimal cluster count at the **Elbow Point**, while extreme outliers can pull arithmetic-mean centroids off-centre.
- **Geographic Hotspot Detection with DBSCAN:** Using neighbourhood radius **Epsilon (`ε`)** and density threshold **`MinPts`**, DBSCAN separates **Core Points**, **Border Points**, and **Noise Points**—making it far better suited than K-Means for irregular street/neighbourhood complaint hotspots and isolated GPS anomalies.
- **Student Grouping with Hierarchical Clustering:** Agglomerative (bottom-up) and Divisive (top-down) trees visualize multi-level similarity in a **dendrogram**, where a horizontal cut across the largest vertical distance gap selects natural performance cohorts, and **Complete Linkage** avoids the chaining phenomenon of **Single Linkage**.
- **ANN Training Dynamics & Learning Rate (`η`):** Hidden neurons lack direct target labels, making backward gradient propagation essential for internal weight updates; choosing an appropriate **learning rate (`η`)** avoids both painfully slow convergence (`η` too low) and overshooting divergence (`η` too high).

---

## 3. Repository Structure

```text
AIC354-ML-Assignment/
│
├── README.md
├── Assignment-03.pdf
│
└── Images/
    ├── Clustering.png
    └── ANN-Backpropagation.png
```
