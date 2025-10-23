# First ML Project - Predict Insurance Premium
This project aims to predict individual medical insurance costs using a dataset of personal factors. 

**Insurance Cost Prediction**

This project explores a dataset of individual medical insurance costs to build a regression model that can predict insurance charges based on various personal factors.

**Dataset**

The dataset used in this project is the "Medical Cost Personal Datasets" available on Kaggle, originally sourced from a GitHub repository. It contains the following features:

* age: Age of the primary beneficiary
* sex: Gender of the beneficiary
* bmi: Body mass index
* children: Number of children covered by health insurance
* smoker: Smoker or non-smoker
* region: The beneficiary's residential area in the US
* charges: Individual medical costs billed by health insurance (the target variable)

**Project Steps**
The project follows a standard machine learning workflow:

- **Data Loading and Initial Exploration**: The dataset is loaded using pandas, and initial checks are performed to understand the data structure, identify missing values, and get a summary of the numerical features.

- **Exploratory Data Analysis (EDA)**: Visualizations using matplotlib, seaborn, and plotly are used to explore the distribution of individual features and identify potential relationships between features and the target variable (charges). Key observations are made about the impact of smoking on charges.

- **Data Preprocessing**:
Categorical features (sex, smoker, region) are converted into numerical format using one-hot encoding to be suitable for machine learning models.
The dummy variable trap is addressed by dropping one redundant column from each one-hot encoded categorical feature.
Numerical features are scaled using StandardScaler to ensure they have a similar range, which can improve the performance of some models.

- **Data Splitting**: The dataset is split into training and testing sets to evaluate the model's performance on unseen data.
Model Training and Evaluation: Several regression models (Linear Regression, Decision Tree Regressor, Random Forest Regressor, and Gradient Boosting Regressor) are trained on the prepared data. A function is created to automate the training and evaluation process, reporting key metrics like Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared (R2).

**Results**

The evaluation of different models shows that Gradient Boosting and Random Forest Regressors performed best on this dataset, achieving higher R-squared values and lower error metrics compared to Linear Regression and Decision Tree Regressor.

**How to Run the Notebook**

- Clone the repository to your local machine.
- Open the notebook in a Jupyter environment (like Jupyter Notebook, JupyterLab, or Google Colab).
- Run the cells sequentially to execute the data loading, exploration, preprocessing, and model training steps.


**Dependencies**

The project requires the following libraries:
numpy,
pandas,
matplotlib,
seaborn,
plotly,
scikit-learn,

You can install these dependencies using pip
