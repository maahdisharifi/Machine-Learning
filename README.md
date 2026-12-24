# Machine Learning Course Projects

A collection of practical assignments completed as part of the **Basics of Machine Learning** course at the University of Tehran (Fall 2026). The course is ongoing.

The projects connect mathematical foundations with computational experiments, emphasizing probabilistic modeling, Bayesian decision theory, optimization, implementations from scratch, and rigorous model evaluation.

## Projects Overview

### HW1 — Bayesian Classification and Probabilistic Models

#### [Q1 — Multiclass Bayes Decision Boundaries](HW1/ML_HW1_Q1.ipynb)
- Derived Gaussian discriminant functions and identified active and hidden decision boundaries under changing class priors.
- Analytically determined the critical prior below which a class has no decision region under zero-one loss.
- Compared minimum-error and minimum-risk decision rules under asymmetric misclassification costs, verifying analytical confusion probabilities through Monte Carlo simulation.

#### [Q2 — Multinomial Naive Bayes Spam Filtering](HW1/ML_HW1_Q2.ipynb)
- Implemented a text classification pipeline and Multinomial Naive Bayes from scratch, including vocabulary construction, Laplace smoothing, and numerically stable log-space inference.
- Computed confusion matrices, precision, recall, F1-score, ROC curves, and AUC without relying on built-in classifier or ROC routines.
- Selected a Neyman–Pearson operating threshold on validation data and investigated false-positive uncertainty using confidence intervals and repeated splits.
- Achieved **97.94% test accuracy** and **0.9755 ROC-AUC** under the default decision rule on the supplied SMS dataset.

#### [Q3 — Gaussian Naive Bayes and QDA](HW1/ML_HW1_Q3.ipynb)
- Implemented multiclass Gaussian Naive Bayes and regularized quadratic discriminant analysis (QDA) on the E. coli dataset, retaining five classes for evaluation.
- Investigated near-zero variances, singular covariance matrices, numerical stability, and the effects of regularization.
- Implemented multiclass precision, recall, and macro-, micro-, and weighted-F1 metrics; selected a variance floor using training-set cross-validation.

### HW2 — Statistical Estimation and Decision-Making

#### [Q1 — Regression Under Different Noise Assumptions](HW2/ML_HW2_Q1.ipynb)
- Compared MSE and MAE regression objectives under homoscedastic and heteroscedastic noise and derived their likelihood interpretations.
- Analyzed outlier sensitivity and fitted a Gaussian model with traffic-dependent variance using maximum likelihood.
- Evaluated predictive uncertainty through residual diagnostics, interval coverage, and held-out negative log-likelihood.
- Applied 90th-percentile quantile regression to delivery-time prediction, where underestimating delays is more costly than overestimating them.

#### [Q2 — Bayesian CTR Estimation and Allocation](HW2/ML_HW2_Q2.ipynb)
- Implemented Beta–Binomial posterior updates and compared maximum likelihood, MAP, posterior mean, and posterior median estimators.
- Computed credible intervals, posterior predictive probabilities, and the probability that one recommendation system outperforms another.
- Simulated greedy allocation and Thompson sampling, comparing cumulative clicks and regret under different true click-through rates.
- Investigated how prior strength affects the amount of evidence required to correct an inaccurate prior.

#### [Q3 — Cost-Sensitive Fraud Detection](HW2/ML_HW2_Q3.ipynb)
- Trained logistic regression on balanced data and corrected posterior probabilities for deployment with a 1% fraud prevalence.
- Derived Bayes-optimal decision thresholds from asymmetric financial costs and evaluated calibration using log-loss, Brier score, and reliability diagrams.
- Compared accuracy-based and cost-based policies, and analyzed performance deterioration when class-conditional feature distributions changed.
- On the supplied unshifted deployment dataset, prior correction reduced log-loss from **0.0804 to 0.0091**; cost-sensitive thresholding reduced modeled misclassification costs from **€25,060 to €6,860** compared with using corrected probabilities at a 0.5 threshold.

### HW3 — Nonparametric Learning, SVMs and Model Evaluation

#### [Q1 — k-NN and Parzen Window Classifiers](HW3/ML_HW3_Q1.ipynb)
- Implemented k-nearest neighbors and Gaussian-window Parzen classification from scratch using NumPy.
- Used leave-one-out cross-validation to select neighborhood size and kernel bandwidth; analyzed feature scaling, noise dimensions, and distance concentration.
- Applied Wilson editing and Hart condensing to reduce the stored training set and compared nonparametric classifiers with Gaussian Bayes models (LDA, QDA, and diagonal covariance).
- Standardization reduced k-NN test error from **27.8% to 3.7%** on the Wine dataset; the selected Parzen classifier made no errors on the 54-sample test split.

#### [Q2 — Linear SVM from Scratch](HW3/ML_HW3_Q2.ipynb)
- Implemented a linear support vector machine in NumPy using L2-regularized hinge loss and subgradient descent.
- Verified analytical subgradients through finite-difference checks and analyzed optimization convergence.
- Compared the implementation with scikit-learn's linear SVC under equivalent regularization, achieving **97.37% test accuracy** and agreement on all 114 test predictions on the Wisconsin Diagnostic Breast Cancer dataset.

#### [Q3 — Decision Trees vs. Linear and RBF SVMs](HW3/ML_HW3_Q3.ipynb)
- Compared decision trees, linear SVMs, and RBF-kernel SVMs on synthetic blobs, moons, and concentric circles.
- Selected hyperparameters on validation data and visualized learned decision regions to analyze model assumptions and overfitting.
- Implemented paired bootstrap confidence intervals and permutation importance to evaluate model differences and feature reliance.
- Investigated statistical uncertainty on small test sets by repeating evaluation on larger independently generated samples.

## Technologies

- **Language:** Python
- **Numerical and statistical computing:** NumPy, SciPy
- **Data analysis:** Pandas
- **Machine learning:** scikit-learn
- **Visualization:** Matplotlib
- **Environment:** Jupyter Notebook

## Repository Structure

```text
Machine Learning/
├── HW1/
│   ├── description.pdf
│   ├── ecoli.csv
│   ├── ML_HW1_Q1.ipynb
│   ├── ML_HW1_Q2.ipynb
│   ├── ML_HW1_Q3.ipynb
│   └── sms.csv
├── HW2/
│   ├── Datasets/
│   │   ├── balanced_test.csv
│   │   ├── balanced_train.csv
│   │   ├── dataset1_heteroscedastic.csv
│   │   ├── dataset1_homoscedastic.csv
│   │   ├── deployment_test.csv
│   │   └── distribution_shift_test.csv
│   ├── description.pdf
│   ├── ML_HW2_Q1.ipynb
│   ├── ML_HW2_Q2.ipynb
│   └── ML_HW2_Q3.ipynb
└── HW3/
    ├── description.pdf
    ├── ML_HW3_Q1.ipynb
    ├── ML_HW3_Q2.ipynb
    └── ML_HW3_Q3.ipynb
```

## Getting Started

Install the main dependencies in a Python environment:

```bash
pip install numpy scipy pandas matplotlib scikit-learn jupyter
```

Open a notebook from its corresponding homework directory and run the cells in order. The CSV files required by HW1 and HW2 are included in their respective directories; HW3 uses scikit-learn datasets and synthetic data generators.

## Notes

- Each `description.pdf` contains the original assignment, including theoretical and practical questions. This repository includes notebook solutions to the practical questions.
- Numerical results above are from the saved notebook outputs and refer to the particular experimental datasets and splits used in the assignments, not production benchmarks.
- The course is ongoing; additional assignments may be added as they are completed.
