# Arch-Technologies_California-Housing-Price-Prediction
Month 2, Task 3

This project implements **Task 3: Housing Price Prediction** from the Arch Technologies Machine Learning internship assignment.

The objective is to build a machine learning model that predicts California house prices from housing and geographic features. The project covers data loading, inspection, preprocessing, model training, evaluation, and visualization in a Jupyter Notebook.

---

## **Project Objective**

The goal of this project is to develop a regression model capable of predicting the `median_house_value` of California housing districts.

The workflow includes:

* Loading the California Housing dataset
* Inspecting the dataset structure
* Identifying missing values
* Separating features and target
* Splitting the data into training and testing sets
* Handling missing numeric values
* Encoding categorical variables
* Training a Random Forest regression model
* Evaluating the model using MAE, RMSE, and R²
* Analyzing feature importance
* Visualizing actual vs. predicted house values

---

## **Dataset**

The project uses the California Housing dataset supplied for the Arch Technologies internship task.

### **Target Variable**

`median_house_value`

### **Main Features**

The dataset contains housing and geographic attributes such as:

* `longitude`
* `latitude`
* `housing_median_age`
* `total_rooms`
* `total_bedrooms`
* `population`
* `households`
* `median_income`
* `ocean_proximity`

---

## **Machine Learning Approach**

### **1. Data Preprocessing**

The dataset is divided into:

* **Numerical features**
* **Categorical features**

Numerical missing values are handled using **median imputation**.

The categorical `ocean_proximity` feature is processed using:

* Most-frequent-value imputation
* One-hot encoding

The preprocessing is implemented using Scikit-learn's `ColumnTransformer` and `Pipeline`.

### **2. Train/Test Split**

The dataset is divided using an **80/20 train-test split** with:

```text
random_state = 42
```

### **3. Model**

The project uses:

**Random Forest Regressor**

Configuration includes:

```text
n_estimators = 180
random_state = 42
n_jobs = -1
max_features = 0.8
```

Random Forest was selected because it can capture non-linear relationships and interactions between housing and geographic variables.

---

## **Model Evaluation**

The model is evaluated using three standard regression metrics:

### **Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted house values.

### **Root Mean Squared Error (RMSE)**

Measures prediction error while giving greater weight to larger errors.

### **R² Score**

Measures how much of the variation in the target variable is explained by the model.

The exact results generated from the supplied dataset are reported in the accompanying notebook.

---

## **Visualizations**

The notebook includes:

### **Actual vs. Predicted Values**

A scatter plot comparing the actual median house values with the values predicted by the Random Forest model.

### **Feature Importance**

A visualization showing which transformed input features contributed most strongly to the model's predictions.


---

## **Installation**

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd California-Housing-Price-Prediction
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---
## **Author**

**Affan Abdullah**
**Computer Science**

**Machine Learning Intern**
**Arch Technologies**

---

