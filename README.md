# Healthcare EDA and Readmission Prediction

## Goal
Explore patient data and predict whether a patient is
readmitted within 30 days.

## Dataset
A practice dataset of 155 patient records: age, gender, city,
department, diagnosis, admission type, length of stay,
medical cost, insurance type and readmission.

## Key findings
- Pediatrics (31) and Orthopedics (30) have the most patients
- Gender: 78 male, 73 female, 4 other
- Age, medical cost and length of stay show very little
  linear correlation

## Models
80/20 stratified split (124 training, 31 testing records)

| Model | Accuracy | Precision | Recall |
|---|---|---|---|
| Logistic Regression | 80.65% | 50.00% | 16.67% |
| Decision Tree | 67.74% | 16.67% | 16.67% |
| Random Forest | 80.65% | 0.00% | 0.00% |

## Conclusion
None of the models beats always predicting "No readmission",
which also scores 80.65% on this test set. They miss most
readmissions, so they are not suitable for real use.

## Next steps
Use more data, handle class imbalance and try cross-validation.

## Tools
Python, pandas, Matplotlib, Seaborn, Plotly, scikit-learn