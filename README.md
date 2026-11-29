# Berkley-MLAI-20.1-Capstone-EDA
Code for assignment 20.1: exploratory data analysis (EDA) to develop an initial report for your capstone project

Primary evaluation metric: Recall for the leakage class. Recall is the proportion of actual leakage records the model correctly identifies.

Recall matters because a false negative means the model failed to flag a leakage record. In a real water utility setting, missed leaks can lead to water loss, property damage, service disruption, and higher repair costs.

However, recall alone is not sufficient: a model that flags almost every record could achieve high recall but generate too many false alarms. Therefore, we also report precision, F1-score, ROC-AUC, and especially PR-AUC. PR-AUC is useful when the positive class is relatively rare. We include accuracy but do not rely on it alone.

Based on these metrics, the logistic regression performed better than the standard model. For further analysis, we will also examine other model types, such as Trees and Extra Trees.
