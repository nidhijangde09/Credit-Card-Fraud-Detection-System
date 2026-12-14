# 🏦 Credit Card Fraud Detection

An **end-to-end credit card fraud detection project** using **SQL, Python, Machine Learning, and Power BI**.

This project explores credit card transaction data, performs exploratory data analysis, identifies anomalies, builds machine learning models to classify potentially fraudulent transactions, and presents fraud patterns through visualizations and an interactive dashboard.

---

## 📂 Dataset

- **Source:** [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- **Size:** Approximately 285k transactions, with highly imbalanced classes (fraud ≈ 0.17%).
- **Features:** 30 anonymized transaction variables, plus `Amount` and `Class` (`fraud = 1`, `normal = 0`).

---

## 🔍 SQL Analysis

- Loaded transactions into a SQLite database.
- Explored transaction patterns and extracted anomalies based on:
  - **High z-score amounts** (transactions far from average spend).
  - **Unusual transaction time/location** patterns.
- Aggregated spending patterns per customer.
- Example query:

```sql
SELECT *
FROM scored
WHERE z_amount >= 3.0
ORDER BY z_amount DESC
LIMIT 10;
```

---

## 🐍 Python Analysis & Machine Learning

- **Exploratory Data Analysis (EDA)** using Pandas, Matplotlib, and Seaborn.
- **Feature scaling** using StandardScaler.
- **Classification models:**
  - Logistic Regression
  - Random Forest
  - XGBoost
- **Evaluation metrics:** Precision, Recall, F1-score, and ROC-AUC.

---

## 🎨 Clustering & Visualization

- **PCA (2D projection)** for dimensionality reduction and visualization.
- **K-Means clustering** to explore transaction groupings.
- Visualization techniques:
  - Scatter plots with centroids
  - Hexbin density plots
  - Contour density maps (Fraud vs Normal)

---

## 📊 Power BI Dashboard Preview

The project also includes a fraud analysis dashboard to present key transaction metrics and patterns in an easy-to-understand format.

![Credit Card Fraud Analysis Dashboard](fraud.jpg)

### Dashboard Highlights

- Total transactions
- Fraud transactions and fraud rate
- Total transaction amount and fraudulent amount
- Fraud cases by category
- Fraud cases by card type
- Monthly fraud trend
- State-wise fraud distribution
- Top merchants by customer count and fraud cases

### Snapshot Metrics

| KPI | Dashboard Value |
|---|---:|
| Total Transactions | 5,000 |
| Fraud Transactions | 196 |
| Fraud Rate | 3.92% |
| Total Amount | 2.50M |
| Fraudulent Amount | 95.14K |
| Fraudulent Amount % | 3.81% |

*Note: These values are the figures displayed in the dashboard screenshot. They are presented separately from the Kaggle dataset statistics above.*

---

## ⚡ Real-Time Anomaly Detection (Prototype)

A streaming-like detection prototype that:

- Standardizes an incoming transaction.
- Checks its z-score against configured thresholds.
- Flags suspicious transactions for review.

---

## 📈 Results & Observations

- Explored transaction patterns and potential anomalies through SQL and Python.
- Compared Logistic Regression, Random Forest, and XGBoost using classification evaluation metrics.
- The existing analysis identifies XGBoost as the best-performing model, with high Recall.
- SQL anomaly queries provide an additional approach to identifying outliers.

---

## ⚙️ Tech Stack

| Area | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Database & Querying | SQL, SQLite |
| Machine Learning | Scikit-learn, XGBoost |
| Dimensionality Reduction & Clustering | PCA, K-Means |
| Dashboard | Power BI |

---

## 🚀 Future Work

- Experiment with deep learning approaches such as Autoencoders and LSTMs.
- Deploy the detection workflow as a real-time fraud detection API.
- Extend dashboard monitoring and reporting.

---

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/nidhijangde09/Credit-Card-Fraud-Detection-System.git
   cd Credit-Card-Fraud-Detection-System
   ```

2. Install the required Python packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost
   ```

3. Open `Creditcard_Fraud_Detection.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells to explore the analysis and modeling workflow.

---

## 📁 Repository Files

- `Creditcard_Fraud_Detection.ipynb` — Python analysis and fraud detection notebook.
- `fraud.jpg` — Fraud analysis dashboard screenshot.
- `README.md` — Project documentation.
- `LICENSE` — Project license.

---

**This project demonstrates an end-to-end approach to exploring transaction data, identifying suspicious patterns, applying machine learning, and communicating fraud insights through a dashboard.**
