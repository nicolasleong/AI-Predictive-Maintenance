# AI Predictive Maintenance

### Machine Failure Prediction Using Machine Learning

## Project Overview

This project explores how machine learning can support predictive maintenance by identifying machines that may be at risk of failure.

Using the AI4I 2020 Predictive Maintenance Dataset, I developed and evaluated classification models to predict machine failures based on operational and sensor-related measurements.

The project also includes an interactive prototype built with Gradio to test machine operating conditions and visualize model predictions.

## Business Problem

Unexpected machine failures can cause production downtime, maintenance costs, and operational disruptions.

The goal of this project is to investigate whether machine operating data can be used to identify potential failures before they occur, helping maintenance teams prioritize inspections.

## Dataset

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Number of records:** 10,000
- **Failure cases:** 339
- **Failure rate:** 3.39%

The dataset contains operational variables such as:

- Air temperature
- Process temperature
- Rotational speed
- Torque
- Tool wear
- Machine type

It also includes machine failure labels and failure-mode indicators.

**Important:** The dataset is synthetic and designed for research and educational purposes. Results should not be interpreted as evidence of industrial deployment performance.

## Methodology

The project followed these main steps:

1. Data exploration and understanding.
2. Data preprocessing and feature preparation.
3. Training and comparison of classification models.
4. Evaluation using classification metrics.
5. Decision-threshold optimization.
6. Model interpretability using SHAP.
7. Interactive prediction prototype using Gradio.
8. Model export and validation using Joblib.

## Models Evaluated

The following algorithms were compared:

- Logistic Regression
- Random Forest
- XGBoost

XGBoost was further evaluated with an adjusted classification threshold to prioritize the detection of potential failures.

## Model Evaluation

Two XGBoost decision configurations were analyzed:

| Metric | Original threshold | Optimized threshold |
|---|---:|---:|
| Precision | 70.83% | ~33% |
| Recall | 75.00% | 89.71% |
| F1-score | 72.86% | ~49% |

The optimized threshold increased recall, allowing the model to identify a larger proportion of failure cases, at the cost of generating more false positives.

The choice between configurations depends on the maintenance strategy and the relative cost of missed failures versus unnecessary inspections.

## Model Interpretability

SHAP was used to investigate how input features contribute to model predictions.

The most influential features in the trained model included:

- Torque
- Rotational speed
- Tool wear
- Air temperature
- Process temperature

Feature importance indicates how the model uses these variables; it does not establish causal relationships.

## Interactive Application

A Gradio prototype was developed to allow users to:

- Enter machine operating conditions.
- Generate a failure-risk prediction.
- View the model's estimated probability.
- Receive an alert based on the selected decision threshold.

## Model Export and Validation

The trained model was exported using Joblib, together with its optimized decision threshold and feature names.

The exported artifact was reloaded and tested. Its predicted probabilities matched those of the original model, confirming successful serialization and loading.

## Limitations

- The dataset is synthetic and may not represent real industrial environments.
- The model has not been validated using real production data.
- False positives may lead to unnecessary maintenance inspections.
- Predicted probabilities are model estimates, not guarantees of machine failure.
- The prototype is an educational proof of concept, not a certified industrial monitoring system.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SHAP
- Gradio
- Joblib
- Google Colab

## Project Status

The model training, evaluation, threshold optimization, and export validation stages have been completed.

Repository organization and final documentation are in progress.

## Author

Machine Learning Portfolio Project

**Focus:** Predictive Maintenance | Machine Learning | Model Interpretability
