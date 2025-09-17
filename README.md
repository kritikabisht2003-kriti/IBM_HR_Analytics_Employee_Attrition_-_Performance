# IBM_HR_Analytics_Employee_Attrition_-_Performance
Overview-
This project analyzes the IBM HR Analytics dataset to understand employee attrition and performance drivers.
Goal: Identify key factors influencing attrition and build ML models to predict employee churn.

Dataset-
Source: IBM HR Analytics Employee Attrition & Performance (CSV).
Rows: ~1,470 employees.
Features include:
Demographics: Age, Gender, Marital Status, Education.
Job-related: Department, Job Role, Years at Company, Salary, Overtime.
Performance: Job Satisfaction, Work-Life Balance, Performance Rating.
Target: Attrition (Yes/No).

Data Cleaning-
Checked and handled missing values (none major).
Removed duplicates.
Encoded categorical variables (Label/One-Hot Encoding).
Normalized continuous variables (MinMaxScaler / StandardScaler).
Created new features (e.g., TotalWorkingYears/YearsAtCompany ratio).

Exploratory Data Analysis (EDA)-
Attrition by department, job role, and gender.
Relationship between overtime and attrition.
Salary vs Attrition trend.
Age distribution of employees leaving vs staying.
Correlation heatmap of features.

Machine Learning Approach
Problem: Binary Classification → Attrition (Yes/No).
Steps:
  Train-Test Split.
  Feature Encoding & Scaling.
  Model Training.
  Model Evaluation (Accuracy, Precision, Recall, F1, ROC-AUC).
Models Tested:
  Logistic Regression
  Decision Tree
  Random Forest
  XGBoost / Gradient Boosting

Visualizations-
Pie chart → Attrition vs Non-Attrition distribution.
Bar charts → Attrition by Department, Overtime, Job Role.
Heatmap → Feature correlations.
Boxplot → Monthly Income vs Attrition.
Line/Histogram → Age vs Attrition.

Key Insights-
Overtime has a strong link with attrition.
Employees with low salary and low job satisfaction are more likely to leave.
Younger employees tend to leave more than older employees.
R&D department shows higher attrition compared to Sales/HR.
ML models can predict attrition with good accuracy (~80%+ with Random Forest/XGBoost).

Tech Stack-
Python: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost
Notebook: Jupyter
Optional Dashboard: Power BI 

Future Scope-
Deploy model on Flask/Streamlit for HR use.
Build an attrition risk scoring system for employees.
Test advanced models (Neural Networks).
Integrate with real HR data for continuous insights.
