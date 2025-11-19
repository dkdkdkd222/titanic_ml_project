# Titanic Machine Learning Project

Predict survival on the Titanic using Python and scikit-learn. This project is a beginner-friendly demonstration of data preprocessing, model training, evaluation, and visualization in a supervised learning setting.

## Project Overview

The goal of this project is to predict whether a passenger survived the Titanic disaster based on a set of features such as age, sex, class, fare, and family relations.

### Features Used

- `Age` — passenger's age
- `Fare` — ticket fare
- `SibSp` — number of siblings/spouses aboard
- `Parch` — number of parents/children aboard
- `Pclass` — passenger class (1 = 1st, 2 = 2nd, 3 = 3rd)
- `Sex` — passenger sex (converted to numeric)

Optional feature engineering included creating age categories: `Child`, `Adult`, `Senior`.

## Data Preprocessing

- Fill missing values for `Age`, `Fare`, and `Embarked`
- Convert categorical features (`Sex`) to numeric values
- Train/validation split for model evaluation

## Models Implemented

- Logistic Regression
- (Optional) Random Forest Classifier

## Evaluation Metrics

- **Accuracy**: Overall correctness of the model
- **Confusion Matrix**: True/False positives and negatives
- **Precision, Recall, F1-score**: Class-specific performance
- **ROC AUC Score**: Ability to distinguish between classes

## Visualizations

- Distribution of survival by sex, class, and age
- ROC curve for model evaluation

## Usage

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/titanic_ml_project.git

pip install pandas numpy scikit-learn matplotlib

jupyter notebook titanic_project.ipynb
