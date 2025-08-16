# SmartBank Customer Churn Prediction

## Project Overview
This project builds a machine learning model to predict customer churn for **SmartBank**.  
The goal is to identify customers who are most likely to leave the bank, so proactive retention strategies can be applied.

## Files
- **Project.ipynb** → Jupyter Notebook with data preprocessing, model training, evaluation, and results.
- **Customer_Churn_Data_Large.xlsx** → Dataset containing customer demographics, transactions, service interactions, and churn status.
- **Report.pdf / Report.docx** → Business-friendly report summarizing findings.

## Methodology
1. Data preprocessing and feature engineering from multiple data sources.
2. Exploratory Data Analysis (EDA) with visualizations.
3. Training and evaluation of several ML models:
   - Logistic Regression
   - Decision Tree
   - Support Vector Machine (SVM)
   - XGBoost Classifier
4. Hyperparameter tuning using **GridSearchCV** and **RandomizedSearchCV**.
5. Evaluation using accuracy, precision, recall, F1-score, and ROC-AUC.

## 📊 Exploratory Data Analysis (EDA)

Several visualizations were created to understand customer behavior and churn patterns.

### 1. Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)  
Reveals the strongest relationships between numerical features.

### 2. Age Distribution
![Age Distribution](churn_by_age.png)  
Identifies customer age groups more likely to churn.

### 3. Income vs Churn
![Income vs Churn](churn_by_income.png)  
Shows how customer income level influences churn likelihood.

### 4. Churn Distribution
![Churn Distribution](churn Distribution.png)  
Highlights imbalance between churned and retained customers.

4. Evaluation using accuracy, precision, recall, F1-score, and ROC-AUC.


## Results
- **XGBoost Classifier** chosen as the final model.
- Achieved **93% accuracy** and **0.95 ROC-AUC**.
- Strong recall (0.88) ensures fewer at-risk customers are missed.

## Business Impact
- Enables **targeted interventions** for at-risk customers.
- Supports **proactive customer service** and **efficient resource allocation**.
- Provides data-driven insights into customer churn behavior.

## Future Improvements
- Add features from customer sentiment and web activity.
- Continuous monitoring and retraining to prevent model drift.
- Feature importance analysis for deeper business insights.

---

**Author:** Manal Asghar  
