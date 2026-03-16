# Bank Marketing Campaign Conversion Analysis

This project analyzes the UCI Bank Marketing dataset to understand factors influencing campaign conversion and customer subscription to term deposits. The project combines exploratory data analysis and machine learning models to identify key drivers of conversion and generate actionable business insights.

---

## Dataset Information

Dataset: UCI Bank Marketing Dataset  

Total Records: Approximately 45,000 customer records  

Target Variable:  
y → Indicates whether the client subscribed to a term deposit  

0 → No  
1 → Yes  

The dataset includes customer demographics, financial attributes, and marketing campaign interaction details.

---

## Exploratory Data Analysis

Exploratory data analysis was performed to understand variable distributions, relationships between features, and patterns influencing customer subscription behavior.

Key analysis performed:

• Correlation analysis of numerical features  
• Customer demographic analysis  
• Campaign effectiveness analysis  
• Conversion behavior patterns  

---

## Machine Learning Models

Three machine learning algorithms were evaluated:

• Logistic Regression  
• Random Forest  
• XGBoost  

Two modeling scenarios were tested:

Model A – Excluding call duration (realistic marketing prediction scenario)

Model B – Including call duration (behavioral interaction signal)

---

## Model Performance

Model B achieved the strongest predictive performance.

Best Performing Model: XGBoost (Model B)

Performance Metrics:

• ROC-AUC: 0.93  
• Accuracy: 0.91  
• Precision: 0.62  
• Recall: 0.49  
• F1 Score: 0.55  
---

## Business Insights

Key insights from the analysis:

• Longer call duration significantly increases conversion probability  
• Previous successful campaign interactions improve subscription likelihood  
• Excessive campaign attempts may reduce customer interest  
• Combining multiple customer attributes improves predictive performance  

---

## Project Structure

```
Bank-Marketing-Conversion-Analytics/
│
├── data/
│   ├── raw/
│   │   └── bank_marketing.csv
│   │
│   └── processed/
│       └── bank_processed.csv
│
├── images/
│   ├── confusion_matrix.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── precision_recall_curve.png
│   └── roc_curve.png
│
├── models/
│   └── final_model.pkl
│
├── notebooks/
│   └── 01_campaign_conversion_analysis.ipynb
│
├── reports/
│   └── Bank_Marketing_Campaign_Conversion_Analysis.pdf
│
├── requirements.txt
└── README.md
```

## Technologies Used

Python  
Pandas  
NumPy  
Matplotlib  
Seaborn  
Scikit-learn  
XGBoost  
Jupyter Notebook  

---
## Author

Nahida Khan  
Data Science | Machine Learning | Analytics
