# E-commerce Customer Purchase Intention Prediction

## Project Overview

This project explores the application of data analytics and machine learning techniques to predict whether an e-commerce website visitor's browsing session will result in a purchase.

Using historical website session data, the project applies Exploratory Data Analysis (EDA) and Logistic Regression to investigate customer browsing behaviour, identify patterns associated with purchasing decisions, and develop a predictive classification model.

The objective is to demonstrate how behavioural data can be transformed into meaningful business insights and predictive intelligence to support e-commerce conversion optimisation and customer engagement strategies.

## Business Problem

E-commerce businesses generate substantial amounts of customer interaction data through website visits and browsing sessions. However, understanding which sessions are likely to result in purchases remains a challenge.

Without insights into purchasing behaviour, businesses may struggle to identify potential customers, optimise marketing activities and make informed decisions about customer engagement.

This project addresses the problem by developing a classification model capable of predicting whether a website session will result in a purchase.

## Project Objectives

- Perform exploratory data analysis to understand website visitor behaviour and identify patterns within the dataset.
- Investigate relationships between browsing activities, session characteristics and purchasing outcomes.
- Identify relevant features that may contribute to predicting purchase intention.
- Develop a Logistic Regression classification model to predict purchasing outcomes.
- Evaluate model performance using appropriate classification metrics.
- Translate analytical findings into actionable business recommendations.

## Dataset Description

The project uses the Online Shoppers Purchasing Intention dataset, which contains information about e-commerce website sessions and their corresponding purchasing outcomes.

The dataset includes numerical and categorical variables relating to visitor behaviour, browsing activities, website performance and session characteristics.

The target variable is **Revenue**, which indicates whether a website session resulted in a purchase.

## Dataset Source

The project uses the Online Shoppers Purchasing Intention Dataset from the UCI Machine Learning Repository.

Source: https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

## Tools and Technologies

| Tool | Application |
|---|---|
| Python | Data analysis and model development |
| Pandas | Data manipulation and preparation |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Analysis and documentation |

## Project Methodology

The project follows a structured analytical workflow:

1. **Data Loading and Inspection:** Importing the dataset and examining its structure, variables and data quality.
2. **Data Cleaning and Preparation:** Investigating missing values, duplicates, data types and other data quality considerations.
3. **Exploratory Data Analysis:** Analysing visitor behaviour, purchasing patterns and relationships between relevant variables.
4. **Feature Preparation:** Selecting relevant predictive variables, encoding categorical features and preparing the data for modelling.
5. **Model Development:** Implementing Logistic Regression as the classification algorithm.
6. **Model Evaluation:** Assessing predictive performance using accuracy, precision, recall, F1-score and the confusion matrix.
7. **Business Interpretation:** Translating model outcomes into business findings and recommendations.

## Project Visualisations

### 1. Page Visits vs. Purchase Outcome

![Page Visits vs Purchase Outcome](images/page-visits-vs-purchase-outcome.png)

### 2. Correlation Between Page Visits and Duration

![Page Visits and Duration Correlation Heatmap](images/page-visits-duration-correlation-heatmap.png)

### 3. Monthly Purchase Conversion Rate

![Monthly Purchase Conversion Rate](images/monthly-purchase-conversion-rate.png)

## Model Performance

The Logistic Regression model produced the following initial evaluation results:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 65.40% |
| Purchase Precision | 27% |
| Purchase Recall | 74% |
 
The model demonstrates an ability to identify a substantial proportion of actual purchasing sessions. However, its relatively low purchase precision indicates that further improvements are necessary to increase the reliability of positive purchase predictions.

*Note: These results represent the current classification threshold and will be reviewed as part of further model optimisation.*

## Key Business Insights

The analysis highlights the importance of understanding customer browsing behaviour when investigating e-commerce purchasing decisions.

Key observations from the predictive model include:

- The model identifies approximately 74% of actual purchasing sessions.
- Purchase predictions have a precision of approximately 27%, indicating room for improvement in identifying genuine purchasing outcomes.
- Model evaluation requires multiple performance metrics, particularly when working with an imbalanced target variable.
- Classification threshold optimisation presents an opportunity to investigate a more suitable balance between purchase precision and recall.

## Business Applications

The analytical outcomes could support:

- Customer engagement and conversion optimisation.
- Identification of potential purchasing opportunities.
- Data-driven marketing and promotional strategies.
- Investigation of browsing patterns associated with purchase outcomes.
- Improved understanding of customer conversion behaviour.

## Limitations and Future Improvements

Although the Logistic Regression model provides a useful starting point for predicting purchasing outcomes, its predictive performance has limitations.

Potential areas for further development include:

- Classification threshold optimisation.
- Feature engineering and selection.
- Exploration of alternative classification algorithms.
- Validation using additional website session data.

## Conclusion

This project demonstrates the application of exploratory data analysis and predictive modelling to an e-commerce business problem.

By examining website visitor behaviour and developing a Logistic Regression model, the project illustrates how historical session data can be used to investigate purchasing patterns and support data-driven business decisions.

The project also highlights the importance of appropriate model evaluation, particularly when dealing with imbalanced classification problems.

**Author:** Oyeniyi Oromidayo Abraham

**Focus Areas:** Business Analytics | Predictive Analytics | Machine Learning | E-commerce Analytics
