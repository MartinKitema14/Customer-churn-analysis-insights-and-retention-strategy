Customer Churn Prediction – SyriaTel
Project Overview

Customer churn is a critical challenge for telecom companies. This project focuses on predicting whether a customer is likely to leave (churn) using historical customer data.

The goal is to identify at-risk customers early and enable proactive retention strategies that reduce revenue loss.

Business Objective
Predict customer churn (Yes/No)
Identify key drivers of churn
Support data-driven customer retention strategies

Key Question:
Can we identify customers at risk early enough to intervene?

Dataset Description
Source: SyriaTel Customer Data
Records: 3,333 customers
Features: 21 variables
Target Variable: churn (1 = churn, 0 = no churn)
Key Characteristics
No missing values
No duplicate records
Mix of numerical and categorical features
Includes:
Customer usage behavior
Service interactions
Subscription plans
⚖️ Class Distribution
Non-churn: ~85%
Churn: ~15%

Insight: The dataset is imbalanced, requiring special handling during modeling.

Data Preparation

Key preprocessing steps:

Converted target variable to binary (0/1)
Removed non-predictive features:
Phone number
Area code
Encoded categorical variables:
Binary encoding (Yes/No → 0/1)
One-hot encoding for state
Removed redundant features:
Dropped charge-related variables due to high correlation with usage
Train-Test Split
Training set: 80%
Testing set: 20%
Stratified sampling used to maintain class balance
⚖️ Handling Class Imbalance
Applied class_weight = balanced
Focused on evaluation metrics:
Recall (primary)
ROC-AUC

Priority: Correctly identify churners

Models Implemented

The following machine learning models were trained and optimized:

Logistic Regression
Decision Tree
Random Forest
Gradient Boosting

Hyperparameter tuning was performed using GridSearchCV.

Model Performance
Model	Accuracy	Recall (Churn)	Precision (Churn)	Verdict
Logistic Regression	0.77	0.75	0.36	High recall, low precision
Decision Tree	0.86	0.74	0.52	Balanced
Random Forest	0.87	0.72	0.53	Stable
Gradient Boosting	0.95	0.72	0.95	⭐ Best Model
Best Model: Gradient Boosting

Gradient Boosting achieved the best overall performance:

High accuracy (95%)
Strong precision (95%)
Good recall (72%)

Provides the best balance between identifying churners and minimizing false alarms.

Key Insights
1. Customer Experience Drives Churn
Frequent customer service calls strongly correlate with churn
Indicates dissatisfaction or unresolved issues
2. High Usage Customers Are At Risk
Customers with high daytime usage are more likely to churn
These are high-value customers
3. Service Plans Influence Churn
International plan users show higher churn likelihood
Suggests pricing or value concerns
💡 Business Recommendations
1. Proactive Customer Retention
Flag customers with repeated service calls
Intervene before churn occurs
2. Loyalty Programs
Reward high-usage customers
Offer personalized incentives
3. Improve Service Quality
Reduce repeat complaints
Strengthen customer support processes
Business Impact
Reduced churn rate
Increased customer retention
Improved customer satisfaction
Higher long-term revenue
Conclusion

Customer churn is both predictable and manageable.

By leveraging machine learning and focusing on key drivers such as customer experience and usage behavior, businesses can take proactive steps to retain customers and improve profitability.

Technologies Used
Python
Pandas, NumPy
Scikit-learn
Matplotlib# Customer-churn-analysis-insights-and-retention-strategy
