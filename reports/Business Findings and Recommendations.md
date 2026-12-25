# Business Findings and Recommendations

## 1. Executive Summary

This project applies exploratory data analysis and Logistic Regression to the Online Shoppers Purchasing Intention dataset to investigate customer browsing behaviour and predict whether an e-commerce website session will result in a purchase.

The model achieved an accuracy of **65.40%**, a purchase recall of approximately **73.60%**, and a purchase precision of approximately **27%**.

These results indicate that the model can identify a substantial proportion of actual purchasing sessions. However, its relatively low purchase precision means that many sessions predicted as purchases do not ultimately result in a transaction.

The findings provide a starting point for understanding customer conversion behaviour and exploring how predictive analytics can support e-commerce decision-making.

## 2. Key Model Findings

### Purchase Identification

The model achieved approximately **73.60% recall** for purchasing sessions.

This means it successfully identified a substantial proportion of sessions that resulted in purchases. From a business perspective, this could help identify potential purchasing opportunities that might otherwise be overlooked.

### Purchase Prediction Reliability

The model recorded approximately **27% precision** for the purchase class.

This indicates that only a relatively small proportion of sessions classified as potential purchases actually resulted in transactions.

Consequently, predictions should not be treated as confirmed purchasing intentions. Further refinement is necessary before using the model for targeted business interventions.

### Overall Classification Performance

The model achieved **65.40% accuracy**.

Accuracy alone does not provide a complete assessment of performance, particularly when purchasing and non-purchasing sessions are unevenly represented in the dataset.

Precision, recall, F1-score and the confusion matrix therefore provide additional information for evaluating the model.

## 3. Business Implications

The findings suggest several potential applications for e-commerce businesses:

- **Customer engagement:** Predictive scores could help identify sessions that may benefit from additional engagement.
- **Conversion optimisation:** Browsing behaviour can be investigated to understand factors associated with successful purchases.
- **Marketing strategies:** Customer behaviour patterns could inform the design of more relevant promotional campaigns.
- **Customer journey analysis:** Businesses can investigate browsing activities and session characteristics associated with purchasing decisions.
- **Decision support:** Predictive analytics can complement existing customer engagement and conversion analysis processes.

These applications should be treated as opportunities for further investigation rather than proven business outcomes from the current model.

## 4. Recommendations

### 4.1 Classification Threshold Optimisation

The current model uses a classification threshold that may not provide the most suitable balance between purchase precision and recall.

Testing alternative thresholds could help determine a more appropriate balance, depending on the business objective and the cost of false-positive and false-negative predictions.

### 4.2 Feature Engineering and Selection

Further investigation into existing variables and potential feature combinations may improve the model's ability to distinguish purchasing sessions from non-purchasing sessions.

### 4.3 Alternative Classification Algorithms

Other classification algorithms should be explored and evaluated against the Logistic Regression baseline.

This would help establish whether alternative approaches can improve predictive performance.

### 4.4 Model Validation

The model should be evaluated using appropriate validation techniques and, where possible, additional website session data to assess how well its predictions generalise to unseen observations.

## 5. Limitations

The current analysis has some limitations:

- Purchase precision remains relatively low.
- The model's predictions are based on historical session data and may not fully capture changes in customer behaviour.
- The model has not yet undergone threshold optimisation.
- The current analysis does not establish that the identified browsing patterns cause purchasing decisions.
- Further validation is required before deploying the model in a live business environment.

## 6. Conclusion

The project demonstrates how historical e-commerce session data can be used to investigate customer behaviour and develop a predictive classification model.

Although the Logistic Regression model identifies a substantial proportion of actual purchasing sessions, its relatively low purchase precision highlights the need for further optimisation.

The analysis provides a foundation for continued work in predictive analytics, customer conversion analysis and data-driven e-commerce decision-making.

**Project Focus Areas:** Business Analytics | Predictive Analytics | Machine Learning | E-commerce Analytics

**Author:** Oyeniyi Abraham Oromidayo
