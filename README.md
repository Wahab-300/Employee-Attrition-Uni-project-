# Employee Attrition Prediction Using Machine Learning

## 📌 Project Overview

Employee attrition is a critical challenge for organizations as it can lead to increased recruitment costs, loss of experienced employees, and reduced productivity. This project aims to predict employee attrition using Machine Learning techniques and identify the key factors influencing employee turnover.

The project utilizes the IBM HR Analytics Attrition Dataset and applies data preprocessing, exploratory data analysis (EDA), feature engineering, and machine learning models to predict whether an employee is likely to leave the organization.

---

## 🎯 Objectives

* Analyze employee data to understand attrition patterns.
* Identify factors contributing to employee turnover.
* Build machine learning models to predict employee attrition.
* Compare model performance using evaluation metrics.
* Provide business insights that can help improve employee retention.

---

## 📊 Dataset Information

**Dataset:** IBM HR Analytics Attrition Dataset

### Dataset Summary

* Total Records: 1470
* Total Features: 35
* Missing Values: 0

### Target Variable

| Value | Meaning         |
| ----- | --------------- |
| 0     | Employee Stayed |
| 1     | Employee Left   |

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook / Google Colab

---

## 🔍 Exploratory Data Analysis (EDA)

Several analyses were performed to understand employee behavior and attrition patterns.

### Key Findings

* Employees working overtime were more likely to leave.
* Employees with lower monthly income showed higher attrition rates.
* Younger employees were more likely to leave compared to older employees.
* Low job satisfaction was associated with higher attrition.
* Poor work-life balance contributed to employee turnover.
* Employees with longer experience tended to remain in the organization.

---

## ⚙ Data Preprocessing

The following preprocessing steps were applied:

### 1. Removed Irrelevant Features

The following columns were dropped because they contained no useful predictive information:

* EmployeeCount
* EmployeeNumber
* Over18
* StandardHours

### 2. Target Encoding

Attrition values were converted:

```python
No  -> 0
Yes -> 1
```

### 3. Feature Encoding

Categorical features were converted into numerical format using:

```python
pd.get_dummies()
```

### 4. Train-Test Split

```python
80% Training Data
20% Testing Data
```

### 5. Feature Scaling

StandardScaler was applied before training Logistic Regression.

---

## 🤖 Machine Learning Models

### 1. Logistic Regression

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 86%   |
| Precision | 62%   |
| Recall    | 34%   |
| F1-Score  | 44%   |

---

### 2. Logistic Regression (Balanced)

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 75%   |
| Precision | 34%   |
| Recall    | 62%   |
| F1-Score  | 44%   |

---

### 3. Random Forest Classifier

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 83%   |
| Precision | 42%   |
| Recall    | 11%   |
| F1-Score  | 17%   |

---

## 📈 Important Features Influencing Attrition

### Factors Increasing Attrition

* Overtime
* Frequent Business Travel
* Sales Department
* Sales Representative Role
* Laboratory Technician Role
* Single Marital Status
* More Years Since Last Promotion
* Higher Number of Companies Worked

### Factors Reducing Attrition

* Higher Age
* More Total Working Years
* Better Job Satisfaction
* Better Environment Satisfaction
* Strong Relationship with Manager
* Higher Job Involvement

---

## 🏆 Best Model

Among the evaluated models, **Logistic Regression** achieved the best overall performance with:

* Accuracy: 86%
* Precision: 62%
* Recall: 34%
* F1-Score: 44%

---

## 💡 Business Recommendations

Based on the analysis, organizations should:

* Reduce excessive overtime.
* Improve employee job satisfaction.
* Strengthen employee-manager relationships.
* Offer timely promotions and career growth opportunities.
* Focus on employee work-life balance.
* Monitor employees with frequent business travel requirements.

---

## 🚀 Future Improvements

* Hyperparameter tuning
* XGBoost implementation
* Cross-validation
* SMOTE for class imbalance handling
* Model deployment using Streamlit or Flask

---

## 👨‍💻 Author

**Abdul Wahab**

Islamia University of Bahawalpur

---

## 📜 License

This project is developed for educational and academic purposes.
