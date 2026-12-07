# Climate Risk Mortality Prediction

## 1. Project Introduction

Climate change is increasingly recognised as a major global challenge, with its effects extending beyond environmental changes to public health and human wellbeing.

This project explores climate-related mortality data to identify patterns and develop a machine learning model capable of predicting whether a recorded death is classified as climate-sensitive.

The project investigates the relationship between climatic conditions, demographic characteristics, geographical factors, and mortality outcomes using Python and machine learning techniques.

## 2. Project Objectives

- Explore and understand climate-related mortality data.
- Identify demographic, temporal, climatic, and geographical patterns.
- Perform feature engineering and data preprocessing.
- Train and evaluate different classification algorithms.
- Compare model performance and select a suitable predictive model.
- Generate predictions on an unseen test dataset.

## 3. Dataset Description

The project uses two datasets:

- **Training dataset:** Contains demographic, climatic, temporal, and geographical information, alongside the target variable `is_climate_sensitive`.
- **Test dataset:** Contains corresponding input features without the target variable.

The target variable identifies whether a recorded death is classified as climate-sensitive.

*Note: The datasets are not included in this repository where redistribution is not permitted.*

## 4. Project Workflow

1. Exploratory Data Analysis (EDA)
2. Feature Engineering
3. Data Preprocessing
4. Model Training
5. Model Evaluation and Comparison
6. Final Model Selection
7. Prediction on the Test Dataset

## 5. Machine Learning Models

The following classification algorithms were evaluated:

- Logistic Regression
- Random Forest
- Decision Tree
- Gradient Boosting

## 6. Model Performance

The following results were obtained on the validation dataset:

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 76% | 0.8252 |
| Random Forest | 73% | 0.8048 |
| Decision Tree | 68% | 0.6498 |
| Gradient Boosting | 75% | 0.8305 |

Logistic Regression was selected as the final model based on its overall validation performance and its ability to identify climate-sensitive cases, with approximately 90% recall for the positive class.

## 7. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## 8. Repository Structure

```text
Climate-Risk-Mortality-Prediction/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_Exploratory_Data_Analysis.ipynb
│   ├── 02_Feature_Engineering.ipynb
│   └── 03_Model_Training_and_Evaluation.ipynb
├── src/
│   └── preprocessing.py
└── outputs/
    └── climate_risk_predictions.csv
```

## 9. Conclusion

This project demonstrates the application of exploratory data analysis and machine learning techniques to investigate patterns associated with climate-sensitive mortality.

The findings highlight the potential of data-driven approaches in studying the relationship between climate conditions and public health.

The model's predictions represent patterns learned from the available dataset and should not be interpreted as proof of direct causation.