# MSCS 634 – Project Deliverable 2  
Regression Modeling and Performance Evaluation  
Dataset: Bank Marketing (UCI Machine Learning Repository)

## Overview
This deliverable continues the work from Project Deliverable 1, where the Bank Marketing dataset was cleaned, documented, and prepared for modeling. In this phase, regression models were developed to predict the likelihood that a customer will subscribe to a term deposit. The analysis includes feature engineering, model training, cross validation, evaluation metrics, and comparison of model performance.

The objective is to assess how well linear models capture the relationship between customer attributes, past campaign engagement, macroeconomic indicators, and subscription outcomes.

## Dataset Summary
The dataset contains 41,176 cleaned records with demographic, behavioral, and economic variables collected during multiple direct marketing campaigns conducted by a Portuguese bank. Key features include age, job type, education, contact history, campaign details, and macroeconomic indicators such as consumer price index and Euribor rate. The target variable y indicates whether a customer subscribed to a term deposit. For regression modeling, it was encoded as a numeric variable y_binary.

This dataset is suitable for regression because the binary target can be treated as a continuous probability-like outcome. It also supports classification and clustering tasks that will be explored in later deliverables.

## Feature Engineering
Several feature engineering steps were applied to strengthen model performance and handle data issues identified during exploration:

• Conversion of the target to a numeric binary variable  
• Creation of a missingness indicator for the pdays field  
• Median imputation for pdays  
• Log transformations for skewed count variables such as campaign and previous  
• Removal of duration to prevent data leakage  
• One hot encoding of all categorical attributes  
• Scaling of all numerical features

These engineered features provide a stable input space for linear models and help control the influence of extreme values.

## Modeling Approach
Three models were evaluated:

1. Baseline model predicting the mean subscription rate  
2. Linear regression  
3. Ridge regression with L2 regularization  

All models used identical preprocessing through a ColumnTransformer pipeline. Cross validation was performed using five folds on the training split to assess generalization performance before evaluating on the test set.

## Model Results

| Model              | CV R²    | CV RMSE | Test R² | Test RMSE |
|--------------------|----------|---------|---------|-----------|
| Baseline           | -0.0001  | 0.315   |   –     |    –      |
| Linear Regression  |  0.2109  | 0.2794  | 0.2092  | 0.2868    |
| Ridge Regression   |  0.2114  | 0.2793  | 0.2093  | 0.2868    |

The baseline explains almost none of the variance and serves only as a reference point. Both linear and ridge regression show significant improvement, capturing about twenty percent of the variance in the binary target and reducing RMSE by a noticeable margin. Test set performance closely matches cross validation results, indicating consistent generalization. Ridge regression is slightly more stable and is the preferred model for this deliverable.

## Visualizations
The notebook includes the following visualizations:

• Histograms comparing subscriber and non-subscriber groups  
• Model performance bar charts for R² and RMSE  
• Predicted vs actual scatter plot for ridge regression  

These visualizations illustrate feature behavior, model accuracy, and the alignment between predictions and actual outcomes.

## Insights
• Regression models capture meaningful patterns in the dataset, though the decision process still contains considerable unexplained variability.  
• Customers contacted fewer times in the same campaign tend to have higher conversion rates.  
• Previous contact history improves the likelihood of subscription.  
• Macroeconomic features, especially Euribor rate and employment variation, show strong predictive influence.  
• Ridge regression provides slightly more stable predictions and is better suited for handling correlated features and large one hot encoded spaces.

## Challenges and Resolutions
• The pdays variable required careful handling due to the 999 placeholder representing no previous contact. This was resolved by creating both an imputed value and a missingness indicator.  
• Several categorical fields contained unknown entries. These were kept as separate categories because the missingness itself carries predictive information.  
• Feature skewness was addressed through log transformations to stabilize model training.  
• Avoiding the duration variable was necessary to prevent data leakage, since it is only known after the call takes place.

## Conclusion
The regression models developed in this deliverable successfully extracted valuable information from the dataset and demonstrated measurable predictive capability. While the explained variance is moderate, the results align with expectations for behavioral marketing data. Ridge regression produced the most stable model and serves as the foundation for future classification modeling in Deliverable 3.
