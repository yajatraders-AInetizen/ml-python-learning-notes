# AI/ML Cheat Sheets

Quick references for the whole course. Print them, or keep them open while you code and study for interviews.

## 1. Python essentials
```python
squares = [x**2 for x in range(10) if x % 2 == 0]       # list comprehension
lookup = {k: v for k, v in zip(keys, values)}            # dict comprehension
def f(a, b=2, *args, **kwargs): ...                      # defaults, varargs
with open("f.txt") as fh: text = fh.read()               # context manager
try: ... 
except ValueError as e: ...                              # catch specific errors
from collections import Counter, defaultdict
sorted(items, key=lambda r: r["score"], reverse=True)
```
| Type | Mutable | Ordered | Notes |
|---|---|---|---|
| list | yes | yes | general sequence |
| tuple | no | yes | fixed records, hashable |
| set | yes | no | unique items, O(1) membership |
| dict | yes | insertion | key-value, O(1) lookup |

## 2. NumPy
```python
a = np.arange(12).reshape(3, 4); a.shape, a.dtype
a[:, 1], a[a > 5], a[[0, 2]]          # slicing, boolean mask, fancy indexing
a.mean(axis=0); a.sum(axis=1, keepdims=True)
a @ b                                  # matrix multiply
np.where(cond, x, y); np.argsort(a); np.unique(a, return_counts=True)
rng = np.random.default_rng(42)        # reproducible randomness
```
**Broadcasting:** align shapes from the right; dimensions must match or be 1.

## 3. pandas
```python
df.info(); df.describe(); df.isna().sum()
df[(df.age > 30) & (df.city == "Pune")]                 # filter
df.loc[rows, cols]; df.iloc[0:5, 0:3]
df.groupby("city").agg(n=("id", "size"), avg=("income", "mean"))
df.merge(other, on="id", how="left", validate="m:1")
df.pivot_table(index="a", columns="b", values="v", aggfunc="sum")
df["x"] = df.groupby("g")["v"].transform("mean")
df.sort_values("v", ascending=False).head(10)
pd.to_datetime(df.date); df.set_index("date").resample("M").sum()
```

## 4. Statistics
| Need | Tool |
|---|---|
| Compare 2 means | t-test (Welch if variances differ) |
| Compare 3+ means | ANOVA |
| Two categorical variables | chi-square test |
| Non-normal, small samples | Mann-Whitney U |
| Uncertainty without assumptions | bootstrap |
| Many tests | Benjamini-Hochberg or Bonferroni |

**Sample size (two proportions, rough):** n per group ~ 16 * p(1-p) / delta^2 for 80% power and alpha 0.05.
**p-value** = P(data this extreme | null true). It is **not** P(null is true).
**Confidence interval:** a procedure that covers the truth 95% of the time over repeated samples.

## 5. Which algorithm?
| Situation | Try first | Why |
|---|---|---|
| Tabular, classification or regression | Gradient boosting | strong default, handles non-linearity |
| Need interpretability | Logistic / linear regression, shallow tree | readable coefficients or rules |
| Few rows, many features | Regularised linear model | resists overfitting |
| Text | TF-IDF + logistic regression, then transformers | fast strong baseline |
| Images | Pretrained CNN, fine-tuned | needs far less data |
| No labels, find groups | k-means, GMM, DBSCAN | structure discovery |
| Rare anomalies | Isolation forest | no labels needed |
| Recommendations | Item-item CF + content + popularity | handles cold start |
| Forecasting one series | Exponential smoothing / seasonal naive | strong baselines |
| Forecasting many series | Global gradient boosting with lags | shares patterns |

## 6. Scikit-learn workflow
```python
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, stratify=y, random_state=0)
model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))   # preprocessing INSIDE the pipeline
cross_val_score(model, Xtr, ytr, cv=5, scoring="average_precision")
model.fit(Xtr, ytr); model.predict_proba(Xte)[:, 1]
```
Golden rules: split first, fit preprocessing on train only, tune with CV, touch the test set once.

## 7. Metrics
| Task | Metrics |
|---|---|
| Regression | MAE, RMSE, R2, WAPE (relative error) |
| Balanced classification | accuracy, F1 |
| Imbalanced classification | PR-AUC, precision/recall at a threshold, cost |
| Ranking | precision@k, MAP, NDCG |
| Probabilities | log loss, calibration curve, Brier score |
| Clustering | silhouette |
| Forecasting | WAPE, MASE, bias, interval coverage |

Precision = TP/(TP+FP). Recall = TP/(TP+FN). F1 = 2PR/(P+R).

## 8. Bias, variance and fixes
| Symptom | Diagnosis | Try |
|---|---|---|
| Train bad, validation bad | underfitting (high bias) | richer model, better features, less regularisation |
| Train great, validation bad | overfitting (high variance) | more data, regularise, simpler model, early stopping |
| Validation fine, production bad | leakage or drift | check splits, parity, monitor drift |

## 9. Deep learning quick facts
| Concept | Rule of thumb |
|---|---|
| Hidden activation | ReLU (GELU in transformers) |
| Output: binary / multi-class / regression | sigmoid / softmax / linear |
| Loss | binary or categorical cross-entropy / MSE |
| Optimiser | Adam, learning rate 1e-3 to 1e-4 to start |
| Regularisation | dropout, weight decay, augmentation, early stopping |
| Too slow to train | smaller batch counts, mixed precision, pretrained model |

Output size of a convolution: (W - K + 2P) / S + 1.

## 10. SQL
```sql
SELECT c.city, COUNT(*) AS orders, SUM(o.amount) AS revenue
FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'delivered'
GROUP BY c.city HAVING COUNT(*) > 10
ORDER BY revenue DESC LIMIT 5;

WITH x AS (SELECT ...) SELECT * FROM x;                         -- CTE
RANK() OVER (PARTITION BY g ORDER BY v DESC)                    -- top N per group
SUM(v) OVER (ORDER BY d)                                        -- running total
LAG(v) OVER (PARTITION BY u ORDER BY d)                         -- previous row
```
Order of execution: FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT.

## 11. LLM and RAG
| Piece | Notes |
|---|---|
| Prompt | role, task, context, format, examples; ask for structured output and validate it |
| RAG | chunk, embed, index, retrieve (hybrid), rerank, generate with citations, evaluate |
| Evaluation | gold question set; retrieval recall@k; faithfulness; correctness; security tests |
| Cost levers | smaller model, caching, shorter context, batching |
| Risks | hallucination, prompt injection, data leakage, unbounded tool permissions |

## 12. Deployment checklist
- [ ] Preprocessing and model saved together (one pipeline)
- [ ] Input validation and clear error messages
- [ ] Tests: unit, behaviour, and a golden-file regression
- [ ] Container and pinned requirements
- [ ] Logging of inputs, outputs, version and latency
- [ ] Monitoring: drift (PSI), error rate, business KPI
- [ ] Rollback plan and model registry entry

## 13. Project README template
1. **Problem and metric** (one paragraph, business terms)
2. **Data** (source, size, limitations, synthetic or real)
3. **Approach** (baseline, models tried, why)
4. **Results** (table with baseline vs final; the metric that matters)
5. **Error analysis and limits**
6. **How to run** (three commands)
7. **Next steps**
