<h1>
  <span class="headline">Evaluation Metrics for Supervised ML Models</span>
  <span class="subhead">Evaluation Metrics for Regression Models</span>
</h1>

**Learning objective:** By the end of this lesson, you will be able to evaluate and summarize the performance of classification models by appropriately using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-Squared

## Metric # 1: Mean Absolute Error (MAE)
The **Mean Absolute Error (MAE)** is a commonly used metric for evaluating the performance of regression models. It calculates the average absolute difference between the predicted values and the actual values. The formula for MAE is:
```
MAE = (1/n) * Σ |y_i - ŷ_i|
```

Where:
- `n` is the total number of data points.
- `y_i` is the actual value.
- `ŷ_i` is the predicted value.
 
### Key Characteristics
- **Range**: MAE is always non-negative \( MAE \geq 0 \). A value of 0 indicates perfect predictions.
- **Units**: The error is expressed in the same units as the target variable.
- **Sensitivity**: MAE treats all errors equally, without emphasizing large or small errors.

### Advantages
- Easy to understand and interpret.
- Not overly sensitive to outliers compared to metrics like Mean Squared Error (MSE).

### Limitations
- MAE does not penalize large errors more heavily than small ones, which might be undesirable in some cases.
- It may not capture the variability of errors as effectively as some other metrics.

### Use Cases
- Ideal for applications where interpretability of error magnitude is crucial.
- Suitable when all prediction errors should be treated equally, regardless of size.

## Metric # 2: Mean Squared Error (MSE)
The **Mean Squared Error (MSE)** is a regression evaluation metric that measures the average of the squared differences between the predicted values and the actual values. It is widely used in regression analysis and machine learning to evaluate the performance of models. The formula for MSE is:
```
MSE = (1/n) * Σ (y_i - ŷ_i)^2
```
Where:
- `n` is the total number of data points.
- `y_i` is the actual value.
- `ŷ_i` is the predicted value.

### Key Characteristics
- **Range**: MSE ≥ 0, with 0 indicating perfect predictions.
- **Penalization**: Larger errors are penalized more heavily because they are squared.
- **Units**: The error is expressed in squared units of the target variable.

### Advantages
- Sensitive to large errors, making it useful when avoiding significant deviations is crucial.
- Differentiable, making it ideal for optimization in machine learning algorithms.

### Limitations
- Not robust to outliers, as large errors disproportionately affect the MSE value.
- Difficult to interpret due to its squared units.

## Metric # 3: Root Mean Squared Error (RMSE)
Root Mean Squared Error (RMSE) is one of the most commonly used metrics for evaluating the performance of regression models. It measures the average magnitude of errors between predicted values and actual values, providing insights into how well a model predicts continuous outcomes. The formula for calculating Root Mean Squared Error is:
```
RMSE = sqrt( (1/n) * Σ(yᵢ - ŷᵢ)² )
```
Where:
- `n` is the total number of data points.
- `yᵢ` is the actual value.
- `ŷᵢ` is the predicted value.

### Key Characteristics
- **Range:** RMSE ranges from 0 to infinity, where lower values indicate better model performance.
- **Impact of Outliers:** RMSE is strongly influenced by outliers as it squares the errors before averaging them.
- **Units:** RMSE has the same unit as the dependent variable, making it interpretable in the context of the data.

### Advantages
1. Provides a direct interpretation of error magnitude.
2. Useful for comparing different regression models.

### Limitations
1. Strongly influenced by outliers due to squaring of errors.
2. Does not provide information about the direction of errors (over or underestimation).

### Example Calculation
Consider a ShopSmart has a dataset with the following actual and predicted values:

| Actual Value (yᵢ)       | Predicted Value (ŷᵢ)          |
|--------------------------|-------------------------------|
| 3.0                      | 2.8                           |
| 4.5                      | 4.2                           |
| 5.0                      | 5.5                           |
| 6.0                      | 6.8                           |

**Step 1**: Calculate the squared differences:
```
((3.0 - 2.8)^2 = 0.04)
((4.5 - 4.2)^2 = 0.09)
((5.0 - 5.5)^2 = 0.25)
((6.0 - 6.8)^2 = 0.64)
```
**Step 2**: Compute the mean of squared differences:
```
((0.04 + 0.09 + 0.25 + 0.64) / 4 = 0.255)
```
**Step 3**: Compute the square root:
```
(sqrt{0.255} approx 0.505)
```

The RMSE is approximately 0.505.


## Metric # 4: R-Squared
R-Squared (also called the coefficient of determination) is a statistical metric used to evaluate the goodness of fit of a regression model. It indicates how well the independent variables explain the variability of the dependent variable in the model. R-Squared represents the proportion of the variance in the dependent variable that is predictable from the independent variables. The formula for calculating R-Squared is:
```
R² = 1 - (SS_res / SS_tot)
```
Where:
- `SS_res` is the residual sum of squares (sum of squared differences between actual and predicted values)
- `SS_tot`is the total sum of squares (sum of squared differences between actual values and the mean of the actual values)

### Key Characteristics
- **Range:** 0 to 1, where 1 indicates a perfect fit.
- **Interpretation:** Higher values suggest a better model fit.
- **Explained Variance:** R-Squared shows the proportion of the dependent variable's variance explained by the model.
- **Simplicity:** It is straightforward to calculate and interpret.

### Use Cases
- Evaluating the performance of regression models.
- Comparing multiple models to identify the one with the best fit.


### Example 1: Simple Linear Regression
Consider a regression model where:
- Total Sum of Squares (SS_tot) = 200
- Residual Sum of Squares (SS_res) = 50

The R-Squared value is calculated as:
```
R² = 1 - (SS_res / SS_tot)
R² = 1 - (50 / 200) = 0.75
```
This indicates that 75% of the variance in the dependent variable is explained by the independent variables.

### Example 2: Multiple Linear Regression
In a multiple regression model:
- Total Sum of Squares (SS_tot) = 300
- Residual Sum of Squares (SS_res) = 120

The R-Squared value is calculated as:
```
R² = 1 - (SS_res / SS_tot)
R² = 1 - (120 / 300) = 0.6
```
Here, 60% of the variance in the dependent variable is explained by the model. This result may suggest that additional variables or interactions could improve the model fit.

## Comparison of Regression Model Metrics
| Metric Name| Best Use| Limitation| Scale|
|------------|---------|-----------|------|
| Mean Absolute Error (MAE) | When interpretability is important and absolute errors are meaningful.                         | Less sensitive to outliers compared to other metrics.                                         | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| Mean Squared Error (MSE) | When large errors should be penalized more significantly than smaller ones.                     | Sensitive to outliers due to the squaring of errors.                                           | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| Root Mean Squared Error (RMSE) | When error magnitude should be in the same units as the dependent variable.                 | More challenging to interpret compared to MAE and affected by outliers.                     | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| R-Squared               | To evaluate the overall fit of the model and how well it explains variance.                    | Does not indicate how well the model performs on unseen data.                                  | 0 to 1 (1 indicates the model explains all variance; negative values possible for poor models). |