---
title: "Predicting the Fire Weather Index in Northern Algeria"
excerpt: "Comparing regularized regression and machine learning models, and checking data quality against the FWI equations."
---

This project compares eleven regression models, including OLS, Lasso, Ridge, Elastic Net, KNN, SVR, a decision tree and a random forest, for predicting the Fire Weather Index (FWI) from 243 daily weather records in two regions of Algeria. Checking every record against the published FWI equations found a single data-entry error that caused about 79% of the linear models' test error. After it was corrected, the tuned linear models reached R² = 0.985 and significantly outperformed the random forest. In this case, checking data quality mattered more than the choice of model.

[Paper (PDF)](/files/FWI_Regression_Paper.pdf) | [GitHub repo](https://github.com/MaxwellMacocloo/Machine-learning-regularization-project)
