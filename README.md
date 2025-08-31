Project Description: Green Destination Data Analysis –
Employee Attrition
The Green Destination Data Analysis – Employee Attrition project aims to explore and
analyze employee data to identify the underlying factors contributing to high attrition
rates within the organization. Employee attrition, or turnover, is a critical challenge for
companies as it directly impacts productivity, talent retention, and organizational
growth.
The dataset is IBM HR Employee Attrition.
Dataset size: 1470 rows × 35 columns Target column = Attrition (Yes/No). Unique ID =
EmployeeNumber. Some constants: EmployeeCount, Over18, StandardHours (can be
dropped).
Target variable: Attrition (Yes/No – whether an employee left the company)
Features: Include employee demographics, job details, income, satisfaction scores, and
work-life-related attributes.
Sample columns: Age, BusinessTravel, Department, DistanceFromHome, Education,
Gender, JobRole, MonthlyIncome, OverTime, YearsAtCompany, etc
This project leverages data analysis and machine
learning techniques to:
Perform Exploratory Data Analysis (EDA) to uncover patterns and correlations in
employee demographics, job roles, and workplace factors.
Apply data preprocessing methods (encoding, scaling, handling categorical/numerical
variables) to prepare the dataset for modeling.
Build and evaluate classification models (Logistic Regression, Decision Tree, Random
Forest) to predict employee attrition.
Generate insightful visualizations such as correlation heatmaps, attrition distributions,
confusion matrices, and ROC curves.
Provide a comprehensive evaluation using metrics like accuracy, classification reports,
confusion matrices, and ROC-AUC scores.
The outcomes of this project aim to help HR teams and management identify key
drivers of attrition, design retention strategies, and improve workforce stability.
Load the dataset: Load the data from the selected CSV file into a pandas DataFrame.
Data cleaning and preparation: Address any missing values, handle categorical
variables, and standardize numerical features as mentioned in the project description.
Exploratory data analysis (eda): Perform the EDA steps outlined in the project
description, including analyzing distributions, correlations, and creating relevant
visualizations to understand the data and the factors influencing attrition.
Feature engineering: Create any necessary new features and prepare the data for model
building by encoding categorical variables and scaling numerical features.
Model building and evaluation: Build and evaluate the classification models (Logistic
Regression, Decision Tree, Random Forest, XGBoost) to predict attrition. Compare their
performance using the specified metrics. Identify feature importance: Determine the
most important features influencing attrition based on the chosen model(s).
Summarize insights: Present the key insights derived from the analysis, including the
factors strongly correlated with attrition and observations about different employee
groups.
Finish task: Provide a summary of the project, the findings, and potential
recommendations based on the analysis.
