# Model Evaluation: A Metric That Chose Itself

## Objective
I compare classification models using evaluation metrics, decision costs, and paired bootstrap intervals.

## Methodology
- I simulate 10,000 observations and split them into training and test sets.
- I fit logistic regression, a random forest, and gradient boosting.
- I compare accuracy, ROC AUC, average precision, and minimum expected cost on 3,000 test rows.
- I calculate 95% bootstrap intervals using 1,000 resamples.
- I use decision curve analysis to compare net benefit across thresholds.
- I implement paired_gap() and include it in src/evaluation.py.
- I evaluate the fitted models on a shifted population.

## Key Findings
- Boosting has the highest accuracy (0.8923) and average precision (0.7185).
- The forest has the highest ROC AUC (0.8980).
- Logistic regression has the lowest minimum expected cost (0.4347).
- The forest's AUC interval is [0.8837, 0.9120]. Its paired AUC lead over boosting is 0.0078, with an interval of [0.0020, 0.0135].
- A missed-case cost ten times the false-alarm cost implies a threshold of 1/11. Logistic regression's net benefit is 0.1339, compared with 0.0954 for treating everyone.
- Shifting the population increases prevalence from 17.8% to 36.7% and changes evaluation scores without changing the fitted models.

## Files
- Lab18_Completed.ipynb
- src/evaluation.py
- README.md
