
# 📈 Trader Performance Analysis Based on Bitcoin Market Sentiment

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **trader performance on the Hyperliquid platform**. By combining market sentiment data with historical trading records, the analysis uncovers how trader behavior, leverage usage, trading frequency, and profitability change under different market conditions.

The project was completed as part of the **Primetrade.ai Data Science Intern Assignment** and demonstrates an end-to-end data analytics workflow, from data preparation to exploratory analysis and machine learning.

---

## 🎯 Objective

The primary objectives of this project are to:

- Clean and preprocess multiple datasets.
- Merge trader activity with Bitcoin market sentiment.
- Analyze trader performance during Fear and Greed market conditions.
- Identify behavioral differences in trading strategies.
- Segment traders based on their trading characteristics.
- Generate actionable trading recommendations backed by data.


---

## 📂 Dataset Description

### 1. Bitcoin Market Sentiment Dataset
Contains the daily Bitcoin Fear & Greed Index.

**Columns**
- Date
- Classification (Fear / Greed)

---

### 2. Hyperliquid Historical Trader Dataset

Contains detailed trading activity, including:

- Account
- Symbol
- Execution Price
- Trade Size
- Side (Buy/Sell)
- Timestamp
- Leverage
- Closed PnL
- Start Position
- Event Type

---

## 🛠 Tools & Libraries Used

### Programming Language
- Python 3.x

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn



### Development Environment
- Jupyter Notebook

---

# 📊 Project Workflow

### Step 1 — Data Loading

- Imported both datasets
- Verified dataset dimensions
- Examined column names and data types

---

### Step 2 — Data Preparation

- Checked missing values
- Removed duplicate records
- Converted timestamps into datetime format
- Extracted trading dates
- Merged both datasets using daily dates

---

### Step 3 — Feature Engineering

Created analytical features including:

- Daily PnL
- Win/Loss indicator
- Win Rate
- Average Trade Size
- Average Leverage
- Position Size
- Trade Frequency
- Long vs Short Ratio

---

### Step 4 — Exploratory Data Analysis

Performed statistical analysis and visualizations to compare:

- Average PnL
- Win Rate
- Trade Frequency
- Position Size
- Leverage Usage
- Long vs Short Distribution
- Correlation between numerical features

---

### Step 5 — Trader Segmentation

Grouped traders based on:

- Leverage Usage
- Trade Frequency
- Overall Profitability

---



Clusters reveal different trader behaviors and risk profiles.

---

## 📈 Sample Visualizations

The notebook includes several visualizations, such as:

- Average PnL by Market Sentiment
- Trade Frequency Comparison
- Average Leverage by Sentiment
- Long vs Short Trade Distribution
- Position Size Comparison
- Closed PnL Distribution
- Leverage vs Closed PnL Scatter Plot
- Correlation Heatmap
- Trader Cluster Visualization


# 🔍 Key Insights

After analyzing trader behavior under different market sentiments:

- Market sentiment significantly influences trader performance and trading decisions.
- Traders exhibit different leverage usage during Fear and Greed periods.
- Trade frequency varies across market conditions.
- Higher leverage is associated with greater variability in profit and loss.
- Distinct trader groups emerge based on profitability, leverage, and trading activity.

---

# 💡 Strategy Recommendations

### Strategy 1 – Risk Management During Fear

During **Fear** market conditions, traders should reduce leverage and prioritize disciplined position sizing to minimize drawdowns caused by increased market uncertainty.

---

### Strategy 2 – Controlled Momentum Trading During Greed

During **Greed** periods, traders can moderately increase trading activity while maintaining consistent risk management, as stronger market momentum may provide more profitable opportunities.

---

## 🚀 How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/vasanthkumarr-30/Trader-Performance-Analysis.git
```

### Navigate to the Project Folder

```bash
cd Trader-Performance-Analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Trade-Performance-Analysis.ipynb
```

Run all cells sequentially.

---

## 📁 Project Structure

```
Trader-Performance-Analysis/

│── data/
│   ├── fear_greed.csv
│   └── historical_data.csv
│
│── notebooks/
│   └── Trade-Performance-Analysis.ipynb
│
│── images/
│   ├── avg_pnl_sentiment.png
│   ├── leverage_distribution.png
│   ├── trader_clusters.png
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 📌 Conclusion

This project demonstrates a complete data science workflow, from data preprocessing and feature engineering to exploratory analysis, trader segmentation, and machine learning. The findings highlight how Bitcoin market sentiment influences trader behavior and performance while providing practical, data-driven recommendations that can support more informed trading decisions.

---

## 👤 Author

**Vasanth Kumar R**

- GitHub: https://github.com/vasanthkumarr-30
- LinkedIn: www.linkedin.com/in/vasanth-kumar-r-125092229


