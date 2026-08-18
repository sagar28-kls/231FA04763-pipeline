# Titanic Survival Prediction Using Machine Learning Pipeline

## 1. Project Title

**Titanic Survival Prediction Using Scikit-Learn Machine Learning Pipeline**

---

# 2. Project Overview

This project demonstrates how to build a complete Machine Learning Pipeline using the Titanic passenger dataset. The objective is to predict whether a passenger survived or not based on personal and travel-related information.

The project uses preprocessing techniques such as handling missing values, encoding categorical features, and scaling numerical features. These preprocessing steps are combined with a Logistic Regression model using Scikit-Learn's Pipeline and ColumnTransformer.

The entire workflow is automated through a pipeline, ensuring that the same preprocessing steps are applied during both training and prediction.

---

# 3. Problem Statement

Many real-world datasets contain:

* Missing values
* Categorical variables
* Numerical variables with different scales

Manually preprocessing data can lead to:

* Human errors
* Inconsistent predictions
* Repeated coding effort

The goal of this project is to create an automated Machine Learning Pipeline that performs preprocessing and prediction in a single workflow.

---

# 4. Objective

The objectives of this project are:

* Predict passenger survival status.
* Handle missing values automatically.
* Encode categorical variables.
* Scale numerical variables.
* Train a classification model.
* Automate the complete workflow using a Pipeline.
* Save and reuse the trained model.

---

# 5. Dataset Description

Dataset Name:

**Titanic Passenger Dataset**

Number of Records:

**1000 Samples**

Number of Features:

**7 Input Features + 1 Target Variable**

---

## Dataset Columns

| Column   | Description                |
| -------- | -------------------------- |
| Pclass   | Passenger Class            |
| Sex      | Gender of Passenger        |
| Age      | Passenger Age              |
| SibSp    | Number of Siblings/Spouses |
| Parch    | Number of Parents/Children |
| Fare     | Ticket Fare                |
| Embarked | Port of Embarkation        |
| Survived | Target Variable            |

---

## Target Variable

| Value | Meaning         |
| ----- | --------------- |
| 0     | Did Not Survive |
| 1     | Survived        |

---

# 6. Technologies Used

## Programming Language

* Python

## Development Environment

* Google Colab
* Jupyter Notebook

## Libraries Used

### Data Processing

* Pandas
* NumPy

### Machine Learning

* Scikit-Learn

### Model Saving

* Joblib

---

# 7. Machine Learning Pipeline Architecture

```text
Raw Titanic Data
        ↓
Missing Value Handling
        ↓
Encoding
        ↓
Scaling
        ↓
Logistic Regression
        ↓
Prediction
```

---

# 8. Data Preprocessing

The dataset contains both numerical and categorical features.

Therefore, different preprocessing techniques are required.

---

## Numerical Features

* Age
* SibSp
* Parch
* Fare

### Numerical Processing Steps

```text
Numerical Data
      ↓
Fill Missing Values
      ↓
Standard Scaling
```

Technique Used:

* SimpleImputer(strategy='median')
* StandardScaler()

---

## Categorical Features

* Pclass
* Sex
* Embarked

### Categorical Processing Steps

```text
Categorical Data
        ↓
Fill Missing Values
        ↓
One-Hot Encoding
```

Technique Used:

* SimpleImputer(strategy='most_frequent')
* OneHotEncoder()

---

# 9. ColumnTransformer

ColumnTransformer allows different preprocessing methods to be applied to different feature groups.

```text
                Numerical Features
                       ↓
Input Data → Clean + Scale
                       ↓
                Categorical Features
                       ↓
                 Clean + Encode
                       ↓
                 Combined Data
```

Benefits:

* Organized preprocessing
* Handles mixed data types
* Easy integration with Pipeline

---

# 10. Model Used

## Logistic Regression

Logistic Regression is a supervised Machine Learning classification algorithm used to predict binary outcomes.

In this project:

```text
0 → Did Not Survive

1 → Survived
```

Reasons for choosing Logistic Regression:

* Simple implementation
* Fast training
* Good baseline classifier
* Works well for binary classification

---

# 11. Train-Test Split

The dataset is divided into:

| Dataset       | Percentage |
| ------------- | ---------- |
| Training Data | 80%        |
| Testing Data  | 20%        |

Implementation:

```python
train_test_split(
    test_size=0.20,
    random_state=42,
    stratify=y
)
```

Purpose:

* Train the model on training data.
* Evaluate performance on unseen data.

---

# 12. Pipeline Implementation

The project uses Scikit-Learn Pipeline.

Pipeline Steps:

```python
Pipeline(
[
 ("preprocessing", preprocessor),
 ("model", LogisticRegression())
]
)
```

Advantages:

* Automation
* Reusability
* Consistency
* Reduced coding errors
* Better deployment

---

# 13. Model Training

The complete model is trained using:

```python
model_pipeline.fit(
    X_train,
    y_train
)
```

Pipeline automatically performs:

```text
Preprocessing
+
Model Training
```

No manual preprocessing is required.

---

# 14. Model Prediction

Predictions are generated using:

```python
model_pipeline.predict(
    X_test
)
```

Pipeline automatically applies:

* Missing value handling
* Encoding
* Scaling
* Prediction

---

# 15. Performance Evaluation

The following metrics are used:

## Accuracy

Formula:

```text
Accuracy =
Correct Predictions
-------------------
Total Predictions
```

Scikit-Learn Function:

```python
accuracy_score()
```

---

## Confusion Matrix

Used to evaluate:

* True Positives
* True Negatives
* False Positives
* False Negatives

Function:

```python
confusion_matrix()
```

---

## Classification Report

Provides:

* Precision
* Recall
* F1-Score
* Support

Function:

```python
classification_report()
```

---

# 16. Model Saving

The trained model pipeline is saved using Joblib.

```python
joblib.dump(
    model_pipeline,
    "titanic_pipeline.pkl"
)
```

Benefits:

* No retraining required
* Faster deployment
* Reusable model

---

# 17. Model Loading

Saved model can be loaded using:

```python
joblib.load(
    "titanic_pipeline.pkl"
)
```

This restores:

* Preprocessing steps
* Trained model
* Pipeline configuration

---

# 18. New Passenger Prediction

Example:

```python
new_passenger = {
    "Pclass": 3,
    "Sex": "male",
    "Age": 25,
    "SibSp": 0,
    "Parch": 0,
    "Fare": 8.5,
    "Embarked": "S"
}
```

Prediction Output:

```text
0 → Did Not Survive

1 → Survived
```

---

# 19. Advantages of Machine Learning Pipelines

* Automation of workflow
* Reduced human errors
* Better reproducibility
* Consistent preprocessing
* Easy deployment
* Reusable code
* Faster experimentation
* Improved maintainability

---

# 20. Applications

This pipeline approach can be applied to:

* Student Placement Prediction
* Employee Attrition Prediction
* Loan Approval Prediction
* Medical Risk Prediction
* House Price Prediction
* Customer Churn Prediction
* Fraud Detection

---

# 21. Future Enhancements

Possible improvements include:

* Random Forest Classifier
* XGBoost Classifier
* Hyperparameter Tuning
* Cross Validation
* Feature Selection
* MLflow Integration
* Model Deployment using Flask
* Deployment using Streamlit

---

# 22. Expected Output

The system predicts whether a passenger survives based on the provided passenger information.

Output:

```text
Passenger Details
        ↓
Pipeline
        ↓
Survival Prediction
```

---

# 23. Conclusion

This project successfully demonstrates the implementation of a complete Machine Learning Pipeline using Scikit-Learn. The pipeline integrates preprocessing and classification into a single workflow, ensuring consistency and reducing manual effort. Logistic Regression is used as the prediction model, while ColumnTransformer and Pipeline automate preprocessing tasks such as handling missing values, encoding categorical features, and scaling numerical features.

The project serves as an excellent introduction to production-ready Machine Learning workflows and provides a strong foundation for more advanced MLOps tools such as MLflow and model deployment frameworks.
