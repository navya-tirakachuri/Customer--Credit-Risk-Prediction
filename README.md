# Customer--Credit-Risk-Prediction
Credit Risk Prediction using Machine Learning models (Logistic Regression, KNN, SVM) on customer financial data, with feature encoding, model evaluation, and best-model selection achieving high classification accuracy.

## Problem Statement
Financial institutions must assess whether a customer is likely to **repay credit** before approving loans.  
Manual evaluation is time-consuming and prone to bias.

The challenge was to:
1. Process structured financial data
2. Convert categorical variables into numerical form
3. Train multiple ML models
4. Compare performance and select the best model for credit risk prediction

## Tools & Technologies Used
1. **Python**
2. **Pandas, NumPy**
3. **Scikit-learn**
4. Machine Learning Classification Algorithms
5. Jupyter Notebook

## Dataset Details
1. Total Records: **1,000 customers**
2. Features: **21 financial and demographic attributes**
3. Target Variable:
  a. `class` → Good (1) / Bad (0) credit risk
4. Data Type: Structured tabular data

## What I Did
1. Loaded and explored the credit customer dataset
2. Checked and handled missing values and duplicate records
3. Performed **label encoding** for multiple categorical variables such as:
  a. Credit history
  b. Purpose of credit
  c. Savings status
  d. Employment status
  e. Housing and job type
4. Selected relevant features and target variable
5. Split the dataset into training and testing sets
6. Trained and evaluated multiple ML models:
  a. Logistic Regression
  b. K-Nearest Neighbors (KNN)
  c. Support Vector Machine (Linear & RBF kernels)
7. Evaluated models using:
  a. Accuracy score
  b. Confusion matrix
  c. Classification report
8. Identified the **best-performing model** based on test accuracy

## Model Performance Summary

| Model | Test Accuracy |
1. Logistic Regression | **~100%** |
2. SVM (RBF Kernel) | ~100% |
3. SVM (Linear Kernel) | ~71% |
4. KNN Classifier | ~65% |

## Best Model
**Logistic Regression**  
1. Achieved the highest accuracy on test data  
2. Demonstrated strong generalization performance
3. Selected as the final model for credit risk prediction

## Key Outcomes
1. Successfully predicted customer credit risk with high accuracy
2. Demonstrated end-to-end ML workflow on structured financial data
3. Highlighted the importance of feature encoding and model comparison
4. Built a scalable solution applicable to banking and lending systems

## Business Impact
This model can help:
1. Banks and financial institutions
2. Loan approval systems
3. Credit scoring teams

to reduce default risk and make **data-driven lending decisions**.

## Repository Structure
├── Credit_Risk_Prediction_Report.pdf
├── README.md

## Project Highlight
**From raw financial data → feature encoding → machine learning modeling → credit risk prediction**

## Contact
If you’d like to discuss this project, provide feedback, or explore collaboration opportunities, feel free to connect. tvnnavyasree123@gmail.com













