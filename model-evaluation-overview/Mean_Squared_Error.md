# Mean Squared Error (MSE)

## Definition
The **Mean Squared Error (MSE)** is a regression evaluation metric that measures the average of the squared differences between the predicted values and the actual values. It is widely used in regression analysis and machine learning to evaluate the performance of models.

The formula for MSE is:

MSE = (1/n) * Σ (y_i - ŷ_i)^2

Where:
- **n**: The total number of data points.
- **y_i**: The actual value.
- **ŷ_i**: The predicted value.

## Key Characteristics
- **Range**: MSE ≥ 0, with 0 indicating perfect predictions.
- **Penalization**: Larger errors are penalized more heavily because they are squared.
- **Units**: The error is expressed in squared units of the target variable.

## Advantages
1. Sensitive to large errors, making it useful when avoiding significant deviations is crucial.
2. Differentiable, making it ideal for optimization in machine learning algorithms.

## Limitations
1. Not robust to outliers, as large errors disproportionately affect the MSE value.
2. Difficult to interpret due to its squared units.
