# Predicting Hospital Admissions using Machine Learning

**Published at: International Conference on Advances in Civil Engineering (ICACE) 2020**

This repository contains the data, code, and presentation for the research project, "Predicting Hospital Admissions in Dhaka due to Chest Diseases using Multiple Linear Regression and Feed Forward Neural Network."

## Project Objective

The goal of this research was to develop and evaluate machine learning models to predict daily hospital admissions for chest diseases in Dhaka, using air quality and meteorological data as predictors. This work aims to provide a tool for public health officials to anticipate high-admission periods and allocate resources more effectively.

## Key Accomplishments

*   **Developed and compared two predictive models:** a Multiple Linear Regression (MLR) model using Scikit-learn and a Multi-layer Perceptron (MLP) Artificial Neural Network using PyTorch.
*   **Identified the MLP trained with MSE-loss as the optimal model**, demonstrating superior predictive performance over traditional linear models for this complex, non-linear problem.
*   **Engineered a complete data pipeline**, including missing value imputation, data scaling (Z-score normalization), and feature preparation for time-series data.
*   **Authored and published the findings** in the official proceedings of the ICACE 2020 conference.

## Methodology

The project followed a structured data science workflow, from data collection and cleaning to model training and evaluation.

![Methodology Flowchart](images/methodology.png)

**1. Data Collection:**
*   **Hospital Admissions:** Daily indoor patient data from the National Institute of Diseases of the Chest and Hospital (NIDCH), Dhaka.
*   **Air Quality:** SO₂, NO₂, PM₂.₅, etc., from 3 CAMS stations managed by the Department of Environment.
*   **Meteorological Data:** Rainfall, temperature, humidity, etc., from the Bangladesh Meteorological Department.
*   **Time Period:** January 2013 – December 2018.

**2. Data Preprocessing:**
*   **Missing Value Imputation:** Handled significant missing data in sensor readings using a chronological averaging technique.
*   **Data Scaling:** Applied Z-score normalization to all features to prepare the data for the neural network.

**3. Modeling:**
*   **Baseline Model:** A Multiple Linear Regression (MLR) model was established as a performance baseline.
*   **Advanced Model:** A Multi-layer Perceptron (MLP) Artificial Neural Network with 6 hidden layers was designed and implemented in PyTorch.

![ANN Architecture](images/ann_architecture.png)

## Results

The MLP model consistently outperformed the MLR model in predicting hospital admissions. The MLP trained with MSE-loss on data from the CAMS-3 station was identified as the optimum model, achieving the lowest Root Mean Squared Error (RMSE).

![Results Table](images/result_summary.png)

The model was effective at identifying weekly trends, though it faced challenges with unpredictable surge events following holidays.

![Prediction Graph](images/study_findings.png)

## Technologies Used

*   **Language:** Python
*   **Libraries:** PyTorch, Scikit-learn, Pandas, NumPy
*   **Tools:** Jupyter Notebook

## How to Run

1.  Clone this repository.
2.  The datasets are located in the `/data` folder.
3.  The Jupyter Notebooks in the `/notebooks` folder contain all steps for data processing, analysis, and model training. It is recommended to run them in the numbered order.