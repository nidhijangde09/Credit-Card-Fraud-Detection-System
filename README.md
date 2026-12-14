# 🏦 Credit Card Fraud Detection

An **end-to-end fraud detection project** using **SQL + Python**.
The project explores credit card transaction data, identifies anomalies, builds machine learning models to classify fraudulent transactions, and visualizes transaction patterns using clustering and PCA.

---

## 📂 Dataset

* **Source**: [Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)
* **Size**: \~285k transactions, with highly imbalanced classes (fraud ≈ 0.17%)
* **Features**: 30 anonymized transaction variables + `Amount` + `Class` (fraud = 1, normal = 0)

---

## 🔍 SQL Analysis

* Loaded transactions into a SQLite database.
* Extracted anomalies based on:

  * **High z-score amounts** (transactions far from average spend).
  * **Unusual transaction time/location** patterns.
* Aggregated **spending patterns per customer**.
* Example query:

```sql
SELECT * 
FROM scored 
WHERE z_amount >= 3.0 
ORDER BY z_amount DESC 
LIMIT 10;
```

---

## 🐍 Python Analysis & Modeling

* **Exploratory Data Analysis (EDA)** with Pandas, Matplotlib, Seaborn.
* **Feature scaling** with StandardScaler.
* **Classification Models**:

  * Logistic Regression
  * Random Forest
  * XGBoost (best performing)
* **Metrics**: Precision, Recall, F1-score, ROC-AUC

---

## 🎨 Clustering & Visualization

* **PCA (2D projection)** for visualization.
* **KMeans clustering** to observe transaction grouping.
* Multiple visualization styles:

  * Scatter plots with centroids
  * Hexbin density plots
  * Contour density maps (Fraud vs Normal)

---

## ⚡ Real-Time Anomaly Detection (Prototype)

* Streaming-like detection pipeline:

  * Standardizes incoming transaction
  * Checks z-score against thresholds
  * Flags suspicious transactions for review

---

## 📊 Results

* Fraud transactions are **highly separable** after scaling + PCA.
* **XGBoost** achieved the best detection performance with high Recall.
* SQL anomaly queries help detect **outliers missed by models**.

---

## 🚀 Future Work

* Implement deep learning (Autoencoders, LSTMs).
* Deploy as **real-time fraud detection API**.
* Integrate with **dashboard (Streamlit / PowerBI)** for monitoring.

---

## ⚙️ Tech Stack

* **SQL**: SQLite (transaction queries & anomaly detection)
* **Python**: Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn
* **Visualization**: PCA, Clustering, Density Plots

---

## 📌 How to Run

1. Clone this repo
2. Install requirements

   ```bash
   pip install -r requirements.txt
   ```
3. Run SQL analysis (`fraud.db` is auto-created in Colab)
4. Open `Fraud_Detection.ipynb` to explore the Python pipeline

---

✨ **This project demonstrates the power of combining SQL for data exploration and Python ML for predictive modeling in fraud detection.**

---

Would you like me to also generate a **`requirements.txt`** file for this repo (so users can directly `pip install -r requirements.txt`)?
