# Customer Churn Prediction Using Machine Learning

  ## Problem Statement
    To build a machine learning model that predicts customer churn and minimizes revenue loss by reducing false negatives (customers who churn but are predicted to stay).

  ## Dataset
    Dataset: Telco Customer Churn Dataset (IBM)
    Target Variable: Churn
      1 → Customer churned
      0 → Customer stayed

  ## Key Features
    Tenure
    MonthlyCharges
    TotalCharges
    Contract type
    Internet service
    Tech support
    Payment method

  ## Technologies & Tools Used
    Python
    Pandas
    NumPy
    Scikit-learn
    XGBoost
    Imbalanced-learn (SMOTE)
    Matplotlib
    Seaborn

  ## Project Workflow
    Data Preprocessing
      Removed unnecessary columns
      Converted TotalCharges to numeric and handled missing values
      Encoded target variable (Churn)
      Applied One-Hot Encoding to categorical features
      Used SMOTE to handle class imbalance

    Model Building
      The following models were trained and evaluated:
        Logistic Regression
        Random Forest
        XGBoost (Best performing model)

    Model Evaluation
      Evaluation metrics used:
      Accuracy
      Precision
      Recall
      F1-score
      Confusion Matrix
      ROC-AUC

  ##### XGBoost Results (Default Threshold = 0.5)
  ##### Accuracy: ~80%
  ##### Recall (Churn class): ~66%

## Business-Focused Optimization
  Since false negatives are more costly in churn prediction, the classification threshold was adjusted:
    Default threshold: 0.5
    Optimized threshold: 0.4

  ### Result:
    Reduced false negatives
    Improved recall for churned customers
    Accepted slight decrease in precision (business-friendly tradeoff)

## Key Insights
  Customers with month-to-month contracts have higher churn rates
  Short-tenure customers are more likely to churn
  Lack of technical support increases churn probability
  Higher monthly charges correlate with higher churn
