# ML Interview Questions (free sample)

A free sample from a larger question bank. Try to answer aloud before reading the answer.


## Machine Learning Fundamentals

**1. Supervised vs unsupervised vs reinforcement learning?**  
Supervised learns from labelled examples; unsupervised finds structure without labels; reinforcement learns actions from rewards through interaction.

**2. Explain the bias-variance trade-off.**  
Simple models underfit (high bias); complex models overfit (high variance). Aim for the complexity that minimises error on unseen data.

**3. What is overfitting and how do you prevent it?**  
Fitting noise so training performance is high but test is low. Use more data, simpler models, regularisation, cross-validation, early stopping, dropout and feature selection.

**4. What is data leakage? Give examples.**  
Information from outside the training context leaking into features or preprocessing: fitting a scaler on all data, using future information, duplicates across splits, or a feature derived from the target.

**5. Why split into train, validation and test?**  
Train fits parameters, validation tunes choices, test gives one final unbiased estimate. Reusing test for tuning makes the estimate optimistic.

**6. What is k-fold cross-validation?**  
Split the data into k parts, train on k-1 and validate on the remaining one, rotate, then average. Use stratified for classes and time-based splits for time series.

**7. L1 vs L2 regularisation?**  
L1 (lasso) adds absolute weights and can set some to zero (feature selection); L2 (ridge) adds squared weights and shrinks all of them smoothly.

**8. What is feature scaling and when is it needed?**  
Putting features on comparable ranges. Needed for distance-based and gradient-based models (kNN, SVM, neural nets, regularised regression); not for trees.

**9. How do you handle categorical variables?**  
One-hot for low cardinality, ordinal for ordered categories, target or frequency encoding (with leakage safeguards) or embeddings for high cardinality.

**10. How do you handle class imbalance?**  
Choose proper metrics (PR-AUC, recall at precision), use class weights, resample carefully inside the training folds, tune the threshold, and collect more minority data.

**11. Explain gradient descent.**  
Iteratively move parameters in the direction of the negative gradient of the loss, scaled by the learning rate.

**12. Batch, mini-batch and stochastic gradient descent?**  
They use all data, a subset, or one example per update; mini-batch balances stability and speed.

**13. What is the learning rate and what goes wrong if it is bad?**  
The step size. Too high diverges or oscillates; too low is slow or gets stuck.

**14. What is a hyperparameter?**  
A setting chosen before training (depth, learning rate, regularisation strength), as opposed to parameters learned from data.

**15. Grid search vs random search vs Bayesian optimisation?**  
Grid tries every combination; random samples the space and often finds good settings faster; Bayesian uses past results to choose promising points.

**16. What is the curse of dimensionality?**  
As dimensions grow, data becomes sparse and distances less meaningful, so models need far more data.

**17. What is feature engineering?**  
Creating informative inputs from raw data (ratios, aggregates, time features, text and interaction features) using domain knowledge.

**18. What is feature selection and why?**  
Choosing a subset of useful features to reduce overfitting, cost and complexity; methods include filters, wrappers (RFE) and embedded (lasso, tree importances).

**19. Parametric vs non-parametric models?**  
Parametric models have a fixed number of parameters (linear regression); non-parametric complexity grows with data (kNN, trees).

**20. Generative vs discriminative models?**  
Discriminative models learn P(y|x) directly; generative models learn how data is generated (P(x,y)) and can create samples.

**21. What is an ensemble and why does it work?**  
Combining models to reduce error. Averaging diverse, individually decent models reduces variance; boosting reduces bias.

**22. Bagging vs boosting vs stacking?**  
Bagging trains models in parallel on bootstrap samples (random forest); boosting trains sequentially to fix earlier errors (gradient boosting); stacking trains a model on other models' predictions.

**23. How do you explain a baseline and why start with one?**  
A simple benchmark (mean, majority class, last value, logistic regression) tells you whether a complex model adds value.

**24. What is a learning curve?**  
Training and validation error versus training size; it shows whether more data or a different model would help.

**25. What is transfer learning?**  
Reusing a model trained on a large task as the starting point for a related task with less data.

**26. Online vs batch learning?**  
Batch trains on the full dataset periodically; online updates continuously as new data arrives.

**27. What is calibration?**  
Whether predicted probabilities match observed frequencies (70% predictions are right about 70% of the time). Fix with Platt scaling or isotonic regression.


## Regression and Classification Metrics

**28. MAE vs MSE vs RMSE?**  
MAE is the average absolute error, robust to outliers; MSE squares errors and penalises large ones; RMSE is the square root of MSE in the target's units.

**29. What does R-squared mean and what are its limits?**  
The share of variance explained. It always rises with more features (use adjusted R-squared) and says nothing about bias or causation.

**30. When is MAPE a bad metric?**  
When actual values are near zero (division blows up) and it is asymmetric; consider WAPE or MASE.

**31. Precision, recall and F1?**  
Precision = TP/(TP+FP); recall = TP/(TP+FN); F1 is their harmonic mean.

**32. When do you prefer precision over recall?**  
When false positives are costly (spam filter blocking real mail); prefer recall when misses are costly (disease screening, fraud).

**33. What is ROC-AUC and what does it mean?**  
The probability a random positive is ranked above a random negative. It ignores the threshold but can look flattering on heavily imbalanced data.

**34. ROC-AUC vs PR-AUC?**  
PR-AUC focuses on the positive class and is more informative when positives are rare.

**35. What is a confusion matrix?**  
A table of actual vs predicted classes showing TP, FP, FN, TN.

**36. Why is accuracy misleading?**  
With imbalanced classes a trivial model can score high; accuracy ignores error costs.

**37. How do you choose a classification threshold?**  
From the business cost of each error type, a required precision or recall, or review capacity, not automatically 0.5.

**38. What is log loss?**  
The negative average log-probability assigned to the true class; punishes confident wrong predictions.

**39. What metrics suit ranking and recommendation?**  
Precision@k, recall@k, MAP, NDCG, plus coverage, diversity and novelty.

**40. What metrics suit clustering?**  
Silhouette score, Davies-Bouldin, and stability; remember there is no ground truth, so interpretability matters.

**41. What is Cohen's kappa?**  
Agreement between raters (or model and labels) corrected for chance.
