# Telecom Customer Churn Prediction System

## 1. Introduction
Telecom companies serve a large number of customers and need to understand
which customers may discontinue their services. Customer churn prediction is a
classification problem in which historical customer information is used to
predict the churn class.

This mini-project develops a Weka-ready machine learning workflow for
classifying telecom customers as **Churn = Yes** or **Churn = No**.

## 2. Problem Statement
Develop a classification system that predicts whether a telecom customer is
likely to churn using demographic information, service subscriptions, contract
details, payment method, tenure and billing information.

## 3. Objectives
1. Prepare a telecom customer dataset for data mining.
2. Load and inspect the dataset in WEKA.
3. Apply classification algorithms.
4. Compare model performance using standard evaluation measures.
5. Identify important business factors associated with customer churn.
6. Provide a reusable Weka-ready project for GitHub.

## 4. Dataset
The project contains 2,000 synthetic customer records.

### Main attributes
- CustomerID
- Gender
- SeniorCitizen
- Partner
- Dependents
- TenureMonths
- PhoneService
- MultipleLines
- InternetService
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport
- StreamingTV
- StreamingMovies
- Contract
- PaperlessBilling
- PaymentMethod
- MonthlyCharges
- TotalCharges
- Churn

### Target variable
`Churn` is the class attribute:
- Yes
- No

## 5. Data Mining Methodology
The workflow is:

Data Collection → Data Preparation → Attribute Inspection → Classification →
10-Fold Cross Validation → Performance Comparison → Business Interpretation

## 6. Algorithms
The following Weka classifiers are recommended:
- J48 Decision Tree
- RandomForest
- NaiveBayes
- Logistic

## 7. Evaluation Metrics
The models should be evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Kappa statistic

## 8. Expected Business Interpretation
A telecom provider can use churn predictions to identify customers who may
need retention actions. Factors such as short tenure, month-to-month contracts,
electronic-check payment, higher monthly charges and limited support/security
services can be investigated as possible churn indicators.

These relationships are observations from the synthetic dataset and should not
be presented as universal telecom-industry facts.

## 9. Results
Run all four models in WEKA using 10-fold cross-validation. Enter the exact
Weka output into the comparison table below.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| J48 | Fill from Weka | Fill from Weka | Fill from Weka | Fill from Weka |
| RandomForest | Fill from Weka | Fill from Weka | Fill from Weka | Fill from Weka |
| NaiveBayes | Fill from Weka | Fill from Weka | Fill from Weka | Fill from Weka |
| Logistic | Fill from Weka | Fill from Weka | Fill from Weka | Fill from Weka |

## 10. Conclusion
The project demonstrates how a telecom customer churn problem can be converted
into a classification task and evaluated using WEKA. The final model should
be selected after comparing multiple classifiers on the same cross-validation
setup. The resulting predictions can support customer-retention analysis.

## 11. Future Scope
- Use a real telecom churn dataset approved by the instructor.
- Add a cost-sensitive churn model.
- Tune RandomForest and J48 parameters.
- Build a dashboard for churn-risk monitoring.
- Add explainable feature-importance analysis.
