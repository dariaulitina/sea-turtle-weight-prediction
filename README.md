# Sea Turtle Weight Prediction Using Linear Regression Models

## Project overview
Predict the body mass of green sea turtles (*Chelonia mydas*) from physical measurements using interpretable regression models.

## Data
The dataset is not included in this repository. The original notebook contains 8,861 measurements across species; 2,389 observations of the selected species remain after preprocessing.

## Methodology
- Exploratory analysis, missing values, duplicates and measurement anomalies.
- Geometric feature engineering and multicollinearity analysis.
- Train/validation/test split (60/20/20) and custom scaling.
- Comparison of DummyRegressor, linear regression, Ridge, Lasso and SGDRegressor.
- Interpretation of coefficients and a custom prediction function.

## Results
The selected model is SGDRegressor with Huber loss and standardization.

| Metric | Validation | Test |
| --- | ---: | ---: |
| MAE (kg) | 3.194 | 3.132 |
| R² | 0.986 | 0.986 |
| MAPE | 3.222% | 3.210% |

Both numerical targets (MAE ≤ 5 kg and R² ≥ 0.97) were met. Shell and flipper areas have the largest absolute coefficients.

## Usage and limitations
Install dependencies with `pip install -r requirements.txt` and open `sea_turtle_weight_prediction.ipynb` in Jupyter. Authorized access to the original data is required for reproduction.
