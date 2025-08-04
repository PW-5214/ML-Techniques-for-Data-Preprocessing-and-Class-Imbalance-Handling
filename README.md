
# 🧠 ML Techniques for Data Preprocessing and Class Imbalance Handling

This repository contains Jupyter Notebooks demonstrating essential techniques in **Machine Learning preprocessing** — specifically focusing on **categorical data encoding** and **handling imbalanced datasets**. These techniques are critical in ensuring that models learn effectively from data and generalize well.

---

## 📁 Notebooks

### 1. `All Encodings in ML.ipynb`
#### 🔍 Description:
This notebook provides a comprehensive overview of encoding techniques used to convert categorical variables into numerical formats suitable for machine learning models.

#### 🛠️ Topics Covered:
- Label Encoding
- One-Hot Encoding
- Ordinal Encoding
- Frequency Encoding
- Binary Encoding
- Target Encoding (Mean Encoding)

---

### 2. `Handling Imbalance.ipynb`
#### 🔍 Description:
This notebook covers practical strategies to address class imbalance in datasets — a common problem that can skew model accuracy and performance.

#### 🛠️ Techniques Included:
- Under-sampling
- Over-sampling
- Class weight adjustment in models
- Evaluation with precision, recall, F1-score

---

### 3. `SMOTE Technique.ipynb`
#### 🔍 Description:
This notebook demonstrates the **SMOTE (Synthetic Minority Over-sampling Technique)**, which synthetically generates new instances of the minority class to balance datasets more effectively.

#### 🛠️ Features:
- SMOTE explanation and visualization
- Applying SMOTE on imbalanced datasets
- Comparison before and after SMOTE
- Model performance metrics

---

## 📦 Requirements

Make sure the following libraries are installed before running the notebooks:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
```

---

## 🧪 Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ml-preprocessing-and-imbalance-handling.git
   cd ml-preprocessing-and-imbalance-handling
   ```

2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

3. Open each `.ipynb` file and run the cells sequentially.

---

## 📌 Author

- ✍️ **Your Name** (Add your actual name or GitHub handle)

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
