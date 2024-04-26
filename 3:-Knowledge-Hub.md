# Research
As customer churn prediction is a prevalent problem in many businesses, we did a research on some approaches adopted or experimented by other people. 

In particular, we came across this research article which detailed an experiment on various kinds of machine learning models that work well in predicting customer churn. The experiment was done on 4 different models - Logistic Regression, K-Nearest Neighbors, Stochastic gradient booster, and Random Forest. Below is the table for the result of the models' performances. (insert citation?) (insert image)

K-Nearest Neighbors had the lowest accuracy out of the 4 models. This could possibly be due to a high dimensionality curse where the model performance deteriorates due to high dimensions of data. As such, we decided to exclude K-Nearest Neighbors.

While the research suggests that Stochastic Gradient Boosting (SGB) is one of the optimal models for churn prediction datasets, we have chosen to utilize XGBoost instead of SGB. Both XGBoost and SGB share fundamental similarities as they belong to the gradient boosting family and are capable of effectively handling complex datasets. However, XGBoost offers several advantages such as parallelized tree building, regularization techniques, and customization flexibility, which can lead to improved predictive performance and scalability. Hence, the final models selected for this project are XGBoost, Logistic Regression, and Random Forest.

Furthermore, we found a science article on various kinds of ensemble learning methods and one of the methods, Stacking, is very applicable in this problem. As such, we adopted this approach and included Logistic Regression and Random Forest to enhance the predictive capabilities of our overall model (Mohammed & Kora, 2023).

Given the multi-class nature of the classification task, four distinct classifications are considered: Active, Reactivated, Dormant, and Churned. To address this, individual models are trained for each class within the ensemble, resulting in a total of four models per algorithm.

# Data Synthesis
Data used is synthesized and the code used can be found in the DataSynthesis folder. The synthesized data can be found in the DataSynthesis > Data > final folder. Here are the finalized Features and their types:

Gender                               object <br />
Age                                   int32 <br />
Tenure                                int32 <br />
Balance                             float64 <br />
NumOfProducts                         int64 <br />
EstimatedSalary                       int32 <br />
Exited                                int64 <br />
CustomerId                            int32 <br />
ChurnDate                    datetime64[ns] <br />
MonthsInactive                      float64 <br />
TransactionFreq                       int32 <br />
TransactionAmt                      float64 <br />
ServiceSupportFrequency               int32 <br />
NPS                                 float64 <br />
Education                            object <br />
EmploymentStatus                     object <br />
MaritalStatus                        object <br />
HousingStatus                        object <br />
Dependants                            int32 <br />
MarketingOffersAcceptance           float64 <br />
PaymentMethod                        object <br />
BrandSatisfaction                     int32 <br />
FeatureSatisfaction                   int32 <br />
SupportSatisfaction                   int32 <br />
FeatureSupportFrequency               int32 <br />
LoanAmt                             float64 <br />
IncomeSource                         object <br />
Retention                           float64 <br />
ChangeInBehaviourMkt                float64 <br />
ChangeInBehaviourCust               float64 <br />
PrevLifecycle                        object <br />
CurrLifecycle                        object <br />
Happiness                             int64 <br />
SocialInfluencer                      int64 <br />
Savings Savant                      float64 <br />
Digital Dynamos                     float64 <br />
Trustee Tribe                       float64 <br />
N_Savings Savant                    float64 <br />
N_Digital Dynamos                   float64 <br />
N_Trustee Tribe                     float64 <br />
FirstPersona                         object <br />
SecondPersona                        object <br />
ThirdPersona                         object <br />
CombinedPersonas                     object <br />
PrevLifecycle_Active                  int32 <br />
PrevLifecycle_Churned                 int32 <br />
PrevLifecycle_Dormant                 int32 <br />
PrevLifecycle_Reactivated             int32 <br />
CurrLifecycle_Active                  int32 <br />
CurrLifecycle_Churned                 int32 <br />
CurrLifecycle_Dormant                 int32 <br />
CurrLifecycle_Reactivated             int32 <br />


# Model Training
## 1. Oversampling


## 2. Hyperparameter Tuning



# Model Prediction