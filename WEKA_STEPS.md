# WEKA Practical Steps

## 1. Load data
WEKA → Explorer → Preprocess → Open file → `telecom_customer_churn.arff`

## 2. Check attributes
Confirm that:
- `CustomerID` is an identifier
- `Churn` is the target/class
- numeric attributes are recognized as numeric
- categorical attributes are recognized as nominal

## 3. Classify
Go to **Classify** and set:
- Classifier: `trees → J48`
- Test option: `Cross-validation`
- Folds: `10`
- Class: `Churn`

Click **Start**.

Repeat with:
- `trees → RandomForest`
- `bayes → NaiveBayes`
- `functions → Logistic`

## 4. What to record
For every model, record:
- Correctly Classified Instances
- Incorrectly Classified Instances
- Kappa statistic
- Mean absolute error
- Root mean squared error
- Precision
- Recall
- F-Measure
- Confusion Matrix

## 5. Screenshots for GitHub/report
Take screenshots of:
1. Preprocess screen showing dataset and attributes.
2. J48 classifier configuration and output.
3. RandomForest output.
4. NaiveBayes output.
5. Logistic output.
6. Comparison table.

## 6. Optional experiment
In **Select attributes**, compare the results after removing `CustomerID`,
because it is an identifier and normally should not be used as a predictive
feature.

## 7. Final conclusion
Choose the model with the strongest overall balance of accuracy, precision,
recall and F1-score, not accuracy alone.
