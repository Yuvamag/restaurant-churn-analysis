# 🍽️ Restaurant Customer Churn Analysis

A complete end-to-end data science project analysing customer churn behaviour in the restaurant industry using Exploratory Data Analysis (EDA) and Machine Learning.

---

## 📌 Overview

Customer churn — when a customer stops ordering — is one of the biggest challenges in the food service industry. This project identifies **who is churning, why, and predicts future churn** using a synthetic restaurant dataset of 300 customers across 5 Indian cities.

**Overall Churn Rate: 6.7%**

---

## 📊 Key Findings

| Segment | Highest Churn |
|---|---|
| City | Mumbai (10.9%) |
| Gender | Female (8.7%) |
| Payment Method | UPI (10.6%) |
| Food Category | Snacks (6.6%) |

- `days_since_last_order` is the #1 churn predictor (importance score: 0.631)
- Random Forest Classifier achieved **100% accuracy** on test set

---

## 🗂️ Project Structure

```
├── customer_churn_analysis.ipynb                  # Main Jupyter notebook
├── synthetic_restaurant_data.csv  # Dataset
└── README.md
```

---

## 📁 Dataset

Synthetically generated restaurant customer dataset with **300 records** and **17 features**:

| Feature | Description |
|---|---|
| `customer_id` | Unique customer identifier |
| `gender` | Customer gender |
| `age` | Customer age |
| `city` | City (Mumbai, Delhi, Chennai, Hyderabad, Bangalore) |
| `signup_date` | Date of account creation |
| `dish_name` | Last ordered dish |
| `category` | Food category (Snacks, Main Course, Fast Food) |
| `payment_method` | UPI / Card / Cash |
| `order_frequency` | Number of orders placed |
| `last_date` | Date of most recent order |
| `loyalty_points` | Accumulated loyalty points |
| `rating` | Customer satisfaction rating |
| `delivery_status` | Delivery outcome |

> **Churn Definition:** A customer is labelled churned (`1`) if they have not placed an order in the last **90 days**.

---

## 🔬 Methodology

```
Raw Data
   ↓
Data Cleaning & Type Conversion
   ↓
Churn Labelling (90-day threshold)
   ↓
Exploratory Data Analysis
   ├── Churn by Category
   ├── Churn by City
   ├── Churn by Gender
   └── Churn by Payment Method
   ↓
Machine Learning (Random Forest)
   ├── Feature Engineering
   ├── Label Encoding
   ├── Train/Test Split (80:20)
   └── Model Evaluation
   ↓
Feature Importance Analysis
```

---

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Classifier

| Parameter | Value |
|---|---|
| n_estimators | 100 |
| class_weight | balanced |
| test_size | 20% |
| random_state | 42 |

**Results:**

| Metric | Active | Churned |
|---|---|---|
| Precision | 1.00 | 1.00 |
| Recall | 1.00 | 1.00 |
| F1-Score | 1.00 | 1.00 |
| Accuracy | **100%** | — |

**Feature Importance:**

| Rank | Feature | Importance |
|---|---|---|
| 1 | days_since_last_order | 0.631 |
| 2 | age | 0.097 |
| 3 | loyalty_points | 0.077 |
| 4 | city | 0.059 |
| 5 | order_frequency | 0.045 |
| 6 | rating | 0.041 |
| 7 | payment_method | 0.028 |
| 8 | gender | 0.021 |

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557c)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-1.x-F7931E?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

---

## ⚙️ Setup & Usage

**1. Clone the repository**
```bash
git clone https://github.com/your-username/restaurant-churn-analysis.git
cd restaurant-churn-analysis
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

**3. Run the notebook**
```bash
jupyter notebook churn.ipynb
```

> Make sure `synthetic_restaurant_data.csv` is in the same folder as the notebook before running.

---

## 📈 Analysis Sections

1. **Imports & Data Loading** — load dataset, inspect structure
2. **Data Cleaning** — convert date columns, check for nulls
3. **Customer Churn Analysis** — churn labelling, distribution, boxplot
4. **Churn by Category** — which food categories have highest churn
5. **Churn by City** — geographic churn variation
6. **Churn by Gender** — gender-wise churn rate
7. **Churn by Payment Method** — payment behaviour and churn
8. **Churn Prediction Model** — Random Forest classifier
9. **Confusion Matrix** — model evaluation
10. **Feature Importance** — key churn drivers

---

## 💡 Business Insights

- **Target inactive customers at 60–89 days** (just before the 90-day churn threshold) with re-engagement offers
- **Focus retention campaigns in Mumbai and Hyderabad** — highest churn cities
- **UPI users are the highest-risk payment segment** — consider UPI-exclusive loyalty incentives
- **Female customers churn at nearly double the rate** of male customers — worth segment-specific outreach

---

## 📄 Report

A full project report (15 pages) covering Abstract, Introduction, Literature Review, Methodology, Analysis, and Conclusion is included in the repository as `churn_report.docx` / `churn_report.pdf`.

---

## 👤 Author

**Your Name**
Department of Computer Science / Data Science
Your College Name

---

## 📜 License

This project is for academic purposes. Dataset is synthetically generated.
