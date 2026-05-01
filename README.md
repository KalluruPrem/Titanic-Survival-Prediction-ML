# Titanic-Survival-Prediction-ML
Machine learning project predicting passenger survival on Titanic using classification models, with data preprocessing and performance evaluation.

# Titanic Survival Prediction using Machine Learning

## What is this project?

This project predicts whether a passenger survived the Titanic disaster using machine learning.

It uses passenger details like age, gender, and class to make predictions.

## Dataset

The dataset contains information about passengers, such as:

* **Pclass** → Ticket class (1st, 2nd, 3rd)
* **Sex** → Male or Female
* **Age** → Age of the passenger
* **SibSp** → Number of siblings/spouses aboard
* **Parch** → Number of parents/children aboard
* **Survived** → Target (0 = No, 1 = Yes)

## What was done in this project?

Step-by-step:

1. Loaded the dataset
2. Explored the data using basic visualization
3. Handled missing values (Age filled with mean)
4. Removed unnecessary columns (Cabin, Name, etc.)
5. Converted categorical data (Sex → numeric)
6. Split data into training and testing sets
7. Trained multiple classification models
8. Compared model performance

## Models Used

* Logistic Regression
* Support Vector Machine (SVM)
* Random Forest Classifier

## How models were evaluated

The models were evaluated using:

* **Accuracy Score** → Overall correctness
* **Confusion Matrix** → Correct vs incorrect predictions
* **Classification Report** → Precision, Recall, F1-score

## Result

The best model is selected based on accuracy and overall performance.

## Visualizations

This project includes:

* Survival distribution plot
* Correlation heatmap
* Confusion matrix
* Model comparison chart

These help understand both the data and model performance.

## Cross Validation

Cross-validation was used to check if the model performs consistently across different data splits.

This helps ensure the model is reliable.

## Author
Kalluru Prem
