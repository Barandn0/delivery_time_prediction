# Delivery Time Prediction

An end-to-end regression project that predicts how long a food delivery will take (in minutes)
based on features such as courier info, restaurant-to-customer distance, weather conditions,
road traffic density, and vehicle type. Includes exploratory data analysis, preprocessing,
a comparison of six models, an ablation study, learning/validation curves, and a systematic
error analysis.

## Contents

- `delivery_time_prediction.ipynb` — end-to-end notebook (EDA, preprocessing, modeling,
  ablation study, learning curves, error analysis).

The raw data file is not included in this repository due to size and licensing (see below).

## Dataset

[Food Delivery Dataset (Kaggle, gauravmalik26)](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset)
— 45,593 rows, 20 raw columns. Before running the notebook, download the dataset from Kaggle
and save it as `data/food_delivery_raw.csv`.

## Running the Notebook

The notebook is designed to run on [Google Colab](https://colab.research.google.com/) with no
extra setup:

1. Upload `delivery_time_prediction.ipynb` to Colab.
2. Upload `data/food_delivery_raw.csv` into a `data/` folder in Colab.
3. Run the cells in order (results are reproducible via `random_state=42`).

To run locally, you'll need: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`,
`jupyter`.

## Results (summary)

Across six compared models, **Random Forest** (n_estimators=150, max_depth=12) performed best:
**RMSE ≈ 3.93 min**, **R² ≈ 0.823** on the test set. The ablation study showed that feature
engineering (e.g. distance and prep-time features) contributed the most to model performance,
while scaling and outlier handling had relatively little effect on the tree-based model.
See the relevant sections in the notebook for the full analysis and discussion.
