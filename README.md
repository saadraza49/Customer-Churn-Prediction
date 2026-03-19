# Customer Churn Prediction

## About This Project
This is my final project for the Artificial Intelligence course 
by Hunarmand Punjab. I built a machine learning model that predicts 
whether a customer will leave a telecom service or not.

## Dataset
I used the Telco Customer Churn dataset which has 7043 records 
and 21 features like tenure, monthly charges, contract type etc.

## What I Did
- Loaded and explored the dataset
- Fixed missing values in TotalCharges column
- Encoded categorical columns using get_dummies
- Scaled numerical features using StandardScaler
- Split data into 80% training and 20% testing
- Trained two models: Logistic Regression and KNN
- Compared both models using accuracy, precision, recall and F1-score
- Visualized Confusion Matrix for both models
- Checked model for Overfitting and Underfitting

## Overfitting vs Underfitting
- Training Accuracy: 81%
- Testing Accuracy: 79%
- Difference is only 2% which means model is well balanced
- Model is neither overfitting nor underfitting

## Results
| Model | Accuracy |
|-------|----------|
| Logistic Regression | 79% ✅ |
| KNN | 75% |

Logistic Regression performed better so I went with that as final model.

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook (VS Code)

## Author
Muhammad Saad Raza
Artificial Intelligence - Hunarmand Punjab