# Customer Churn Prediction using Machine Learning

Predict customer churn using Machine Learning techniques to help businesses identify customers who are likely to leave their services.

---

## Overview

Customer churn prediction is an important business application that helps companies improve customer retention. This project analyzes customer data, performs preprocessing, trains machine learning models, and predicts whether a customer is likely to churn.

---

## Repository Structure

```
Churn Prediction/
│
├── Churn Prediction.csv          # Dataset
├── Churn_Prediction_Notebook.ipynb  # Jupyter Notebook
└── README.md
```

---

## Dataset

The dataset contains customer information such as:

- Customer ID
- Gender
- Age
- Tenure
- Contract Type
- Internet Service
- Payment Method
- Monthly Charges
- Total Charges
- Churn (Target Variable)

---

## Features

- ✔ Data Cleaning
- ✔ Exploratory Data Analysis (EDA)
- ✔ Data Visualization
- ✔ Feature Engineering
- ✔ Model Training
- ✔ Model Evaluation
- ✔ Customer Churn Prediction

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Churn-Prediction.git
```

Move into the project folder:

```bash
cd Churn-Prediction
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Run the notebook:

```bash
jupyter notebook
```

Open:

```
Churn_Prediction_Notebook.ipynb
```

---

## Machine Learning Workflow

1. Load Dataset
2. Data Preprocessing
3. Handle Missing Values
4. Encode Categorical Features
5. Exploratory Data Analysis
6. Train-Test Split
7. Train Machine Learning Model
8. Evaluate Performance
9. Predict Customer Churn

---

## Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC Score

---

## Sample Prediction

| Feature | Value |
|---------|-------|
| Gender | Female |
| Tenure | 24 Months |
| Contract | Month-to-Month |
| Monthly Charges | 75.50 |
| Internet Service | Fiber Optic |

**Prediction**

```
Customer is likely to Churn
```

---

## Required Libraries

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Install using:

```bash
pip install -r requirements.txt
```

or

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## Future Improvements

- Improve model accuracy
- Hyperparameter tuning
- Build a Streamlit web application
- Deploy on Render or Hugging Face Spaces
- Add real-time prediction support

---

## Author

**Naveen Surendar S**

---
