1. Business Context & Challenge

In financial services, undetected fraud leads to significant financial losses and regulatory risks. This project addresses the core challenge of real-time transaction monitoring with a focus on credit card fraud. The main obstacle is the extreme class imbalance (less than 0.17% of transactions are fraudulent), forcing the model to distinguish a tiny signal from immense noise.

2. Modeling Goal

The primary objective is to maximize the Recall—catching as much true fraud as possible (minimizing False Negatives)—while establishing an operational threshold to control the volume and cost of False Positives (legitimate transactions incorrectly flagged as fraud).

3. Technical Stack

Model Comparison: Logistic Regression, Random Forest, XGBoost, Isolation Forest (Unsupervised).

Key Metrics: Recall, Precision, ROC-AUC, Confusion Matrix, Business Cost Analysis.

4.Data Source

**Note on Data:** Due to GitHub's file size limits and Kaggle's terms of service, the raw datasets are not hosted in this repository. 
* **Dataset Link:** [Kaggle - WSDM: KKBox's Churn Prediction Challenge](https://www.kaggle.com/c/kkbox-churn-prediction-challenge/data)
* **Manual Access:** Datasets can be downloaded from the link above or provided upon request for academic or recruitment review.


## 🚀 Final Results & Business Impact

The Random Forest model (with class weighting) proved to be the most effective strategy for this highly imbalanced dataset.

### Key Performance Metrics:
- **Recall:** ~75% (Captured 3 out of every 4 fraudulent transactions).
- **False Positive Rate:** Extremely Low (Only 3 false alarms in the entire test set).
- **Operational Efficiency:** With only 3 false positives, the manual review team can focus almost exclusively on high-probability fraud cases.

### Conclusion:
This project demonstrates a "Customer-First" fraud detection approach. By prioritizing precision, we protect the bank from significant losses while ensuring that 99.99% of legitimate customers never experience a declined transaction or a blocked card.
