# machine-learning-model-accuracy
predict

# Iris Species Classification Using Random Forest

This project implements a Machine Learning pipeline to train and evaluate a Random Forest Classifier on the classic Iris dataset. The script loads pre-split training and testing data from Excel files to calculate classification accuracy.

## Features
* **Automated Data Splitting:** Separates features from target species labels dynamically using pandas indexing.
* **Robust Classifier:** Utilizes an ensemble method (Random Forest) for stable, high-accuracy predictions.
* **Performance Evaluation:** Measures model success directly using the scikit-learn accuracy score metric.

## Quick Start
1. Install dependencies: `pip install pandas scikit-learn openpyxl`
2. Update the Excel file paths in the script.
3. Run the code: `python main.py`
