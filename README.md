# Telecom Customer Churn Prediction System — Weka Mini Project

## Project objective
Predict whether a telecom customer is likely to churn using customer profile,
service usage, contract, billing and tenure information.

This project is designed for the **Data Mining and Warehousing** mini-project
listed as **Telecom Customer Churn Prediction System** in the provided college
mini-project list. fileciteturn0file0L2-L8

## Tools
- WEKA 3.8.x
- Microsoft Excel / CSV (optional for inspection)
- GitHub
- Dataset: synthetic, reproducible telecom customer records created for this project

## Dataset
`data/telecom_customer_churn.csv` contains 2,000 customer records and 21 columns.
`data/telecom_customer_churn.arff` is the Weka-ready version.

Target attribute:
- `Churn` = Yes / No

## Suggested Weka workflow
1. Open WEKA → Explorer.
2. Preprocess → Open file → select `telecom_customer_churn.arff`.
3. Select `Churn` as the class attribute.
4. Use **Classify**.
5. Run these classifiers:
   - J48
   - RandomForest
   - NaiveBayes
   - Logistic
6. Use **10-fold cross-validation**.
7. Record accuracy, precision, recall, F1-score and confusion matrix.
8. Save the result text in `results/` and screenshots in `results/screenshots/`.

## Important
The files are already Weka-compatible. The `results/` folder contains a
reference results sheet generated from the same dataset using standard
classification logic. Re-run the models in Weka and replace/verify the
numbers before submitting if your teacher requires Weka's exact output.

## GitHub structure
```text
Telecom_Customer_Churn_Weka_Project/
├── data/
│   ├── telecom_customer_churn.csv
│   └── telecom_customer_churn.arff
├── docs/
│   ├── project_report.md
│   └── WEKA_STEPS.md
├── results/
│   └── model_results_reference.csv
├── README.md
└── .gitignore
```

## GitHub upload
Create a repository such as:
`telecom-customer-churn-weka`

Then upload the complete project folder.

## Academic note
The dataset is synthetic and is intended for a classroom mini-project. If your
college requires a real public dataset, replace the CSV/ARFF with an approved
dataset and update the report accordingly.
