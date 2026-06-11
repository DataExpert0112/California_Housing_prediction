# California Housing Price Prediction

## Project Overview

This project develops and evaluates machine learning regression models to predict housing prices using the California Housing Dataset from Scikit-Learn. The objective is to understand the complete regression workflow, from data exploration and preprocessing to model evaluation and comparison.

The project implements and compares three regression algorithms:

* Linear Regression
* Ridge Regression
* Lasso Regression

Additionally, cross-validation is performed to assess model generalization and reliability.

---

## Dataset

The California Housing Dataset contains demographic and housing information collected from California districts.

### Features

| Feature    | Description                  |
| ---------- | ---------------------------- |
| MedInc     | Median income in block group |
| HouseAge   | Median house age             |
| AveRooms   | Average number of rooms      |
| AveBedrms  | Average number of bedrooms   |
| Population | Block group population       |
| AveOccup   | Average household occupancy  |
| Latitude   | Latitude coordinate          |
| Longitude  | Longitude coordinate         |

### Target Variable

**Price** – Median house value in California districts.

---

## Project Workflow

### 1. Data Loading

* Imported the California Housing Dataset from Scikit-Learn
* Converted data into a Pandas DataFrame for analysis

### 2. Exploratory Data Analysis (EDA)

* Dataset inspection
* Data shape analysis
* Statistical summary generation
* Missing value detection
* Correlation analysis

### 3. Feature Understanding

A correlation matrix was used to identify relationships between features and housing prices.

Key observation:

* Median Income (MedInc) showed the strongest positive correlation with housing prices.

### 4. Data Splitting

The dataset was divided into:

* 80% Training Data
* 20% Testing Data

using `train_test_split()`.

### 5. Model Development

Three regression models were trained:

#### Linear Regression

Served as the baseline model.

#### Ridge Regression

Applied L2 regularization to reduce overfitting and improve model stability.

#### Lasso Regression

Applied L1 regularization and feature selection capabilities.

### 6. Model Evaluation

The models were evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R-squared (R²)

### 7. Cross Validation

5-Fold Cross Validation was performed to assess model robustness and generalization performance.

---

## Results

| Model             | MAE    | RMSE   | R²     |
| ----------------- | ------ | ------ | ------ |
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |
| Ridge Regression  | 0.5332 | 0.7455 | 0.5759 |
| Lasso Regression  | 0.5363 | 0.7379 | 0.5845 |

### Best Performing Model

Based on the evaluation metrics, **Lasso Regression** achieved the highest R² score and the lowest RMSE, indicating slightly better predictive performance on the testing dataset.

---

## Cross Validation Results

5-Fold Cross Validation (R² Scores):

```python
[0.5487, 0.4682, 0.5508, 0.5370, 0.6605]
```

Average Cross-Validation Score:

```python
0.5530
```

This indicates that the model generalizes reasonably well across different subsets of the data.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Key Learning Outcomes

Through this project, the following machine learning concepts were applied:

* Regression Analysis
* Feature Engineering Fundamentals
* Data Exploration and Visualization
* Model Evaluation Metrics
* Cross Validation
* Overfitting Prevention
* Ridge Regularization
* Lasso Regularization
* Model Comparison Techniques

---

## Future Improvements

Potential enhancements include:

* Hyperparameter tuning using GridSearchCV
* Feature scaling and preprocessing pipelines
* Elastic Net Regression
* Decision Tree Regression
* Random Forest Regression
* Gradient Boosting Models (XGBoost)

---

## Author

Stephen

Aspiring AI Engineer focused on Machine Learning, AI Systems Development, Data Science, and Applied Artificial Intelligence.
