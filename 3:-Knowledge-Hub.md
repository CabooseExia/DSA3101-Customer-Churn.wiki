# Research
As customer churn prediction is a prevalent problem in many businesses, we did a research on some approaches adopted or experimented by other people. 

In particular, we came across this research article which detailed an experiment on various kinds of machine learning models that work well in predicting customer churn. The experiment was done on 4 different models - Logistic Regression, K-Nearest Neighbors, Stochastic gradient booster, and Random Forest. Below is the table for the result of the models' performances (Prabadevi, Shalini, & Kavitha, 2023).

![Research Result](https://drive.google.com/uc?export=download&id=1FMC5pPHFCYgUryaQdhkCHpU8WcsqrE4g)

K-Nearest Neighbors had the lowest accuracy out of the 4 models. This could possibly be due to a high dimensionality curse where the model performance deteriorates due to high dimensions of data. As such, we decided to exclude K-Nearest Neighbors.

While the research suggests that Stochastic Gradient Boosting (SGB) is one of the optimal models for churn prediction datasets, we have chosen to utilize XGBoost instead of SGB. Both XGBoost and SGB share fundamental similarities as they belong to the gradient boosting family and are capable of effectively handling complex datasets. However, XGBoost offers several advantages such as parallelized tree building, regularization techniques, and customization flexibility, which can lead to improved predictive performance and scalability. Hence, the final models selected for this project are XGBoost, Logistic Regression, and Random Forest.

Furthermore, we found a science article on various kinds of ensemble learning methods and one of the methods, Stacking, is very applicable in this problem. As such, we adopted this approach and included Logistic Regression and Random Forest to enhance the predictive capabilities of our overall model (Mohammed & Kora, 2023).

# Data Synthesis
Data used is synthesized and the code used can be found in the Data_Synthesis folder. The synthesized data can be found in the Data_Synthesis > Data > final folder. Here are the finalized Features and their types:

| Feature                           | Type          |
|-----------------------------------|---------------|
| Gender                            | object        |
| Age                               | int32         |
| Tenure                            | int32         |
| Balance                           | float64       |
| NumOfProducts                     | int64         |
| EstimatedSalary                   | int32         |
| Exited                            | int64         |
| CustomerId                        | int32         |
| ChurnDate                         | datetime64[ns]|
| MonthsInactive                    | float64       |
| TransactionFreq                   | int32         |
| TransactionAmt                    | float64       |
| ServiceSupportFrequency           | int32         |
| NPS                               | float64       |
| Education                         | object        |
| EmploymentStatus                  | object        |
| MaritalStatus                     | object        |
| HousingStatus                     | object        |
| Dependants                        | int32         |
| MarketingOffersAcceptance         | float64       |
| PaymentMethod                     | object        |
| BrandSatisfaction                 | int32         |
| FeatureSatisfaction               | int32         |
| SupportSatisfaction               | int32         |
| FeatureSupportFrequency           | int32         |
| LoanAmt                           | float64       |
| IncomeSource                      | object        |
| Retention                         | float64       |
| ChangeInBehaviourMkt              | float64       |
| ChangeInBehaviourCust             | float64       |
| PrevLifecycle                     | object        |
| CurrLifecycle                     | object        |
| Happiness                         | int64         |
| SocialInfluencer                  | int64         |
| Savings Savant                    | float64       |
| Digital Dynamos                   | float64       |
| Trustee Tribe                     | float64       |
| N_Savings Savant                  | float64       |
| N_Digital Dynamos                 | float64       |
| N_Trustee Tribe                   | float64       |
| FirstPersona                      | object        |
| SecondPersona                     | object        |
| ThirdPersona                      | object        |
| CombinedPersonas                  | object        |
| PrevLifecycle_Active              | int32         |
| PrevLifecycle_Churned             | int32         |
| PrevLifecycle_Dormant             | int32         |
| PrevLifecycle_Reactivated         | int32         |
| CurrLifecycle_Active              | int32         |
| CurrLifecycle_Churned             | int32         |
| CurrLifecycle_Dormant             | int32         |
| CurrLifecycle_Reactivated         | int32         |


# Model Training
Given the multi-class nature of the classification task, four distinct classifications are considered: Active, Reactivated, Dormant, and Churned. To address this, individual models are trained for each class within the ensemble, resulting in a total of four models per algorithm.

## 1. Oversampling
The dataset is imbalanced across all four models due to the data's characteristics. Thus, to address bias and overfitting concerns, we counter this imbalance by employing oversampling before model training. We utilise SMOTE for this purpose, as it is recognized for its ability to maintain information integrity and effectively handle complex data that may not be adequately represented through simple duplication.

## 2. Hyperparameter Tuning
For each algorithm, four models are trained and tuned with the training data, focusing on predicting the probability of a customer belonging to a specific class—Active, Reactivated, Dormant, or Churned. This training process leverages demographic and historical transaction data encompassing various customer attributes and behaviours.



# Model Prediction

![Active](https://drive.google.com/uc?export=download&id=1Nb87o8eWBkNAdfktKZ4crjKa-Fv083ky)

**Probability Estimation:** Each trained model generates probabilities associated with the likelihood of a customer belonging to a particular class. These probabilities are calculated based on the input features and the learned parameters of the model.

**Combination of Probabilities:** The probabilities obtained from the individual models are aggregated to derive a comprehensive assessment. This aggregation involves computing the average probability for each class across the ensemble of models. Consequently, four average probabilities emerge: the average probability of being Active, Reactivated, Dormant, and Churned.

**Truncation of probabilities for impossible transitions:** From table 1, there are some transitions that are not possible to happen. To account for these cases, we ensure that the probabilities of such transitions are zero.

**Normalization of probabilities:** An important rule in probability is that for each lifecycle classification, the probabilities of it transiting to every other possible classification must add up to 1. As such, we did a normalization of the probabilities to ensure that the rule of probability is adhered.

**Final Prediction:** The culmination of the predictive process involves selecting the class with the highest average probability as the final prediction. By identifying the class with the greatest likelihood, the model effectively predicts the customer's churn status.
The utilization of an ensemble approach, coupled with the aggregation of probabilities across multiple models, enhances the robustness and reliability of the predictions. This methodology enables a comprehensive analysis of customer churn behavior, empowering businesses to proactively address potential churn risks and implement targeted retention strategies.

# Model Performance
![Model performance](https://drive.google.com/uc?export=download&id=1wABG6re-CVm42EmjM0Jarsf6v3xCt48C)
