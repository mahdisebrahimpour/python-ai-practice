# 🏦 Loan Status Prediction

A machine learning experiment that predicts whether a loan application will be approved or rejected based on applicant financial and demographic features, using exploratory data analysis and classification modeling.

## 🎯 Project Overview
- **Goal:** Build and evaluate a binary classification model to predict `Loan_Status` (`Approved` / `Rejected`).
- **Workflow:** Data inspection → Missing value handling → Exploratory Data Analysis (EDA) → Feature encoding → Model training & evaluation.
- **Model:** Logistic Regression (`scikit-learn`)

## 🛠️ Tech Stack
- **Python 3**
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `seaborn`, `matplotlib`
- **Machine Learning:** `scikit-learn`

## 📊 Dataset
- Contains applicant information such as gender, marital status, dependents, education, income, loan amount, loan term, credit history, and property area.
- **Target Variable:** `Loan_Status`
- **Source:** `Kaggle`

## 🔍 Key Steps
1. **Data Cleaning:** Checked missing values and handled nulls appropriately for numerical and categorical columns.
2. **Exploratory Data Analysis (EDA):** Visualized relationships between key features (such as credit history, education, and income) and loan approval rates using `seaborn`.
3. **Preprocessing:** Converted categorical variables into numerical format suitable for modeling and split the dataset into training and testing sets.
4. **Modeling & Evaluation:** Trained a `LogisticRegression` classifier and evaluated its performance on unseen test data.

## 📈 Results
- **Test Accuracy:** `82.5 %`
- **Key Observation:** Credit history (`Credit_History`) showed a strong correlation with loan approval outcomes.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/mahdisebrahimpour/python-ai-practice.git
