# Titanic: Survival Prediction

This project uses machine learning to predict passenger survival on the Titanic based on the classic Kaggle dataset.

## Project Workflow
1.  **Exploratory Data Analysis (EDA):** Investigated the dataset to find patterns and relationships using Pandas and Seaborn.
2.  **Feature Engineering & Cleaning:** Created new features like `Title` and `FamilySize`, and handled missing values through imputation.
3.  **Modeling:** Trained and compared `LogisticRegression` and `RandomForestClassifier` models using Scikit-learn.
4.  **Submission:** Generated a `FinalSubmission.csv` file with predictions for the test set.

## Results
The final Random Forest model achieved an accuracy of 76% on the Kaggle leaderboard by identifying passenger sex, class, and fare as the most critical predictors.

## How to Run
1.  Clone this repository.
2.  Install the required libraries: `pandas`, `numpy`, `seaborn`, `scikit-learn`.
3.  Open and run the `your_notebook_name.ipynb` file. The data is included in the `/data/` folder.