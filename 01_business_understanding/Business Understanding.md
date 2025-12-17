1. Business Context & Challenge

In financial services, undetected fraud leads to significant financial losses and regulatory risks. This project addresses the core challenge of real-time transaction monitoring with a focus on credit card fraud. The main obstacle is the extreme class imbalance (less than 0.17% of transactions are fraudulent), forcing the model to distinguish a tiny signal from immense noise.

2. Modeling Goal

The primary objective is to maximize the Recall—catching as much true fraud as possible (minimizing False Negatives)—while establishing an operational threshold to control the volume and cost of False Positives (legitimate transactions incorrectly flagged as fraud).

3. Technical Stack

Model Comparison: Logistic Regression, Random Forest, XGBoost, Isolation Forest (Unsupervised).

Key Metrics: Recall, Precision, ROC-AUC, Confusion Matrix, Business Cost Analysis.