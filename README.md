<div align="center">

# 💳 Credit Card Default Prediction

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
![Dataset](https://img.shields.io/badge/Dataset-30%2C000%20records-blue?style=for-the-badge)
![Features](https://img.shields.io/badge/Features-23%20columns-orange?style=for-the-badge)

**An end-to-end machine learning pipeline predicting credit card payment default — from raw UCI data through EDA, preprocessing, and model evaluation.**

[📓 View Notebook](./porject.ipynb) · [📂 Dataset](./UCI_Credit_Card.csv) · [🐛 Report Bug](https://github.com/ahmedayman2825/data/issues)

</div>

---

## 📌 Overview

<!-- Add project context here — e.g. course name, university, semester -->
<!-- e.g. "This project was developed as part of the Machine Learning / Data Science course at Alexandria University ..." -->

This project builds a **binary classification model** to predict whether a credit card client will **default on their next payment**, using the well-known **UCI Default of Credit Card Clients Dataset** — a real-world financial dataset of **30,000 Taiwanese bank clients** collected over six months in 2005.

The pipeline covers the full data science workflow: exploratory analysis, feature understanding, preprocessing, model training, and evaluation. The target variable is `default.payment.next.month` (1 = default, 0 = no default), making this a classic imbalanced binary classification problem with direct business value for credit risk assessment.

---

## ✨ Features

| Feature | Description |
|---|---|
| **Exploratory Data Analysis** | Distribution plots, class balance analysis, correlation heatmaps, and demographic breakdowns |
| **Data Preprocessing** | Encoding categorical features, scaling numerical attributes, and train/test splitting |
| **Feature Engineering** | Payment behavior trends, utilization ratios, and derived risk indicators |
| **Model Training** | Training and comparing multiple classifiers to identify the best performer |
| **Evaluation Metrics** | Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix |
| **Class Imbalance Handling** | Strategies to address the skewed default/non-default distribution (~22% default rate) |

---

## 🗂️ Dataset

**`UCI_Credit_Card.csv`** — **30,000 client records** from a Taiwanese bank

| Column | Description |
|---|---|
| `ID` | Client identifier |
| `LIMIT_BAL` | Credit limit (NT dollar) |
| `SEX` | Gender (1 = male, 2 = female) |
| `EDUCATION` | Education level (1–4) |
| `MARRIAGE` | Marital status (1 = married, 2 = single, 3 = other) |
| `AGE` | Age in years |
| `PAY_0`–`PAY_6` | Repayment status for April–September 2005 |
| `BILL_AMT1`–`BILL_AMT6` | Bill statement amounts (April–September) |
| `PAY_AMT1`–`PAY_AMT6` | Actual payment amounts (April–September) |
| `default.payment.next.month` | **Target** — 1 = default, 0 = no default |

> Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients)

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and manipulation |
| `numpy` | Numerical operations and array handling |
| `matplotlib` | Base plotting and figure customization |
| `seaborn` | Statistical visualizations (heatmaps, distributions) |
| `scikit-learn` | Preprocessing, model training, and evaluation metrics |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ahmedayman2825/data.git
cd data

# 2. (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Run the Notebook

```bash
jupyter notebook porject.ipynb
```

Run all cells top-to-bottom (`Kernel → Restart & Run All`).

---

## 📈 Analysis Walkthrough

```
Load UCI_Credit_Card.csv  (30,000 records × 25 columns)
    → Inspect shape, dtypes, null values
    │
    ├── Exploratory Data Analysis
    │     → Class distribution (default vs. non-default)
    │     → Demographic breakdowns (age, gender, education, marriage)
    │     → Payment history patterns (PAY_0 – PAY_6)
    │     → Correlation heatmap across all features
    │
    ├── Preprocessing
    │     → Encode categorical variables
    │     → Scale numerical features
    │     → Train / test split
    │
    ├── Model Training
    │     → Fit classifiers on training set
    │     → Predict on test set
    │
    └── Evaluation
          → Confusion Matrix
          → Classification Report (Precision, Recall, F1)
          → ROC-AUC Score
```

---

## 📊 Plots & Visualizations

### Class Distribution

<img width="589" height="455" alt="image" src="https://github.com/user-attachments/assets/bc71902a-e6d3-48d9-86ff-6ba2013072ec" />

```
[ Plot Placeholder — Class Balance ]
```

### Age Distribution

<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/9c924c46-f1c0-4d44-9d7f-1b83f4b0863e" />

```
[ Plot Placeholder — Age Distribution ]
```

### Credit Limit vs Default

<img width="567" height="455" alt="image" src="https://github.com/user-attachments/assets/af29bc54-71fc-4f41-ac5e-e49177d4ebc5" />

```
[ Plot Placeholder — Credit Limit vs Default ]
```

### Correlation Heatmap

<img width="975" height="749" alt="image" src="https://github.com/user-attachments/assets/6d5cd5f2-df0b-49e4-b88a-1e70b7d9a103" />

```
[ Plot Placeholder — Correlation Heatmap ]
```

### Confusion Matrix

<img width="548" height="455" alt="image" src="https://github.com/user-attachments/assets/bcd4acfb-f643-4036-b470-cd9d073e3bcb" />

```
[ Plot Placeholder — Confusion Matrix ]
```

### ROC Curve

<img width="691" height="470" alt="image" src="https://github.com/user-attachments/assets/ccd77568-4d61-4113-a95c-4c905a95de95" />

```
[ Plot Placeholder — ROC Curve ]
```

---

## 📁 Repository Structure

```
data/
│
├── UCI_Credit_Card.csv      # Raw dataset (30,000 client records)
├── porject.ipynb            # Main analysis & modeling notebook
└── README.md                # Project documentation
```

---

## 🔭 Future Improvements

- [ ] Hyperparameter tuning with `GridSearchCV` / `RandomizedSearchCV`
- [ ] Implement advanced ensemble methods (XGBoost, LightGBM, CatBoost)
- [ ] Apply SMOTE or class-weight balancing for better minority-class recall
- [ ] Add SHAP values for model explainability and feature importance
- [ ] Build an interactive Streamlit or Gradio web dashboard
- [ ] Package the pipeline using `scikit-learn` Pipelines for production readiness

---

## 👤 Contributors

 **Ahmed Ayman**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eng-ahmed-ayman/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedayman2825)

**Ahmed Tawfik**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ah-mo-tawfik/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/tAwFiK2005)

**Ashraf Khamis**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashraf-k-eesa-b8b8802b4)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ashrafeesa)

**Ahmed Abdelwahab**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-abdalwahab/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedabdalwahab)

**Ahmed Emad**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-zamel09/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedZamel09)

---

<div align="center">
  <sub>If you found this project useful, consider giving it a ⭐</sub>
</div>
