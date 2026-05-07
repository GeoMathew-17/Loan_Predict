# Loan Approval Prediction System

## Overview

This project is a Machine Learning based Loan Approval Prediction System built using Python and Scikit-learn. The main goal of this project is to predict whether a loan application will be approved or rejected based on applicant details such as income, education, credit history, and loan amount.

The project demonstrates the complete Machine Learning workflow including:

* Data preprocessing
* Feature encoding
* Exploratory Data Analysis (EDA)
* Feature scaling
* Model training
* Model comparison
* Prediction on new data

This project is beginner-friendly and suitable for:

* College mini projects
* Machine Learning practice
* Resume projects
* GitHub portfolio

---

# Features

* Clean and preprocess loan dataset
* Convert categorical data into numerical format
* Visualize important relationships using graphs
* Train multiple Machine Learning models
* Compare model accuracies
* Predict loan approval for new applicants
* Simple and easy-to-understand implementation

---

# Technologies Used

## Programming Language

* Python

## Libraries

* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

# Machine Learning Models Used

The following algorithms were implemented and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Gaussian Naive Bayes
5. Support Vector Machine (SVM)

---

# Dataset Information

The dataset contains loan applicant information.

## Features Used

| Feature         | Description                     |
| --------------- | ------------------------------- |
| Credit_History  | Applicant credit history status |
| ApplicantIncome | Monthly applicant income        |
| LoanAmount      | Requested loan amount           |
| Education       | Graduate or Not Graduate        |
| Loan_Status     | Loan approved or rejected       |

---

# Project Workflow

## 1. Import Dataset

The dataset is loaded using Pandas.

```python
import pandas as pd

data = pd.read_csv('loan_data_cleaned.csv')
```

---

## 2. Data Preprocessing

Categorical values are converted into numerical values using mapping.

Example:

```python
data['Gender'] = data['Gender'].map({'Male':1, 'Female':0})
```

---

## 3. Exploratory Data Analysis

Graphs and plots are created to understand relationships between features and loan approval.

Visualizations used:

* Boxplot
* Lineplot

---

## 4. Feature Selection

Selected important features:

```python
X = data[['Credit_History','ApplicantIncome','LoanAmount','Education']]
y = data['Loan_Status']
```

---

## 5. Train-Test Split

Dataset is divided into training and testing sets.

```python
from sklearn.model_selection import train_test_split
```

---

## 6. Feature Scaling

Numerical columns are standardized using StandardScaler.

```python
from sklearn.preprocessing import StandardScaler
```

---

## 7. Model Training

Different Machine Learning models are trained using the training dataset.

---

## 8. Model Evaluation

Accuracy scores are calculated to compare model performance.

```python
from sklearn.metrics import accuracy_score
```

---

## 9. Prediction

The system predicts whether a new loan application will be approved.

Example:

```python
new_data = pd.DataFrame([[1,150,150,0]],
columns=['Credit_History','ApplicantIncome','LoanAmount','Education'])
```

---

# Project Structure

```bash
Loan-Approval-Prediction/
│
├── Loan_prediction.ipynb
├── loan_data_cleaned.csv
├── README.md
└── requirements.txt
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/Loan-Approval-Prediction.git
```

## Navigate to Project Folder

```bash
cd Loan-Approval-Prediction
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Requirements

Create a `requirements.txt` file with:

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
```

---

# How to Run

1. Open Jupyter Notebook or Google Colab
2. Upload dataset and notebook
3. Run all cells sequentially
4. Check model accuracy results
5. Test predictions using custom input values

---

# Sample Output

Example accuracy comparison:

```txt
Logistic Regression : 82%
Decision Tree       : 76%
Random Forest       : 84%
Naive Bayes         : 79%
SVM                 : 81%
```

(Note: Accuracy may vary depending on dataset split.)

---

# Future Improvements

* Add GUI using Streamlit or Flask
* Deploy model online
* Use advanced ML algorithms
* Improve dataset quality
* Add hyperparameter tuning
* Use larger real-world datasets

---

# Learning Outcomes

Through this project, you can learn:

* Data preprocessing techniques
* Data visualization
* Feature engineering
* Machine Learning model training
* Model evaluation
* Prediction systems

---

# Conclusion

This project successfully demonstrates how Machine Learning can be used to automate loan approval prediction. By comparing multiple algorithms, the system helps identify the most effective model for predicting loan approval based on applicant details.

The project is simple, practical, and useful for understanding real-world Machine Learning workflows.

---

# Author

Developed as a Machine Learning project using Python and Scikit-learn.
