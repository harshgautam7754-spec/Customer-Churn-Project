# 📉 Customer Churn Prediction Using Machine Learning

> *Retaining customers through predictive intelligence is the foundation of sustainable digital businesses.*

A complete end-to-end machine learning solution for predicting customer churn in the telecom domain, paired with an interactive **Gradio-based UI** for real-time predictions.

---

## 📌 Problem Statement

Telecom companies face significant revenue loss due to customer churn. This project builds a predictive system that identifies customers likely to discontinue services — enabling early, targeted retention actions like discounts, loyalty rewards, and proactive engagement.

---

## 🎯 Objectives

- Understand customer behavior patterns from usage and billing data
- Identify key churn-influencing factors through EDA
- Build and compare multiple ML classification models
- Predict churn probability with business-level interpretation
- Deploy a user-friendly real-time prediction interface using Gradio

---

## 🗂️ Dataset

**File:** `churn-bigml-20.csv`

The dataset contains **20 features** covering telecom customer account and usage details:

| Category | Features |
|----------|----------|
| Account Info | `State`, `Account length`, `Area code` |
| Plan Details | `International plan`, `Voice mail plan`, `Number vmail messages` |
| Day Usage | `Total day minutes`, `Total day calls`, `Total day charge` |
| Evening Usage | `Total eve minutes`, `Total eve calls`, `Total eve charge` |
| Night Usage | `Total night minutes`, `Total night calls`, `Total night charge` |
| International | `Total intl minutes`, `Total intl calls`, `Total intl charge` |
| Support | `Customer service calls` |
| Target | `Churn` (True/False) |

---

## 🔧 Project Pipeline

```
Raw Data → EDA → Preprocessing → Feature Engineering → Model Training → Evaluation → Gradio UI
```

### 1. Data Exploration & Cleaning
- Analyzed churn distribution across features
- Removed duplicates and handled missing values via median imputation
- Identified class imbalance in the target variable

### 2. Exploratory Data Analysis (EDA)
- Histograms, bar plots, and correlation heatmaps
- Key finding: customers with **high billing charges** and **shorter account tenure** show higher churn risk

### 3. Preprocessing
- One-hot encoding for categorical variables (`International plan`, `Voice mail plan`)
- Standard scaling for numerical features

### 4. Feature Engineering
- Created `service_usage_count` and `charge_ratio` features
- Improved model sensitivity to behavioral patterns

### 5. Model Building & Evaluation

| Model | Focus Metric |
|-------|-------------|
| Logistic Regression | Baseline |
| Random Forest ✅ | Best performer |
| Support Vector Machine | Comparison |

**Primary metric: Recall** — minimizing missed churn predictions is critical to reducing revenue loss.

---

## 🖥️ Gradio Interface

An interactive web UI built with Gradio allows real-time churn prediction:

- Input customer details (plan type, usage, charges, etc.)
- Get instant churn probability with explanatory insights
- Runs locally at `http://127.0.0.1:7860/`

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn gradio
```

### Run the Notebook

```bash
jupyter notebook Untitled.ipynb
```

### Launch the Gradio App

```bash
python app.py
# Then open http://127.0.0.1:7860/ in your browser
```

---

## 📁 Repository Structure

```
📦 customer-churn-prediction
 ├── 📓 Untitled.ipynb                     # Main Jupyter Notebook
 ├── 📄 churn-bigml-20.csv                 # Dataset
 ├── 📄 Customer_Churn_Project_Report.pdf  # Full project report
 └── 📄 README.md
```

---

## 📊 Key Insights

- **Random Forest** outperformed other models on Recall and F1-score
- Customers with **high total charges** are significantly more churn-prone
- **Frequent customer service calls** are a strong churn signal
- Engineered features improved detection of at-risk customer segments

---

## 🔮 Future Enhancements

- ☁️ Cloud-based deployment (AWS / GCP / Heroku)
- 🔄 Real-time data integration via streaming pipelines
- 🤖 Advanced ensemble and deep learning models (XGBoost, LSTM)
- 📊 Business dashboard for retention team monitoring

---

## 🏫 Project Info

**Project Statement:** 4  
**Domain:** Telecom Churn Prediction  
**Scope:** Extensible to SaaS, banking, and subscription-based industries
