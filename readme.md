# House Price Prediction (Linear Regression)

This project implements a **Linear Regression** machine learning model to predict housing prices based on the **USA Housing dataset**. It covers exploratory data analysis (EDA), data preprocessing, model training, and evaluation using a Jupyter Notebook.

## Project Overview

The goal of this project is to predict the continuous target variable (`Price`) using various demographic and geographic features from the USA Housing dataset.

### Dataset Features

The dataset (`USA_Housing.csv`) typically contains the following columns:

* **Avg. Area Income:** Average income of residents in the city of the house.
* **Avg. Area House Age:** Average age of houses in the same city.
* **Avg. Area Number of Rooms:** Average number of rooms for houses in the same city.
* **Avg. Area Number of Bedrooms:** Average number of bedrooms for houses in the same city.
* **Area Population:** Population of the city the house is located in.
* **Price:** Price at which the house was sold (Target variable).
* **Address:** Address for the house (excluded from modeling).

## Tech Stack

* **Python 3.x**
* **Jupyter Notebook**
* **Pandas & NumPy** – Data manipulation and numerical analysis
* **Matplotlib & Seaborn** – Data visualization
* **Scikit-learn** – Train-test splitting, Linear Regression modeling, and evaluation metrics
## Getting Started

### Prerequisites

Make sure you have Python installed along with the required libraries. You can install them using `pip`:

```
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

```

### Running the Project

1. Clone this repository:

   ```
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   
   ```

2. Ensure `USA_Housing.csv` is placed in the expected directory (or update the file path in the notebook if running locally instead of on Kaggle).
3. Launch Jupyter Notebook:

   ```
   jupyter notebook
   
   ```

4. Open the `.ipynb` file and run all cells sequentially.

## Workflow

1. **Data Loading & Inspection:** Load `USA_Housing.csv` and check data types, summary statistics, and missing values.
2. **Exploratory Data Analysis (EDA):** Visualize feature distributions, pairplots, and correlations with `Price`.
3. **Data Preparation:** Drop non-numeric columns (`Address`), separate features ($X$) and target ($y$), and split into training and testing sets.
4. **Model Training:** Fit a `LinearRegression` model on the training data.
5. **Evaluation:** Assess performance on the test set using metrics such as Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and $R^2$ score.

## License

This project is open-source and available under the [MIT License](LICENSE).