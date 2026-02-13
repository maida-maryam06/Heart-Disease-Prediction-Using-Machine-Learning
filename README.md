# Heart Disease Prediction Using Logistic Regression

## Task Objective
The objective of this project is to build a binary classification model that predicts whether a patient has heart disease or not based on medical attributes.

The original dataset contained multiple disease severity levels (0–4). Since the task required binary classification, the target variable was converted into:
- **0 → No Heart Disease**
- **1 → Presence of Heart Disease**

The goal is to assist in early detection of heart disease using machine learning techniques.

---

## Dataset Used

The dataset used in this project is the **Heart Disease UCI dataset**.

### Dataset Overview:
- 920 records
- 16 original features
- Contains both numerical and categorical variables

### Important Features:
- Age  
- Sex  
- Chest pain type (cp)  
- Resting blood pressure (trestbps)  
- Cholesterol (chol)  
- Maximum heart rate (thalach)  
- Exercise induced angina (exang)  
- ST depression (oldpeak)  
- Thalassemia (thal)  

---

## Data Preprocessing Steps

1. Checked dataset shape and information.
2. Removed missing values using `dropna()`.
3. Converted multi-class target (`num`) into binary `target`.
4. Dropped unnecessary columns such as `id` and `dataset`.
5. Applied one-hot encoding to categorical variables.
6. Split the dataset into training (80%) and testing (20%) sets using stratification.
7. Applied feature scaling using **StandardScaler**.

---

## Model Applied

### Logistic Regression

Logistic Regression was used because:
- It is suitable for binary classification.
- It performs well on structured/tabular data.
- It provides interpretable results.

The model was trained on scaled training data and evaluated on unseen test data.

---

## Model Evaluation

The model was evaluated using:

- **Accuracy Score**
- **Confusion Matrix**
- **ROC Curve**
- **ROC-AUC Score**

### Key Observations:

- The model achieved strong accuracy on the test dataset.
- The confusion matrix showed good classification performance.
- The ROC curve indicated strong discriminative ability.
- Feature scaling improved overall model performance.

---

## Exploratory Data Analysis (EDA)

The following visualizations were performed:

- Target class distribution plot
- Correlation heatmap
- Age distribution histogram

These helped in understanding:
- Class balance
- Feature relationships
- Data patterns

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## Conclusion

This project demonstrates how machine learning can be used to predict heart disease using medical attributes. After proper preprocessing and feature scaling, Logistic Regression provided reliable and interpretable results.

The model shows strong predictive capability and can be further improved using advanced algorithms such as Random Forest or Gradient Boosting.
