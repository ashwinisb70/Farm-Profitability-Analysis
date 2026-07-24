# 🌱 Farm Profitability Analysis

## 🎯 Problem Statement

The goal of this project is to analyze whether farming is profitable by comparing the cost of cultivation with the revenue generated from crop production, and to build a regression model that estimates profit from cost, price, and yield.

---

## 📌 Project Overview

This project analyzes farm profitability using agricultural cost/yield/price data. It covers data cleaning, exploratory analysis, profitability comparisons across crops and states, and a machine learning model that predicts profit from the underlying cost drivers.

---

## 🛠️ Tools & Technologies Used

* Python (Pandas, NumPy, Matplotlib, Seaborn)
* scikit-learn (Ridge Regression, Random Forest Regressor, cross-validation)
* Power BI
* Data Analysis Techniques

---

## 📊 Dataset Description

The dataset contains the following columns:

* **Crop** – Type of crop
* **State** – Region where crop is grown
* **Cost of Cultivation (C2)** – Total cost per hectare
* **Cost of Production** – Cost per quintal
* **Yield** – Production per hectare

49 rows across 10 crops and 13 states — small, so results are treated as directional rather than production-grade (see Limitations below).

---

## ⚙️ Steps Performed

1. **Data Cleaning** — loaded via a `load_data()` function, standardized column names, added sanity-check assertions (no missing values, positive costs)
2. **Feature Engineering** (`engineer_features()`):
   * Revenue = Yield × Price
   * Profit = Revenue − Cost
   * Profit % = (Profit / Cost) × 100
3. **Exploratory Data Analysis** — summary stats, correlation heatmap (Cost/Price/Yield/Revenue/Profit), boxplots to check for outliers
4. **Profitability Analysis** — groupby comparisons of average profit by Crop and by State
5. **Machine Learning** — regression model predicting `Profit` from `Crop`, `Cost`, `Price`, `Yield`:
   * One-hot encoding for `Crop`; `State` deliberately dropped as a feature (13 categories over 49 rows would overfit)
   * Compared Ridge Regression vs. Random Forest Regressor
   * Evaluated with a hold-out test set **and** 5-fold cross-validation (a single split is too noisy at this sample size)
   * Feature importance and predicted-vs-actual plots
6. **Dashboard Creation** using Power BI

---

## 📈 Key Insights

* **48 of 49 crop/state combinations run at a loss** — cultivation cost outweighs revenue for nearly every case
* **Wheat has the highest loss among crops**
* **Price and Yield are the strongest predictors of Profit**, with Cost close behind (Random Forest feature importances)
* **Model performance is modest and fold-to-fold unstable** (5-fold CV R² has a wide standard deviation) — a direct consequence of the small dataset, and worth stating plainly rather than overselling the model
* **High production does not always mean high profitability**

---

## 📊 Dashboard

![Dashboard](pbi.png)

---

## 💡 Conclusion

Farming is not profitable in most of these cases, driven primarily by high cultivation cost relative to revenue. A regression model built on cost, price, and yield captures a meaningful — but not highly reliable — share of the variation in profit; the main constraint is dataset size, not the modeling approach.

---

## ⚠️ Limitations

* Only 49 rows — too small for a production-grade model; cross-validation scores vary a lot fold to fold
* Only 1 row has positive profit, so a profitable-vs-loss **classification** model isn't viable yet (severe class imbalance)
* Single price/cost snapshot per crop — no time trend

---

## 🚀 Future Improvements

* Collect more years/regions of data to stabilize the model
* Hyperparameter tuning with `GridSearchCV` once there's more data
* Revisit as a classification problem (profitable vs. loss-making) once class balance improves
* Add price trends over time instead of a single snapshot
* Crop recommendation system based on predicted profitability

---

## 📁 Project Structure

```
Farm-Profitability-Analysis/
├── data/
│   ├── agri_data.csv       # raw dataset
│   └── cleaned_data.csv    # cleaned + feature-engineered output
├── analysis.ipynb          # main notebook: EDA + ML
├── requirements.txt
├── pbi.png                 # Power BI dashboard screenshot
└── README.md
```

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```
