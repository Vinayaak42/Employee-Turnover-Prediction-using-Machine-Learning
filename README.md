# 👨‍💼 Employee Turnover Analytics using Machine Learning

## 📌 Project Overview

Employee turnover is one of the biggest challenges faced by organizations. Losing experienced employees leads to increased recruitment costs, training expenses, productivity loss, and project delays.

This project develops a Machine Learning model to predict whether an employee is likely to leave the company based on historical HR data. It also provides employee risk categorization and retention strategies through an interactive Streamlit web application.

---

# 📊 Problem Statement

Portobello Tech wants to build an intelligent HR analytics system that predicts employee turnover using historical employee information such as:

- Satisfaction Level
- Last Evaluation
- Number of Projects
- Average Monthly Hours
- Time Spent in Company
- Work Accident
- Promotion in Last 5 Years
- Department
- Salary Level

The objective is to identify employees who are likely to leave and help HR take proactive retention actions.

---

# 🎯 Project Objectives

- Perform Data Quality Checks
- Perform Exploratory Data Analysis (EDA)
- Understand factors affecting employee turnover
- Perform Employee Clustering using K-Means
- Handle Class Imbalance using SMOTE
- Train Multiple Machine Learning Models
- Perform 5-Fold Cross Validation
- Compare Model Performance
- Select the Best Model
- Predict Employee Turnover Probability
- Develop an Interactive Streamlit Web Application

---

# 📁 Dataset Information

Dataset Source:

https://www.kaggle.com/liujiaqi/hr-comma-sepcsv

Total Records

14999 Employees

Target Variable

left

0 → Employee Stayed

1 → Employee Left

---

# 🛠 Technologies Used

## Programming Language

- Python

## Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- Joblib
- Streamlit

---

# 📂 Project Structure

```
Employee-Turnover-Analytics/

│
├── data/
│   ├── HR_comma_sep.csv
│   ├── clean_employee_data.csv
│   └── employee_clusters.csv
│
├── models/
│   ├── best_model.pkl
│   ├── logistic_regression.pkl
│   ├── random_forest.pkl
│   ├── gradient_boosting.pkl
│   ├── feature_names.pkl
│   └── model_comparison.csv
│
├── notebooks/
│   └── Employee_Turnover.ipynb
│
├── streamlit_app.py
├── requirements.txt
├── README.md
└── images/
```

---

# 🚀 Project Workflow

```
Load Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Feature Engineering
      │
      ▼
Employee Clustering
      │
      ▼
Train Test Split
      │
      ▼
SMOTE
      │
      ▼
Model Training
      │
      ▼
Cross Validation
      │
      ▼
Model Evaluation
      │
      ▼
Best Model Selection
      │
      ▼
Save Model
      │
      ▼
Streamlit Deployment
```

---

# 🔍 Data Quality Checks

The following checks were performed:

✔ Missing Values

✔ Duplicate Records

✔ Data Types

✔ Statistical Summary

✔ Unique Values

Result:

No Missing Values Found

Duplicate Records Removed

---

# 📈 Exploratory Data Analysis

Performed:

- Correlation Heatmap
- Distribution Plot
- Count Plot
- Box Plot
- Salary Analysis
- Department Analysis
- Promotion Analysis
- Work Accident Analysis

Important Findings

✔ Low satisfaction employees leave more frequently.

✔ Employees working excessive monthly hours have higher turnover.

✔ Employees with low salary have maximum attrition.

✔ Promotion significantly reduces employee turnover.

---

# 🤖 Employee Clustering

Applied

K-Means Clustering

Number of Clusters

3

Features Used

- Satisfaction Level
- Last Evaluation

Clusters

Cluster 0

High Risk Employees

Cluster 1

Medium Risk Employees

Cluster 2

Satisfied Employees

---

# ⚙ Feature Engineering

Categorical Encoding

One-Hot Encoding using

```
pd.get_dummies()
```

Train Test Split

80:20

Random State

123

---

# ⚖ Handling Class Imbalance

Technique Used

SMOTE

Before SMOTE

Stayed >> Left

After SMOTE

Balanced Dataset

---

# 🤖 Machine Learning Models

Three models were trained.

## Logistic Regression

Baseline Model

---

## Random Forest Classifier

Best Performing Model

---

## Gradient Boosting Classifier

Excellent Performance

---

# 🔄 Cross Validation

5-Fold Stratified Cross Validation

Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

# 📊 Model Evaluation

Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC Curve
- ROC-AUC
- Confusion Matrix

Best Model

Random Forest Classifier

Reason

Highest ROC-AUC

Highest Recall

Highest Overall Accuracy

---

# 🎯 Why Recall?

Employee turnover prediction is a business-critical application.

Missing an employee who is actually going to leave is much more costly than incorrectly identifying a loyal employee.

Therefore,

Recall is the most important metric.

---

# 🌐 Streamlit Application

The project includes a fully interactive Streamlit application.

Features

✔ Employee Information Input

✔ Predict Turnover

✔ Turnover Probability

✔ Risk Zone

✔ Retention Strategy

---

# 🚦 Risk Zones

## 🟢 Safe Zone

Probability < 20%

Employee is highly satisfied.

Recommendation

Continue recognition and career growth.

---

## 🟡 Low Risk

20% – 60%

Recommendation

Provide feedback sessions and technical training.

---

## 🟠 Medium Risk

60% – 90%

Recommendation

Salary review

Promotion

Workload balancing

---

## 🔴 High Risk

Above 90%

Recommendation

Immediate HR intervention

One-to-one discussion

Compensation review

Career progression

---

# 💻 Run the Project

Clone Repository

```
git clone https://github.com/your_username/Employee-Turnover-Analytics.git
```

Go to Project

```
cd Employee-Turnover-Analytics
```

Install Dependencies

```
pip install -r requirements.txt
```

Run Streamlit

```
streamlit run streamlit_app.py
```

---

# 📦 requirements.txt

```
numpy
pandas
matplotlib
seaborn
scikit-learn
imbalanced-learn
streamlit
joblib
plotly
```

---

# 📊 Future Improvements

- Hyperparameter Tuning
- SHAP Explainability
- XGBoost
- LightGBM
- CatBoost
- Docker Deployment
- AWS Deployment
- CI/CD Pipeline

---

# 📚 Learning Outcomes

This project demonstrates:

✔ Data Cleaning

✔ Exploratory Data Analysis

✔ Feature Engineering

✔ K-Means Clustering

✔ Handling Imbalanced Data

✔ Machine Learning Model Building

✔ Cross Validation

✔ Model Evaluation

✔ Model Deployment

✔ Streamlit Development

---

# 👨‍💻 Author

**Vinayak Kesti**

Automation Engineer | Aspiring Data Scientist

GitHub: https://github.com/Vinayaak42

LinkedIn: https://www.linkedin.com/in/vinayak-kesti-23148b244/

---

# ⭐ If you found this project useful, please consider giving it a Star.
