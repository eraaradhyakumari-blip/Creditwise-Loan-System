# 💳 CreditWise – Loan Approval Prediction System

### Smart Financial Decision Support Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 About the Project

**CreditWise** is a Machine Learning-based Loan Approval Prediction System that analyzes financial and personal information of loan applicants to predict loan approval outcomes.

The project uses data preprocessing, exploratory data analysis, feature engineering, and multiple classification algorithms to build and evaluate a predictive model.

The main objective is to demonstrate how Machine Learning can support financial institutions in making faster and more data-driven loan assessment decisions.

## 🎯 Project Objectives

- Predict loan approval using Machine Learning.
- Analyze applicant financial and personal information.
- Identify important factors influencing loan approval.
- Compare multiple classification algorithms.
- Improve prediction performance through feature engineering.
- Evaluate models using classification performance metrics.

## ✨ Key Features

- Data cleaning and missing-value treatment.
- Exploratory Data Analysis (EDA).
- Income and credit score visualization.
- Categorical feature encoding.
- Correlation heatmap analysis.
- Feature scaling and engineering.
- Multiple Machine Learning model comparisons.
- Model evaluation using accuracy, precision, recall, and F1-score.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Python | Programming |
| NumPy | Numerical operations |
| Pandas | Data analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development environment |

## 📂 Dataset Information

The project uses a dataset containing 1,000 applicant records and 20 original columns.

Important attributes include:

- Applicant Income
- Coapplicant Income
- Employment Status
- Age
- Marital Status
- Dependents
- Credit Score
- Existing Loans
- DTI Ratio
- Savings
- Collateral Value
- Loan Amount
- Loan Term
- Loan Purpose
- Property Area
- Education Level
- Employer Category
- Loan Approved (Target Variable)

## 🔄 Machine Learning Workflow

**1. Data Collection**

Load the loan approval dataset using Pandas.

**2. Data Preprocessing**

- Identify missing values.
- Apply mean imputation for numerical features.
- Apply most-frequent imputation for categorical features.
- Remove unnecessary Applicant ID column.

**3. Exploratory Data Analysis**

- Analyze loan approval distribution.
- Explore applicant income.
- Visualize credit score distribution.
- Identify outliers using box plots.
- Analyze relationships using correlation heatmaps.

**4. Feature Encoding**

- Label Encoding.
- One-Hot Encoding.

**5. Feature Scaling**

Apply StandardScaler to standardize numerical features.

**6. Model Training**

Train three classification algorithms:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

**7. Feature Engineering**

Create additional features:

- DTI Ratio Squared
- Credit Score Squared

**8. Model Evaluation**

Compare classification models using accuracy, precision, recall, F1-score, and confusion matrices.

## 📊 Model Performance

The following results are from the final experiments after feature engineering.

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 88% | 78.46% | 83.61% | 80.95% |
| KNN | 78.5% | 67.31% | 57.38% | 61.95% |
| Gaussian Naive Bayes | 86% | 81.13% | 70.49% | 75.44% |

### 🏆 Best Performing Model

**Logistic Regression**

- Accuracy: 88%
- Precision: 78.46%
- Recall: 83.61%
- F1-Score: 80.95%

Logistic Regression achieved the highest accuracy and F1-score in the final experiments.

## 📈 Confusion Matrix

Final Logistic Regression results:

```text
[[125  14]
 [ 10  51]]
```

This represents the classification results on the test dataset.

## 🚀 Installation and Execution

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/CreditWise-Loan-System.git
```

**Step 2: Open the project folder**

```bash
cd CreditWise-Loan-System
```

**Step 3: Install dependencies**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Open the notebook**

Open `credit_wise.ipynb` and execute the cells to explore the complete Machine Learning implementation.

## 💡 Real-World Applications

- Banking and financial institutions.
- Digital loan processing platforms.
- Financial risk assessment.
- Loan eligibility analysis.
- Data-driven lending support systems.

## 🔮 Future Enhancements

- Build an interactive web application using Streamlit.
- Add real-time loan prediction functionality.
- Save the trained model using Joblib or Pickle.
- Apply hyperparameter tuning for improved performance.
- Implement explainable AI for prediction transparency.
- Deploy the application online.

## 👩‍💻 Developer

**Aaradhya Kumari**

B.Tech Student | Aspiring Python Developer | Machine Learning Enthusiast

GitHub: [Explore My Projects](https://github.com/)

LinkedIn: [Connect With Me](https://www.linkedin.com/)

## ⭐ Show Your Support

If you find this project interesting, please give the repository a ⭐ on GitHub.

Your support motivates me to develop more innovative projects and explore new technologies!

---

**Disclaimer:** CreditWise is an educational Machine Learning project. Its predictions are experimental and should not be used as the sole basis for actual loan approval decisions. Real lending decisions require responsible assessment, regulatory compliance, and human oversight.
