
# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting the presence of heart disease using Machine Learning algorithms.

The project implements Logistic Regression to classify whether a person is likely to have heart disease based on medical attributes.

It also includes an additional analysis using the Framingham Heart Study dataset to explore the relationship between health factors and the risk of developing Coronary Heart Disease (CHD) over ten years.

The project is developed using Python in Google Colab.

---

## 🎯 Objectives

- Predict the presence of heart disease using Machine Learning.
- Analyze medical attributes associated with heart disease.
- Perform data preprocessing and exploratory data analysis.
- Train and evaluate Logistic Regression models.
- Explore ten-year coronary heart disease risk factors.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Google Colab | Development Environment |
| Pandas | Data Processing |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |

---

## 📂 Datasets

This project uses two datasets:

### 1. Heart Disease Dataset
- Used for heart disease classification.
- Target variable: `target`
- 0 – No Heart Disease
- 1 – Heart Disease

### 2. Framingham Heart Study Dataset
- Used for analyzing ten-year CHD risk.
- Target variable: `TenYearCHD`
- 0 – No CHD within ten years
- 1 – CHD risk within ten years

Note: Dataset files are not included in this repository.

---

## ⚙️ Project Workflow

### Part 1: Heart Disease Prediction

1. Import required Python libraries.
2. Load the heart disease dataset.
3. Perform data exploration.
4. Check missing values.
5. Separate features and target variables.
6. Split data into training and testing sets.
7. Train the Logistic Regression model.
8. Evaluate model accuracy.
9. Implement a predictive system.

### Part 2: Framingham CHD Risk Analysis

1. Load the Framingham dataset.
2. Explore dataset information.
3. Analyze education and health-related attributes.
4. Handle missing values.
5. Perform exploratory data analysis.
6. Separate features and target variables.
7. Apply feature scaling using StandardScaler.
8. Train a Logistic Regression model.
9. Evaluate predictions using a confusion matrix.

---

## 🤖 Machine Learning Algorithm

### Logistic Regression

Logistic Regression is used for binary classification.

The model predicts two possible outcomes:

- 0 – No Heart Disease
- 1 – Heart Disease

The algorithm learns patterns from medical attributes and uses them to classify the input data.

---

## 📊 Model Performance

### Heart Disease Prediction – Logistic Regression

| Evaluation Metric | Accuracy |
|---|---:|
| Training Accuracy | 85.24% |
| Testing Accuracy | 80.49% |

The model was trained using 80% of the dataset and evaluated using the remaining 20%.

The testing accuracy represents the model's performance on unseen test data.

## 📸 Project Output

### Model Output Screenshot

![Heart Disease Prediction Output](https://github.com/shahana12-s/heart-disease-prediction/blob/main/Screenshot%202026-11-28%20191331.png?raw=true)



---

## 💻 Predictive System

The project includes a predictive system that accepts medical attribute values as input and predicts the presence or absence of heart disease.

### Sample Output

```text
Input: Patient Medical Attributes

Prediction: The Person has Heart Disease

OR

Prediction: The Person does not have a Heart Disease
```

The actual prediction depends on the input values supplied to the model.

---

## 📈 Model Evaluation

The project uses the following evaluation techniques:

- Training Accuracy
- Testing Accuracy
- Confusion Matrix

The Framingham analysis also uses a confusion matrix to compare actual and predicted outcomes.

---

## 📁 Project Structure

```text
Heart-Disease-Prediction/
│
├── Copy_of_heart_disease_combined.ipynb
├── README.md
└── Screenshot 2026-11-28 191331.png
```

---
