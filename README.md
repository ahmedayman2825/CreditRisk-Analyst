# 💳 CreditRisk Analyst
### Credit Card Default Prediction — Machine Learning Project

<br>

## 📌 Overview

**CreditRisk Analyst** is an end-to-end machine learning project that predicts whether a credit card client will default on their next payment. Built on the well-known **UCI Credit Card Default Dataset**, this project walks through the full data science pipeline — from exploratory data analysis and feature engineering to model training, evaluation, and interpretation.

The goal is to help financial institutions identify high-risk clients early, reduce credit losses, and make smarter, data-driven lending decisions.

<br>

---

## ✨ Features

- **Exploratory Data Analysis (EDA)** — Distribution plots, correlation heatmaps, and statistical summaries to understand the dataset deeply
- **Data Preprocessing** — Handling missing values, encoding categorical features, and scaling numerical attributes
- **Feature Engineering** — Deriving meaningful signals such as payment behavior trends and utilization ratios
- **Model Training & Comparison** — Benchmarking multiple classifiers to find the best-performing model
- **Evaluation Metrics** — Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix visualizations
- **Imbalanced Class Handling** — Techniques to address the skewed default/non-default ratio

<br>

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.x |
| Notebook | Jupyter Notebook |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Dataset | UCI Credit Card Default Dataset (`.csv`) |

<br>

---

## 🚀 Installation

**1. Clone the repository**
```bash
git clone https://github.com/ahmedayman2825/data.git
cd data
```

**2. (Recommended) Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**4. Launch Jupyter Notebook**
```bash
jupyter notebook
```

<br>

---

## 📖 Usage

1. Open `porject.ipynb` in Jupyter Notebook.
2. Run all cells sequentially from top to bottom (`Kernel → Restart & Run All`).
3. The notebook will:
   - Load and explore `UCI_Credit_Card.csv`
   - Preprocess and engineer features
   - Train and evaluate machine learning models
   - Display visualizations and final performance metrics

<br>

---

## 📁 Folder Structure

```
data/
│
├── UCI_Credit_Card.csv      # Raw dataset (30,000 client records)
├── porject.ipynb            # Main analysis & modeling notebook
└── README.md                # Project documentation
```

<br>

---

## 📊 Dataset

The **UCI Default of Credit Card Clients Dataset** contains **30,000 records** from a Taiwanese bank, covering:

- **Demographics** — Gender, age, education, marital status
- **Credit Information** — Credit limit balance
- **Payment History** — Repayment status over 6 months (April–September 2005)
- **Bill & Payment Amounts** — Monthly bill statements and actual payment amounts
- **Target Variable** — `default.payment.next.month` (1 = default, 0 = no default)

> Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients)

<br>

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

<br>

---

## 🔮 Future Improvements

- [ ] Hyperparameter tuning with `GridSearchCV` / `RandomizedSearchCV`
- [ ] Implement advanced ensemble methods (XGBoost, LightGBM, CatBoost)
- [ ] Apply SMOTE or class-weight balancing for better minority-class recall
- [ ] Add SHAP values for model explainability and feature importance
- [ ] Build an interactive Streamlit or Gradio web dashboard
- [ ] Package the pipeline using `scikit-learn` Pipelines for production readiness
- [ ] Add unit tests and CI/CD integration

<br>

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ and Python</p>
