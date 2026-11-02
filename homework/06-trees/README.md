# Homework 6 - Decision Trees and Ensemble Learning

Solution: [homework.ipynb](homework.ipynb) · Task: [homework.md](homework.md)

## Answers

| Question | Answer |
|---|---|
| Q1. Feature used for the split | `model_year` |
| Q2. Random forest validation RMSE | 1.837 |
| Q3. Best `n_estimators` | 100 |
| Q4. Best `max_depth` | 10 |
| Q5. Most important feature | `vehicle_weight` |
| Q6. Best `eta` | 0.1 (RMSE 1.725 vs 1.827) |

## How to run

```bash
pip install pandas numpy scikit-learn==1.7.2 xgboost
jupyter notebook homework.ipynb
```

## Notes

- **The scikit-learn version matters here.** The answer options were computed with
  scikit-learn 1.7.2. With 1.9.1, Q2 gives 1.833 (not an option) and Q3 gives 150 instead of
  100, because random forest results change between versions.
- Q1: `DictVectorizer` one-hot names such as `origin=USA` are mapped back to the original
  column by splitting on `=`.

## What I learned

<!-- TODO: write a few lines in my own words -->
