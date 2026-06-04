# CredWise Loan System

CredWise Loan System is a machine learning project designed to predict loan eligibility and support credit risk assessment using applicant financial and credit-related data. The model was trained on a dataset of 1000 records containing features such as applicant income, credit score, debt-to-income ratio, loan amount, employment-related details, and other important factors that influence loan approval decisions.

The project focuses on building a reliable classification pipeline by performing exploratory data analysis, feature engineering, data preprocessing, scaling, model training, and model evaluation. Multiple machine learning algorithms were tested, and Naive Bayes delivered the best performance based on precision score.

## Project Overview

Loan approval is an important decision-making process for financial institutions. Manual evaluation can be time-consuming and may be affected by inconsistent judgment. CredWise aims to make this process more structured by using machine learning to analyze applicant profiles and predict whether a loan application is likely to be approved or rejected.

This project compares different classification models and selects the best-performing model based on evaluation metrics, with special focus on precision.

## Features

- Loan approval prediction using machine learning
- Dataset of 1000 applicant records
- Exploratory Data Analysis to understand feature patterns
- Feature engineering to improve model performance
- Data preprocessing and handling of required transformations
- Feature scaling for better model training
- Model comparison using classification algorithms
- Best model selection based on precision score

## Dataset Features

The dataset includes financial and applicant-related attributes such as:

- Applicant income
- Credit score
- Debt-to-income ratio
- Loan amount
- Employment details
- Financial history indicators
- Other loan eligibility factors

These features were used to train and evaluate classification models for loan approval prediction.

## Machine Learning Workflow

1. Data Collection

   The project uses a dataset of 1000 loan applicant records with multiple financial and credit-related features.

2. Exploratory Data Analysis

   EDA was performed to understand the distribution of data, identify patterns, detect outliers, and study relationships between important features and loan approval status.

3. Data Preprocessing

   The dataset was cleaned and prepared for training. Required preprocessing steps were applied to make the data suitable for machine learning models.

4. Feature Engineering

   Important features were selected and transformed to improve the predictive power of the models.

5. Feature Scaling

   Scaling was applied to normalize numerical features and improve the performance of distance-based and linear models.

6. Model Training

   Three classification algorithms were trained and compared:

   - Logistic Regression
   - K-Nearest Neighbors Classifier
   - Naive Bayes

7. Model Evaluation

   The models were evaluated using classification metrics, with precision score used as the main comparison metric.

## Models Used

### Logistic Regression

Logistic Regression was used as a baseline classification model. It is effective for binary classification problems and helps understand the relationship between input features and loan approval probability.

### K-Nearest Neighbors Classifier

KNN was applied to classify loan applicants based on similarity with other applicants in the dataset. Since KNN is distance-based, feature scaling was important for improving its performance.

### Naive Bayes

Naive Bayes was also trained and evaluated. Based on the precision score, Naive Bayes performed the best among the tested models and was selected as the most suitable model for this project.

## Best Performing Model

After comparing the models, Naive Bayes achieved the best precision score. Since precision is important in loan approval systems, this result indicates that Naive Bayes was better at reducing false positive approvals compared with the other tested models.

Best model:

```text
Naive Bayes
```

Selection metric:

```text
Precision Score
```

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
CredWise-Loan-System/
│
├── data/
│   └── loan_dataset.csv
│
├── notebooks/
│   └── loan_prediction_model.ipynb
│
├── models/
│   └── trained_model.pkl
│
├── README.md
└── requirements.txt
```

Note: The structure may vary depending on the final project files.

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/credwise-loan-system.git
```

2. Navigate to the project folder:

```bash
cd credwise-loan-system
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Run the notebook cells to view EDA, preprocessing, model training, and evaluation results.

## Results

The project compared Logistic Regression, KNN Classifier, and Naive Bayes. Among these models, Naive Bayes produced the best precision score and was selected as the final model.

This makes Naive Bayes suitable for the CredWise Loan System because precision is especially useful when the goal is to avoid incorrectly approving risky loan applications.

## Future Improvements

- Add more training data for better generalization
- Tune hyperparameters for all models
- Try advanced algorithms such as Random Forest, XGBoost, or SVM
- Deploy the model using Flask, FastAPI, or Streamlit
- Add a user interface for real-time loan prediction
- Include model explainability using SHAP or feature importance analysis

## Conclusion

CredWise Loan System demonstrates how machine learning can be used to support loan approval decisions. Through EDA, preprocessing, scaling, feature engineering, and model comparison, the project identifies Naive Bayes as the best-performing model based on precision score.

The system provides a strong foundation for building an intelligent loan eligibility prediction tool that can assist financial institutions in making faster and more data-driven decisions.

