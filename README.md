# 🩺 Diabetes Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

Diabetes is one of the fastest-growing chronic diseases worldwide, making early prediction an important step toward better healthcare. This project uses Machine Learning techniques to predict whether a patient is likely to have diabetes based on demographic, lifestyle, and clinical health data.

The project demonstrates a complete machine learning workflow—from data preprocessing and exploratory data analysis (EDA) to model training, evaluation, and feature importance analysis.

---

## 🎯 Objective

The goal of this project is to build an accurate machine learning model that can predict diabetes and compare the performance of multiple classification algorithms to identify the best-performing model.

---

## 📂 Dataset Information

The dataset contains approximately **100,000 synthetic records** with demographic, lifestyle, and medical information.

### Features include:

- Age
- Gender
- Ethnicity
- BMI
- Blood Pressure
- Cholesterol Levels
- HbA1c
- Glucose Levels
- Physical Activity
- Smoking Status
- Family History
- Lifestyle Factors

**Target Variable**

- **0** → No Diabetes
- **1** → Diabetes

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Data Cleaning
- Missing Value Checking
- Duplicate Record Checking
- Target Variable Analysis
- Distribution Plots
- Correlation Analysis
- Feature Encoding

---

# 📸 Project Visualizations

## Diabetes Distribution

![Diabetes Distribution](images/Diabetes_distribution_plot.png)

---

## Correlation Heatmap

![Correlation Heatmap](images/Correlation_heatmap.png)

---

## Feature Importance

![Feature Importance](images/Feature_importance.png)

---

## Confusion Matrix

![Confusion Matrix](images/Confusion_matrix.png)

---

## 🤖 Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier

---

## 📈 Model Performance

| Model | Accuracy |
|--------|---------:|
| Logistic Regression | 86.08% |
| K-Nearest Neighbors | 77.81% |
| Decision Tree | 86.00% |
| **Random Forest** | **91.96%** ✅ |

The **Random Forest Classifier** achieved the highest accuracy and provided the best overall performance among all the tested models.

---

## 🔍 Key Findings

The most important features influencing diabetes prediction were:

- HbA1c
- Postprandial Glucose
- Fasting Glucose
- BMI
- Physical Activity
- Triglycerides
- Insulin Level
- Age

---

## 🚀 How to Run the Project

### Clone the repository

```bash
git clone https://github.com/mandardodwad2005/Diabetes-Prediction-Using-Machine-Learning.git
```

### Install the required libraries

```bash
pip install -r requirements.txt
```

### Run the notebook

Open:

```
Diabetes_Prediction_Using_Machine_Learning.ipynb
```

and execute all cells.

---

## 📁 Project Structure

```
Diabetes-Prediction-Using-Machine-Learning/
│
├── images/
│   ├── Diabetes_distribution_plot.png
│   ├── Correlation_heatmap.png
│   ├── Feature_importance.png
│   └── Confusion_matrix.png
│
├── Diabetes_Prediction_Using_Machine_Learning.ipynb
├── README.md
└── requirements.txt
```
## 🎯 Conclusion

This project demonstrates the application of machine learning techniques for diabetes prediction using synthetic health and lifestyle data. Different classification algorithms, including Logistic Regression, Decision Tree, K-Nearest Neighbors (KNN), and Random Forest, were implemented and evaluated to compare their performance.

Among the tested models, the Random Forest classifier achieved the highest accuracy of **91.96%** on the test dataset. The project provided practical experience in data preprocessing, exploratory data analysis, feature selection, model training, and performance evaluation.

Overall, this project helped demonstrate how machine learning can be explored for healthcare-related prediction tasks while highlighting the importance of responsible data usage and model evaluation.

---

## ⚠️ Disclaimer

This project is developed for educational purposes using synthetic health and lifestyle data. It is not a clinically validated system and must not be used for medical diagnosis or treatment decisions.

---
## 🌟 Future Improvements

- Hyperparameter Tuning
- Cross Validation
- XGBoost & LightGBM Models
- Model Deployment using Streamlit or Flask
- Real-time Diabetes Prediction Web Application

---
## 👨‍💻 Author

**Mandar Dodwad**

Electronics & Computer Engineering Student

Interested in **Python, Java, Backend Development, Machine Learning, and Software Development.**

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

Feedback and suggestions are always welcome!
