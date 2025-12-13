# 🚢 Titanic Survival Classification

This project applies multiple **Machine Learning classification models** to the famous **Titanic Dataset** to predict whether a passenger survived the disaster.

The focus of this project is on **data preprocessing, feature engineering, visualization, dimensionality reduction, and model training** using Python and scikit-learn.

---

## 📌 Dataset Overview

The Titanic dataset contains information about passengers, including:

* Passenger demographics (Age, Sex)
* Ticket and cabin details
* Socio-economic class
* Survival status (target variable)

Target variable:

* **Survived** (0 = No, 1 = Yes)

---

## 🔧 Data Preprocessing & Feature Engineering

The following preprocessing steps were applied:

* Dropped irrelevant or high-cardinality columns:

  * `Name`, `PassengerId`, `Cabin`, `Ticket`, `Embarked`
* Handled missing values:

  * Filled missing **Age** values using the mean
* Converted categorical features:

  * Encoded `Sex` feature (male → 0, female → 1)
* Feature scaling:

  * Applied **StandardScaler** for normalization
* Converted features and target to NumPy arrays for modeling

---

## 📊 Data Visualization & Analysis

Several visualizations were created to better understand the dataset:

* **Survival distribution** using count plots
* **Gender distribution** bar chart
* **Correlation heatmap** to identify feature relationships
* **PCA (Principal Component Analysis)**:

  * Reduced features to 3 dimensions
  * Visualized data in a 3D scatter plot

These visualizations help in understanding class balance, feature importance, and data separability.

---

## 🧠 Machine Learning Models

The following classification models were trained to predict passenger survival:

* **Logistic Regression**
* **K-Nearest Neighbors (KNN)**
* **Decision Tree Classifier**
* **Support Vector Machine (SVM)**

### 🔍 Model Optimization

* **RandomizedSearchCV** was used to tune SVM hyperparameters:

  * `C`
  * `gamma`
  * `kernel`
* Used **5-fold cross-validation**
* Applied **class weighting** to handle class imbalance

---

## 📈 Model Evaluation

Model performance was evaluated using:

* Accuracy score
* **Confusion Matrix** visualization

The confusion matrix was plotted to analyze:

* True Positives
* True Negatives
* False Positives
* False Negatives

---

## 🛠 Tools & Libraries Used

* **Python**
* **pandas** – data manipulation
* **numpy** – numerical computations
* **matplotlib & seaborn** – data visualization
* **scikit-learn** – preprocessing, modeling, evaluation

