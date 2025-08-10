## Introduction

The company is a telecommunications service provider that offers phone, internet, and other related services to a broad customer base. The company has been facing an increasing challenge of customer churn — where customers cancel their subscriptions and switch to competitors.  
Churn is a major concern because it costs significantly more to acquire a new customer than to retain an existing one—often estimated to be five times more expensive. Losing customers results in direct revenue loss and additional marketing and operational costs to replace them. Therefore, reducing churn is vital for the company’s profitability and long-term growth.

## Project Objective

Our goal is to develop a predictive model that accurately identifies customers who are likely to churn soon. Because the business wants to proactively retain as many customers as possible, we emphasize achieving high recall to ensure we catch nearly all potential churners, even if that means accepting some false positives.

## Business Context

* **Company Type**: U.S.-based telecommunications provider offering internet, phone, and related services.  
* **Business Goal**: Identify customers who are at high risk of canceling their subscriptions so that the company can proactively intervene and reduce churn.  
* **Definition of Success**: Accurately flag customers likely to churn with high recall, allowing the business to prioritize retention efforts and minimize revenue loss.

## Project Structure
```
churn-prediction/  
│  
├── data/  
│   └── telco\_churn.csv  
│  
├── notebooks/  
│   └── Churn Prediction.ipynb  
│  
├── README.md  
└── churn prediction report.pdf
```
## Workflow Summary

### Data Collection & Setup

* Load dataset (Telco Customer Churn Dataset)  
* Import libraries and inspect structure and types

### Data Cleaning

* Drop or impute missing values in key fields  
* Convert TotalCharges to numeric (handle non-numeric entries)  
* Encode categorical variables (e.g., gender, contract type, payment method)  
* Remove duplicates  
* Convert target variable Churn to binary (Yes → 1, No → 0\)

### Exploratory Data Analysis

* Analyze churn distribution across the dataset  
* Visualize relationships between churn and key variables:  
* Tenure  
* MonthlyCharges  
* Contract type  
* Add-on services (e.g., Tech Support, Online Security)  
* Use plots (histograms, boxplots, bar charts) to identify trends and outliers

### Modeling

* Train multiple models:  
  * Logistic Regression (with and without class balance)  
  * Random Forest  
  * XGBoost  
  * LightGBM

* Evaluate using train/test split

### Evaluation Metrics

* Focus on Recall (to capture as many churners as possible)  
* Also report Accuracy, Precision, F1-score, and ROC AUC

### Business Recommendations

* Identify key drivers of churn (e.g., short tenure, month-to-month contract)  
* Recommend interventions for high-risk customers:  
  * Loyalty programs  
  * Contract upgrades  
  * Bundled services

## Key Technologies

* Python, Pandas, NumPy  
* Scikit-learn, XGBoost, LightGBM  
* Matplotlib, Seaborn (visualizations)  
* Jupyter Notebooks

## Deliverables

* Clean and well-commented Jupyter notebooks  
* Structured and readable GitHub repository  
* PDF report summarizing key findings, model performance, and business insights

