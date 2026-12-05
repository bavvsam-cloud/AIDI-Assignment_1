# Stage A4: build
Template stages: Build, Validate
Goal: training pipeline, then train and compare models.
Plan (from A3.md): logistic regression and XGBoost vs a majority-class benchmark; develop on Jan-Jun with expanding monthly windows; random search; ROC AUC primary, Brier secondary; touch Jul-Dec once.
Done when:
- [ ] Training data built the same way as in A3_data_checks.ipynb
- [ ] Both models beat the benchmark on the development set
- [ ] One final holdout score recorded