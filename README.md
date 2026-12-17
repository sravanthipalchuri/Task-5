# Task 5: Decision Trees and Random Forests

## Project Overview

This project focuses on implementing and comparing two tree-based machine learning algorithms: Decision Tree and Random Forest.

The Heart Disease dataset is used to predict whether a patient has heart disease based on medical attributes.

## Objective

- Build a Decision Tree Classifier.
- Visualize the Decision Tree.
- Analyze overfitting and control tree depth.
- Build a Random Forest Classifier.
- Compare model performance.
- Identify important features.
- Evaluate models using cross-validation.

## Dataset Description

**Dataset:** Heart Disease Dataset

**Total Features:** 13

**Target Variable:** target

- 0 – No Heart Disease
- 1 – Heart Disease

### Features

1. Age
2. Sex
3. Chest Pain Type (cp)
4. Resting Blood Pressure (trestbps)
5. Cholesterol (chol)
6. Fasting Blood Sugar (fbs)
7. Resting ECG (restecg)
8. Maximum Heart Rate (thalach)
9. Exercise-Induced Angina (exang)
10. Oldpeak
11. Slope
12. Number of Major Vessels (ca)
13. Thalassemia (thal)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Import required libraries.
2. Load the Heart Disease dataset.
3. Perform data inspection.
4. Check and remove duplicate records.
5. Perform Exploratory Data Analysis (EDA).
6. Separate independent and dependent variables.
7. Split the dataset into training and testing sets.
8. Build and visualize a Decision Tree Classifier.
9. Analyze overfitting using max_depth.
10. Build a Random Forest Classifier.
11. Compare model accuracy.
12. Analyze feature importance.
13. Perform 5-Fold Cross-Validation.

## Model Performance

| Model | Test Accuracy |
|---|---:|
| Decision Tree | 80.33% |
| Random Forest | 77.05% |

## Conclusion

In this project, Decision Tree and Random Forest algorithms were implemented for heart disease classification.

The Decision Tree achieved 80.33% test accuracy, while Random Forest achieved 77.05% test accuracy on the selected train-test split.

Overfitting was analyzed by controlling tree depth. Feature importance was examined, and cross-validation was used to evaluate model performance across different data splits.

## How to Run the Project

1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Load the dataset.
5. Execute all notebook cells sequentially.

## Installation

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Repository Structure

```text
Task-5-Decision-Trees-Random-Forests/
│
├── Task_5_Decision_Trees_Random_Forests.ipynb
├── heart.csv
└── README.md
```

## Learning Outcomes

- Understanding Decision Trees.
- Understanding Random Forests and ensemble learning.
- Analyzing overfitting.
- Understanding feature importance.
- Evaluating classification models using cross-validation.
