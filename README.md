# Advanced Kidney Prediction Classifier

## Overview
This project implements an advanced kidney prediction classifier using various machine learning models to predict kidney health status. The pipeline includes data preprocessing, model training, evaluation, and deployment.

## Table of Contents
- [Project Description](#project-description)
- [Installation](#installation)
- [Data Preprocessing](#data-preprocessing)
- [Model Training](#model-training)
- [Model Evaluation](#model-evaluation)
- [Results](#results)
- [Model Saving](#model-saving)
- [Usage](#usage)
- [License](#license)

## Project Description
The goal of this project is to predict kidney health using machine learning techniques. The dataset is preprocessed, and several models are trained to find the most accurate classifier for kidney prediction.

## Installation
To run this project, you need to have Python installed along with the following libraries:
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `xgboost`

You can install the required libraries using pip:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn xgboost

## Data Preprocessing
1. **Check Missing Values**: The dataset is analyzed for missing values.
2. **Resampling Missing Values**: Missing values are handled using appropriate strategies (e.g., mean, median, or mode imputation).
3. **Label Encoding**: Categorical variables are transformed into numerical format using label encoding.
4. **Correlation Analysis**: A heatmap is generated to visualize correlations between features.

## Model Training
Different machine learning models are trained to predict kidney health:
- **Decision Tree**
- **Random Forest**
- **K-Nearest Neighbors (KNN)**
- **XGBoost**
- **Gradient Boosting**

A grid search is performed to optimize hyperparameters for each model.

## Model Evaluation
1. **Confusion Matrix**: Each model's performance is evaluated using confusion matrices.
2. **ROC Curves**: Receiver Operating Characteristic (ROC) curves are plotted to assess model performance visually.
3. **Performance Bar Chart**: A bar chart is generated using Matplotlib to compare the performance of each model.

## Results
The results of the models are summarized, highlighting the best-performing model based on accuracy, precision, recall, and F1 score.

## Model Saving
The best-performing model is saved using Python's `pickle` library for future deployment.

```python
import pickle

# Save the model
with open('best_model.pkl', 'wb') as model_file:
    pickle.dump(best_model, model_file)


