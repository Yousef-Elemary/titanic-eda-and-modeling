# Titanic: Who Survived, and Why?

End-to-end analysis of the Titanic passenger dataset: data cleaning, feature engineering, EDA, statistical tests, and survival prediction.

**Highlights**
- Women survived at ~4x the rate of men (74% vs 19%); class had a strong independent effect (63% / 47% / 24%).
- Age imputed by title and class instead of dropping the column.
- Leak-free scikit-learn pipelines, 5-fold CV, held-out test set: ~83% CV accuracy, 84% test accuracy, ROC-AUC 0.87.

**Run it**
```bash
pip install -r requirements.txt
jupyter notebook titanic.ipynb
```
Keep `Titanic-Dataset.csv` next to the notebook (or upload it in Google Colab).

Files: `titanic.ipynb` (analysis), `Titanic-Dataset.csv` (data), `requirements.txt`.
