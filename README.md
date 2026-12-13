# Forgetting Curve: Predicting Word Recall

An end-to-end machine learning project: from raw data to a working prediction tool.
It predicts how well a language learner remembers a word, based on **how long ago** the word was last practiced and **how many times** it was practiced before.

## Problem

- **Question:** Predict `item_recall_rate` (the share of words answered correctly) from `lag_bin_order` (time since the last practice) and `practice_bin_order` (number of previous practices).
- **Problem type:** Regression (the target is a continuous number between 0 and 1).
- **Why it matters:** Language learners and language-learning apps can use it to plan when and how often to review each word.

## Data

- File: `forgetting_curve.csv`, 310 rows × 10 columns, summarized word reviews from a language-learning app.
- Each row is one situation: a language + a time-gap range + a practice range.
- **Cleaning:** no missing values; removed the 45 "All languages" rows (they repeat the other rows); 265 rows remain.
- `avg_session_recall` and `pct_perfect_sessions` were not used as features because they leak the target.

## Method

1. Exploratory data analysis with `describe()`, `groupby()` and two Matplotlib charts
2. Train/test split: 212 / 53 rows (80/20)
3. Model: `LinearRegression` from scikit-learn
4. Evaluation: R², mean absolute error, train vs test score

## Results

| Metric | Value |
|---|---|
| Test R² | 0.584 |
| Mean absolute error | 0.68 percentage points |
| Train R² vs Test R² | 0.616 vs 0.584 (no overfitting) |

What the model learned:

```
recall ≈ 0.911 − 0.0043 × time gap + 0.0023 × practice level
```

The time gap matters about twice as much as practice. Average recall falls from 91.9% (review within 1 hour) to 87.7% (after 3+ months).

| Time gap | Practice | Predicted recall |
|---|---|---|
| <1 hour | 1–2 times | 91.1% |
| 1–3 days | 5–9 times | 90.2% |
| 3+ months | 20+ times | 88.6% |

**Takeaway:** reviewing on time matters more than reviewing many times.

## Prediction tool

The notebook includes a small interactive tool, `tahmin_et()`. The user picks a time gap and a practice level and gets a sentence like:

> If you review a word after 1-3 days with 5-9 practices, you will remember it about 90.2% of the time.

## Files

| File | Content |
|---|---|
| `forgetting_curve_project.ipynb` | The full notebook (all 6 stages, with comments) |
| `forgetting_curve.csv` | The dataset |
| `report.pdf` | Short project report |
| `presentation.pdf` | Project presentation |

## Possible improvements

- Add the language as a feature (one-hot encoding)
- Try a non-linear model such as `DecisionTreeRegressor`
- Weight rows by `n_traces`, so small, noisy groups count less

## Tools

Python · Google Colab · Pandas · NumPy · Matplotlib · scikit-learn

---

Built as the final project of the "Simplified Python for AI" course at TNC Group.
