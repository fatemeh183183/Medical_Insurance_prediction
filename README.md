# 💡 Medical Insurance Cost Prediction

## 📌 Project Overview
This project uses **Linear Regression** to predict the **insurance charges** an individual might incur based on factors like age, sex, BMI, number of children, smoking status, and region.  
The model is trained on a real-world dataset and built using Python and popular data science libraries.

---

## 📁 Dataset
The dataset (`insurance.csv`) contains the following features:

| Feature   | Description |
|-----------|-------------|
| `age`     | Age of the individual |
| `sex`     | Gender (male/female) |
| `bmi`     | Body Mass Index |
| `children` | Number of children/dependents |
| `smoker`  | Smoking status (yes/no) |
| `region`  | Residential area (southeast, southwest, etc.) |
| `charges` | Medical insurance cost (target variable) |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib & Seaborn (for data visualization)
- Scikit-learn (for machine learning)

## 🔍 Project Workflow

### 1. Importing Dependencies
Essential Python libraries are imported, such as:
```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn import metrics

2. Data Loading and Exploration
Load the dataset using pandas.read_csv

Display the first few records

Basic understanding of distributions and data types

3. Data Visualization
Visualizations are used to analyze:

Count of children (sns.countplot)

BMI distribution (sns.histplot or sns.displot)

Correlation between features

4. Data Preprocessing
Encoding categorical variables (e.g., sex, smoker, region)

Splitting data into training and test sets

5. Model Training
Linear Regression model is trained to predict charges

Evaluation using metrics such as:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

R² Score

🧪 How to Run the Project
1.Clone the repository
2.Install dependencies

📌 Results
The linear regression model predicts insurance costs with decent accuracy based on the provided features.

Additional improvements can include:

Feature scaling

Polynomial regression

Trying other algorithms (e.g., RandomForest)

