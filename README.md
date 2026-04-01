# PCA + KNN on MNIST: Accuracy vs Performance Trade-off

## 📖 Overview
This project explores the impact of **Principal Component Analysis (PCA)** on the performance of a **K-Nearest Neighbors (KNN)** classifier using the MNIST dataset.

The goal is to analyze how dimensionality reduction affects:
- Model accuracy
- Execution time
- Distance-based learning behavior

---

## 🎯 Objectives
- Apply KNN on high-dimensional image data (MNIST)
- Understand the impact of the **curse of dimensionality**
- Use PCA to reduce dimensionality
- Compare:
  - Accuracy (before vs after PCA)
  - Execution time
- Analyze trade-offs between performance and efficiency

---

## 📊 Dataset
- Dataset: **MNIST Handwritten Digits**
- Original Features: **784 (28×28 pixels)**
- Target: Digit label (0–9)

---

## ⚙️ Approach

### 1️⃣ Baseline Model (Without PCA)
- Applied KNN directly on 784-dimensional data
- Measured:
  - Accuracy
  - Execution time

---

### 2️⃣ PCA Transformation
- Applied PCA with **100 components**
- Reduced dimensionality from:
  > 784 → 100

---

### 3️⃣ Model After PCA
- Trained KNN on reduced dataset
- Compared results with baseline

---

## 📊 Results

| Model              | Accuracy | Execution Time |
|-------------------|---------|---------------|
| KNN (No PCA)      | ~0.9649 | ~14 sec       |
| KNN (PCA - 100)   | ~0.9693 | ~0.6 sec      |

---

## 🔍 Key Observations

### 1️⃣ PCA Reduced Computation Time Significantly
- Distance calculations reduced from 784 → 100 dimensions
- Result:
  > **~23x faster execution**

---

### 2️⃣ Accuracy Slightly Improved
- PCA removed noise and redundant features
- Result:
  > Improved generalization

---

### 3️⃣ Curse of Dimensionality
- KNN struggles in high-dimensional space
- Distances become less meaningful
- PCA helps by projecting data into a lower-dimensional space

---

### 4️⃣ Noise Reduction
- Raw pixel data contains noise
- PCA retains only important variance
- Leads to cleaner feature representation

---

## 📈 Visualizations (Given in the code demo)

### Explained Variance
Shows how much information is retained as components increase.

### Accuracy Comparison
Demonstrates slight improvement after PCA.

### Execution Time Comparison
Highlights massive performance gain.

---

## ⚠️ Limitations
- PCA may cause information loss if components are too low
- KNN still remains computationally expensive for very large datasets
- Results depend on number of components chosen


---

## 🛠 Tech Stack
- Python
- NumPy, Pandas
- scikit-learn
- Matplotlib

---

## 📌 Conclusion

This project demonstrates that:

> Dimensionality reduction can improve both efficiency and model performance in distance-based algorithms.

PCA helped:
- Reduce computation time drastically
- Slightly improve accuracy
- Mitigate the curse of dimensionality

---

## 💡 Key Learning

> In high-dimensional datasets, reducing features intelligently can be more beneficial than increasing model complexity.