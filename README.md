## House Price Prediction Using Machine Learning

A Machine Learning project that predicts median house values using the **California Housing Dataset**. This project implements Linear Regression, Scaled Linear Regression, and Random Forest Regression and compares their performance using evaluation metrics.

## Project Overview

The main objective of this project is to build and evaluate regression models that estimate house values based on housing and geographical features.

The project follows a complete Machine Learning workflow, including:
- Dataset loading and exploration
- Data inspection and preprocessing
- Exploratory Data Analysis (EDA)
- Model training and prediction
- Model evaluation and comparison
- Data visualization

## Dataset Description

**Dataset:** California Housing Dataset  
**Source:** Scikit-learn

- Total records: 20,640
- Input features: 8
- Target variable: `MedHouseVal`

### Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average rooms |
| AveBedrms | Average bedrooms |
| Population | Population |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

The target variable `MedHouseVal` represents median house value in units of $100,000.

## Technologies Used

- **Python** – Programming language
- **Jupyter Notebook** – Development environment
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning models and evaluation
- **Joblib** – Model serialization library

## Machine Learning Models

Three regression models were implemented:

1. **Linear Regression** – Baseline regression model.
2. **Scaled Linear Regression** – Linear Regression with StandardScaler.
3. **Random Forest Regressor** – Ensemble learning model.

##  Model Evaluation and Comparison

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |
| Scaled Linear Regression | 0.5332 | 0.7456 | 0.5758 |
| Random Forest | **0.3277** | **0.5060** | **0.8046** |

###  Best Performing Model

Random Forest achieved the best performance among the three models:

- MAE: 0.3277
- RMSE: 0.5060
- R² Score: 0.8046

It achieved the lowest prediction errors and the highest R² score.

##  Visualizations

The project includes three visualizations:

1. **Correlation Heatmap** – Shows relationships between numerical features.
2. **Actual vs Predicted House Values** – Compares actual and predicted values.
3. **Residual Plot** – Displays prediction errors.

##  Project Structure

```text
house-price-prediction-ml/
│
├── task1_ml_linear_regression.ipynb
├── House_Price_Prediction_Polished_Report.pdf
├── README.md
└── .gitignore
```

###  How to Run the Project

### Step 1: Clone the Repository


git clone https://github.com/TavidaboinaSathwika/house-price-prediction-ml.git


### Step 2: Open the Project Folder


cd house-price-prediction-ml


Step 3: Install Required Libraries

pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter


Step 4: Start Jupyter Notebook


jupyter notebook

 Step 5: Run the Notebook

Open `task1_ml_linear_regression.ipynb` and execute the cells sequentially.

## Future Improvements

- Hyperparameter tuning for better model performance.
- Cross-validation for reliable evaluation.
- Further feature engineering and selection.
- Investigation of unusual observations and prediction errors.
- Development of a web application for house price prediction.

## Internship Information

**Organization:** Maincrafts  
**Domain:** Artificial Intelligence and Machine Learning  
**Task:** Task 1 – House Price Prediction  
**College:** Malla Reddy University

## Author

**T. Sathwika**

GitHub: [@TavidaboinaSathwika](https://github.com/TavidaboinaSathwika)


If you find this project useful, feel free to explore the repository!
