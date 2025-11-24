Project Title

Predicting Student Math Scores Using Random Forest Regressor

Project Purpose

The purpose of this project is to predict a student’s math score based on their other performance metrics and demographic information.

Specifically, the model aims to:

Understand which factors most influence student performance (e.g., reading score, writing score, gender, parental level of education).

Provide accurate predictions of math scores to help educators identify students who may need additional support.

Demonstrate the application of machine learning techniques (Random Forest Regression) for educational data analysis.

In short, this project shows how data-driven insights can support student success and educational planning.

Dataset

The dataset contains the following information for each student:

Math, Reading, and Writing Scores

Gender (male/female)

Race/Ethnicity

Parents Level of Education

Lunch 

Test Preparation Course Completion


Data Preprocessing

Categorical encoding:

Gender → Binary (0 = female, 1 = male)

Multi-category columns (race, parental level of education, lunch, test prep) - One-Hot Encoding

Feature selection:

Target: Math score

Features: Reading score, writing score, and all encoded categorical features

Train-test split:

80% training, 20% testing

Model

Algorithm: Random Forest Regressor

Parameters: 200 estimators, default settings

Why Random Forest:

Handles non-linear relationships

Works well with mixed data types (numerical + categorical)

Provides feature importance insights

Evaluation Metrics

R² Score: Measures how well the model explains the variance in math scores

Mean Squared Error (MSE): Average squared difference between predicted and actual scores

Root Mean Squared Error (RMSE): Average prediction error in the same unit as the score

Example Results:

R² = 0.85 : Excellent prediction accuracy

RMSE ≈ 6 : On average, predictions are within ±6 points of actual math scores

Visualizations

Correlation Heatmap: Shows relationships between all numeric features

Scatter Plot (Actual vs Predicted): Visual check of model accuracy

Feature Importance Bar Plot: Highlights which features influence predictions the most

How to Use

Load the dataset into the notebook or script.

Run the preprocessing steps (encoding, feature selection).

Train the Random Forest Regressor.

Evaluate the model using R², MSE, RMSE.

Visualize results with scatter plots and feature importance.

Potential Applications

Educational insights: Identify key factors affecting student performance

Early intervention: Predict students at risk of low math scores

Policy making: Inform strategies to improve student outcomes

Based on our analysis, the most important factors for passing math are strong reading and writing skills, followed by gender, lunch and completing a test preparation course.
