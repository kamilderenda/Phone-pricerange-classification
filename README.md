This project aims to build a machine learning pipeline for classifying mobile phones into price ranges based on their technical specifications.
The workflow integrates Azure Storage, MLflow, and scikit-learn/XGBoost to ensure scalability, experiment tracking, and reproducibility.
The main goal of this project is to develop a robust classification model that predicts a phone’s price range based on its features such as battery power, RAM, screen size, etc.

The pipeline includes:

1. Data ingestion from Azure Storage.

2. Preprocessing and feature engineering (handling both categorical and numerical data).

3. Model selection and hyperparameter tuning using GridSearchCV.

4. Experiment tracking and model versioning via MLflow.

Future extension: real-time data simulation and Power BI dashboard integration.
