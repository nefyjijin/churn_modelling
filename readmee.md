# Customer Churn Analysis and Prediction

This repository contains a Data Science notebook that performs Exploratory Data Analysis (EDA) and builds predictive models to identify key drivers behind customer churn and retain customers effectively.

## 📌 Project Overview
* **Objective:** Understand customer churn and identify key variables contributing to customer exit.
* **Approach:** Data Cleaning, Feature Engineering, and Exploratory Data Analysis (EDA).
* **Outcome:** Actionable business insights for customer retention.

## 📊 Dataset Summary
* **Source:** Bank Customer Churn Data (`churn_data.csv`)
* **Size:** 10,000 rows × 14 columns
* **Target Variable:** `exited` (Binary: `1` if customer exited, `0` if retained)
* **Key Features:** `creditscore`, `geography`, `gender`, `age`, `tenure`, `balance`, `numofproducts`, `hascrcard`, `isactivemember`, `estimatedsalary`

## 🛠️ Data Preprocessing & Cleaning
* Verified zero missing/null values across all attributes.
* Dropped non-informative columns (`RowNumber`, `CustomerId`, `Surname`).
* Standardized column names to lowercase for consistency.

## 📈 Tools & Libraries Used
* **Python 3**
* **Pandas & NumPy** – Data Manipulation & Feature Cleaning
* **Matplotlib & Seaborn** – Data Visualization
* **Google Colab** – Notebook Environment

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)