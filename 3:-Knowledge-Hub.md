# Research
As customer churn prediction is a prevalent problem in many businesses, we did a research on some approaches adopted or experimented by other people. 

In particular, we came across this research article which detailed an experiment on various kinds of machine learning models that work well in predicting customer churn. The experiment was done on 4 different models - Logistic Regression, K-Nearest Neighbors, Stochastic gradient booster, and Random Forest. Below is the table for the result of the models' performances. (insert citation?) (insert image)

K-Nearest Neighbors had the lowest accuracy out of the 4 models. This could possibly be due to a high dimensionality curse where the model performance deteriorates due to high dimensions of data. As such, we decided to exclude K-Nearest Neighbors.

While the research suggests that Stochastic Gradient Boosting (SGB) is one of the optimal models for churn prediction datasets, we have chosen to utilize XGBoost instead of SGB. Both XGBoost and SGB share fundamental similarities as they belong to the gradient boosting family and are capable of effectively handling complex datasets. However, XGBoost offers several advantages such as parallelized tree building, regularization techniques, and customization flexibility, which can lead to improved predictive performance and scalability. Hence, the final models selected for this project are XGBoost, Logistic Regression, and Random Forest.

Furthermore, we found a science article on various kinds of ensemble learning methods and one of the methods, Stacking, is very applicable in this problem. As such, we adopted this approach and included Logistic Regression and Random Forest to enhance the predictive capabilities of our overall model (Mohammed & Kora, 2023).

Given the multi-class nature of the classification task, four distinct classifications are considered: Active, Reactivated, Dormant, and Churned. To address this, individual models are trained for each class within the ensemble, resulting in a total of four models per algorithm.

# Data Synthesis
Data used is synthesized and the code used can be found in the DataSynthesis folder. The synthesized data will be created in the DataSynthesis > Data > final folder.



# Model Training
## 1. Oversampling


## 2. Hyperparameter Tuning



# Model Prediction