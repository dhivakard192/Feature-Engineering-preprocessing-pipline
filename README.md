**Feature Engineering & Preprocessing Pipeline**

📌 Project Overview

This project implements a robust and reusable Machine Learning Feature Engineering and Data Preprocessing Pipeline using Python and Scikit-learn.

The pipeline processes complex tabular datasets by handling missing values, scaling numerical features, encoding categorical variables, and performing feature importance analysis.

It follows a leakage-free approach by splitting the dataset into training and testing sets before applying preprocessing transformations.

🎯 Objectives

- Build a reusable Machine Learning preprocessing pipeline.
- Handle missing values in numerical and categorical data.
- Apply numerical feature scaling.
- Perform categorical One-Hot Encoding.
- Prevent data leakage using proper train-test splitting.
- Analyze feature importance using Mutual Information and Random Forest.

🛠️ Technologies Used

- Python 3
- Pandas
- NumPy
- Scikit-learn
- VS Code

📂 Project Structure

Feature_Engineering_Project/
│
├── main.py
├── credit_data.csv
├── README.md
└── requirements.txt

⚙️ Implementation Steps

1. Dataset Loading

Load the tabular Credit Risk dataset using Pandas.

2. Train-Test Splitting

Split the dataset into 80% training data and 20% testing data before preprocessing to prevent data leakage.

3. Numerical Preprocessing

- Handle missing values using Median Imputation.
- Apply StandardScaler for numerical feature scaling.

4. Categorical Preprocessing

- Handle missing values using Most Frequent Imputation.
- Apply One-Hot Encoding to categorical features.

5. ColumnTransformer

Combine numerical and categorical preprocessing pipelines using Scikit-learn ColumnTransformer.

6. Machine Learning Model

Train a Random Forest Classifier using the processed dataset.

7. Model Evaluation

Evaluate the model using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report

8. Feature Importance Analysis

Identify important features using:

- Random Forest Feature Importance
- Mutual Information

📊 Dataset Information

The project uses a sample Credit Risk dataset.

Feature| Description
age| Customer age
annual_income| Annual income
loan_amount| Loan amount
credit_score| Credit score
employment_status| Employment category
home_ownership| Home ownership status
education| Education level
target| Classification target

Dataset: 100 records and 8 columns.

Note: This is a synthetic dataset created for educational purposes.

🚀 Installation and Execution

Step 1: Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Open the Project Folder

cd Feature_Engineering_Project

Step 3: Install Dependencies

pip install -r requirements.txt

Step 4: Run the Project

python main.py

📦 Requirements

pandas
numpy
scikit-learn

📈 Expected Results

The pipeline produces:

- Preprocessed numerical and categorical features.
- Trained Random Forest classification model.
- Model accuracy and classification report.
- Feature importance rankings.
- Mutual Information scores.

🌟 Key Highlights

- Reusable Scikit-learn Pipeline.
- Leakage-free preprocessing.
- Automated missing value handling.
- Numerical scaling and categorical encoding.
- Feature importance analysis.
- Easy to execute using VS Code.

🔮 Future Enhancements

- Add more classification algorithms.
- Implement Target Encoding.
- Perform hyperparameter tuning.
- Add visualization for feature importance.
- Deploy the model using Streamlit.

