# calorie-burns-prediction
Machine Learning project to predict calories burned during exercise using personal and physiological features. Compares five regression models, including XGBoost and Random Forest.
# Calories Burn Prediction using Machine Learning

## Project Overview

This project focuses on predicting the number of calories burned during physical exercise using Machine Learning regression algorithms.

The model uses personal and physiological information, such as age, gender, height, heart rate, and body temperature, to estimate calories burned during exercise.

The project involves data preprocessing, exploratory data analysis (EDA), feature selection, model training, and performance evaluation.

## Problem Statement

Estimating calories burned during exercise can help individuals better understand their physical activity.

The objective of this project is to build a Machine Learning regression model that predicts calories burned based on individual characteristics and exercise-related measurements.

## Dataset

The project uses two CSV files:

- `exercise.csv`: Contains personal information and exercise-related measurements.
- `calories.csv`: Contains the corresponding calories burned.

The datasets are merged using the `User_ID` column.

**Dataset Information:**
- Total records: 15,000
- Total columns after merging: 9
- Target variable: `Calories`

### Features

| Feature | Description |
|---|---|
| User_ID | Unique user identifier |
| Gender | Gender of the individual |
| Age | Age in years |
| Height | Height in centimetres |
| Weight | Weight in kilograms |
| Duration | Exercise duration |
| Heart_Rate | Heart rate during exercise |
| Body_Temp | Body temperature |
| Calories | Calories burned (target variable) |

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Project Workflow

### 1. Data Collection and Integration
- Loaded exercise and calories datasets.
- Merged both datasets using `User_ID`.
- Created a combined dataset containing 15,000 records.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory data analysis to understand the dataset and identify patterns.

Visualisations included:
- Height vs Weight scatter plot.
- Age, Height, Weight, and Duration against Calories.
- Feature distribution plots.
- Correlation analysis using a heatmap.

### 3. Data Preprocessing

- Converted categorical Gender values into numerical values:
  - Male = 0
  - Female = 1
- Removed `User_ID` because it is an identifier rather than a useful predictive feature.
- Removed `Weight` and `Duration` following the notebook's correlation analysis.
- Separated independent features and the target variable.
- Applied StandardScaler to normalise the input features.

### 4. Model Training

The dataset was divided into:
- Training data: 90% (13,500 records)
- Validation data: 10% (1,500 records)

Five regression algorithms were implemented:

1. Linear Regression
2. XGBoost Regressor
3. Lasso Regression
4. Random Forest Regressor
5. Ridge Regression

### 5. Model Evaluation

Models were evaluated using Mean Absolute Error (MAE).

| Model | Training MAE | Validation MAE |
|---|---:|---:|
| Linear Regression | 17.92 | 17.99 |
| XGBoost Regressor | 7.75 | 10.33 |
| Lasso Regression | 17.94 | 18.01 |
| Random Forest Regressor | 3.97 | 10.61 |
| Ridge Regression | 17.92 | 17.99 |

**Best Performing Model: XGBoost Regressor**

XGBoost achieved the lowest validation MAE of approximately 10.33, making it the best-performing model among the five algorithms tested.

## Key Findings

- XGBoost performed better than the other tested models on validation data.
- Random Forest achieved the lowest training error but showed a larger difference between training and validation errors.
- Linear Regression, Ridge, and Lasso produced similar results.
- Comparing multiple regression algorithms helped identify the most suitable model for this dataset.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd Calories-Burn-Prediction
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost
   ```

4. Open the Jupyter Notebook or upload it to Google Colab.

5. Make sure both CSV files are available and update their file paths.

6. Run all notebook cells.

## Future Improvements

- Perform hyperparameter tuning to improve model performance.
- Experiment with additional regression algorithms.
- Investigate feature selection and the impact of removing highly correlated features.
- Evaluate models using additional metrics such as RMSE and R².
- Test the final model on unseen data.
- Deploy the trained model using Streamlit or Flask.

## Conclusion

This project demonstrates the application of Machine Learning regression techniques to predict calories burned during exercise.

By performing data analysis, preprocessing, feature selection, and comparing five regression algorithms, XGBoost achieved the best validation performance with an MAE of approximately 10.33.

The project provided practical experience in building and evaluating an end-to-end Machine Learning workflow.

---

**Project Type:** Machine Learning | Regression | Predictive Analytics

**Environment:** Google Colab

**Language:** Python
