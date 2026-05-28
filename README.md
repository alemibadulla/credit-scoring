# credit-scoring
ML model to predict borrower default probability from credit history and financial indicators. Evaluated by ROC AUC. Stack: Python, Pandas, Scikit-learn.
📊 About
Machine learning model to predict the probability of borrower default based on credit payment history and financial indicators.
🎯 Goal
Assess customer credit risk and output both a predicted class and a default probability score.
📁 Data

Banking dataset in Parquet format
Features: credit limits, delinquencies (5/30/60/90+ days), credit utilisation, monthly payment statuses

🛠️ Stack
Python Pandas NumPy Scikit-learn (RandomForestClassifier, StandardScaler) ROC AUC
🔍 What was done

Loaded and processed data from Parquet format
Feature scaling and train/validation split
Random Forest training, evaluation via classification report and ROC AUC Score
Test dataset scoring with predicted class and default probability exported to CSV

📌 Results

Model outputs default probability scores evaluated by ROC AUC
Credit scoring is one of the most in-demand ML applications in banking and fintech
