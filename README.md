# 🚀 SONAR Rock vs Mine Prediction using Logistic Regression

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-purple)

---

## 📌 Project Overview

The **SONAR Rock vs Mine Prediction** project is a Machine Learning classification system that predicts whether an object detected by sonar signals is a **Rock (R)** or a **Mine (M)**.

The model is developed using the **Logistic Regression** algorithm from Scikit-learn. The project includes complete data preprocessing, exploratory data analysis (EDA), visualization, model training, performance evaluation, and prediction.

This project demonstrates a complete supervised machine learning workflow using Python.

---

## 🎯 Problem Statement

Underwater sonar systems are widely used for navigation, exploration, and defense applications.

When a sonar signal hits an underwater object, the reflected signal contains information about that object.

The objective of this project is to classify the reflected sonar signal into one of two categories:

- 🪨 Rock
- 💣 Mine

This is a **Binary Classification Problem**.

---

# 📊 Dataset Information

Dataset Name:

> Sonar Rock vs Mine Dataset

Source:

- UCI Machine Learning Repository

Dataset Statistics

| Feature | Value |
|----------|---------|
| Total Samples | 208 |
| Total Features | 60 |
| Target Classes | Rock (R), Mine (M) |
| Problem Type | Binary Classification |

Each row contains:

- 60 numerical sonar frequency values
- 1 output label (R or M)

Example

| Feature 1 | Feature 2 | ... | Feature 60 | Label |
|------------|-----------|-----|------------|-------|
| 0.021 | 0.031 | ... | 0.001 | R |

---

# 🛠 Technologies Used

Programming Language

- Python

Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

Development Environment

- Jupyter Notebook
- VS Code

---

# 📂 Project Structure

```
SONAR-Rock-vs-Mine-Prediction/

│
├── sonar_detection.ipynb
├── sonar_data.csv
├── README.md
├── requirements.txt
└── images/
```

---

# 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed before model training:

- Dataset Preview
- Dataset Shape
- Dataset Information
- Missing Value Analysis
- Statistical Summary
- Class Distribution
- Mean Feature Analysis

Visualizations:

- Histogram
- Correlation Heatmap
- Boxplot
- Class Distribution Bar Chart

---

# 📈 Data Visualization

The notebook includes multiple visualizations such as:

### Histogram

Used to understand feature distributions.

### Correlation Heatmap

Shows relationships among numerical features.

### Boxplot

Detects outliers in selected features.

### Class Distribution

Displays the number of Rock and Mine samples.

---

# 🤖 Machine Learning Model

Algorithm Used

> Logistic Regression

Why Logistic Regression?

- Simple
- Fast
- Easy to interpret
- Works well for binary classification
- Low computational cost
- Good baseline classifier

---

# ⚙ Workflow

```
Dataset
      │
      ▼
Load Dataset
      │
      ▼
Data Exploration
      │
      ▼
Data Visualization
      │
      ▼
Split Features & Labels
      │
      ▼
Train-Test Split
      │
      ▼
Logistic Regression Model
      │
      ▼
Model Training
      │
      ▼
Prediction
      │
      ▼
Performance Evaluation
```

---

# 📊 Model Evaluation

The model was evaluated using:

- Training Accuracy
- Testing Accuracy
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score
- Cross Validation

---

# 📉 Confusion Matrix

The confusion matrix is used to visualize:

- Correct Rock Predictions
- Correct Mine Predictions
- False Positives
- False Negatives

---

# 📋 Classification Report

The classification report provides:

- Precision
- Recall
- F1 Score
- Support

These metrics help evaluate model performance beyond simple accuracy.

---

# 🔮 Prediction

The project accepts 60 sonar signal values as input.

Example Output

```
Prediction: R

The object is a Rock
```

or

```
Prediction: M

The object is a Mine
```

---

# 📁 Project Features

✅ Data Loading

✅ Data Cleaning

✅ Exploratory Data Analysis

✅ Statistical Analysis

✅ Data Visualization

✅ Logistic Regression

✅ Model Training

✅ Model Testing

✅ Confusion Matrix

✅ Classification Report

✅ Precision

✅ Recall

✅ F1 Score

✅ Cross Validation

✅ Custom Prediction

---

# 📷 Project Screenshots

You can add screenshots here.

Example

```
images/

dataset.png

heatmap.png

histogram.png

confusion_matrix.png

prediction.png
```

---

# 🚀 Future Improvements

Possible future enhancements include:

- Streamlit Web Application
- Hyperparameter Tuning
- Feature Scaling Pipeline
- Model Deployment
- Real-time Prediction
- API Integration
- Model Explainability

---

# 💻 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/SONAR-Rock-vs-Mine-Prediction.git
```

Go to project folder

```bash
cd SONAR-Rock-vs-Mine-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

---

# 📌 Requirements

```
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

# 📚 Learning Outcomes

Through this project, the following concepts were applied:

- Binary Classification
- Logistic Regression
- Data Analysis
- Data Visualization
- Feature Engineering Basics
- Model Evaluation
- Performance Metrics
- Machine Learning Workflow

---

# 👨‍💻 Author

**Shivam Verma**

B.Tech Computer Science Engineering

Specialization in Data Science & Artificial Intelligence

SRM University Delhi-NCR, Sonepat

GitHub:
https://github.com/yourusername

LinkedIn:
https://linkedin.com/in/yourprofile

---

# ⭐ If you found this project useful, consider giving it a Star!
