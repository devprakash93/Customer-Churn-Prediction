# Customer Churn Prediction Using Machine Learning

## Overview
This project aims to predict customer churn for a telecommunications company using Machine Learning techniques. Customer churn refers to the phenomenon where customers stop doing business with a company. Predicting churn helps the business to take proactive measures to retain high-risk customers, thereby saving revenue and maintaining a healthy customer base.

## Dataset
The dataset used in this project is the **Telco Customer Churn** dataset (`WA_Fn-UseC_-Telco-Customer-Churn.csv`). It contains information about a fictional telco company that provided home phone and Internet services to 7043 customers in California in Q3. 

The dataset includes features such as:
- **Demographics:** Gender, age range (SeniorCitizen), and whether they have partners and dependents.
- **Services:** Phone service, multiple lines, internet service type (DSL, Fiber optic), online security, online backup, device protection, tech support, streaming TV, and streaming movies.
- **Account Information:** Tenure (months the customer has stayed), contract type (Month-to-month, One year, Two year), paperless billing, payment method, monthly charges, and total charges.
- **Target Variable (Churn):** Whether the customer churned or not (Yes or No).

## Project Structure
- `Customer_Churn_Prediction_using_ML.ipynb`: A Jupyter Notebook containing the complete machine learning pipeline, including Data Exploration, Preprocessing, Feature Engineering, Model Training, and Evaluation.
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`: The dataset used for training and evaluating the models.

## Machine Learning Workflow
1. **Exploratory Data Analysis (EDA):** Understanding the distribution of variables, handling missing values, and visualizing relationships between features and the target variable.
2. **Data Preprocessing:** Encoding categorical variables, scaling numerical features, and splitting the data into training and testing sets.
3. **Model Building:** Training various machine learning models (e.g., Logistic Regression, Random Forest, Support Vector Machines, Gradient Boosting).
4. **Model Evaluation:** Evaluating models based on accuracy, precision, recall, F1-score, and ROC-AUC score to determine the best-performing algorithm for this specific business problem.

## How to Run
To run the notebook locally, ensure you have Python installed along with the following libraries:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

You can install them via pip:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Then, launch Jupyter Notebook:
```bash
jupyter notebook
```
Open `Customer_Churn_Prediction_using_ML.ipynb` and run the cells sequentially.

## Author
[devprakash93](https://github.com/devprakash93)
