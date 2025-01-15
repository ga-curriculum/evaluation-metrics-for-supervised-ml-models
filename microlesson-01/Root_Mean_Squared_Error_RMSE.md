
# Root Mean Squared Error (RMSE)

## Overview
Root Mean Squared Error (RMSE) is one of the most commonly used metrics for evaluating the performance of regression models. It measures the average magnitude of errors between predicted values and actual values, providing insights into how well a model predicts continuous outcomes.

---

## Formula
The formula for RMSE is:

\[
RMSE = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}
\]

Where:
- \(y_i\): Actual value
- \(\hat{y}_i\): Predicted value
- \(n\): Total number of data points

---

## Key Characteristics
- **Range:** RMSE ranges from 0 to infinity, where lower values indicate better model performance.
- **Impact of Outliers:** RMSE is strongly influenced by outliers as it squares the errors before averaging them.
- **Units:** RMSE has the same unit as the dependent variable, making it interpretable in the context of the data.

---

## Advantages
1. Provides a direct interpretation of error magnitude.
2. Useful for comparing different regression models.

---

## Limitations
1. Strongly influenced by outliers due to squaring of errors.
2. Does not provide information about the direction of errors (over or underestimation).

---

## Use Cases
- Forecasting (e.g., weather, sales, stock prices)
- Evaluating regression models in machine learning
- Assessing predictive accuracy in time series analysis

---

## Example Calculation
Consider a dataset with the following actual and predicted values:

| Actual (\(y_i\)) | Predicted (\(\hat{y}_i\)) |
|--------------------|----------------------------|
| 3.0                | 2.8                        |
| 4.5                | 4.2                        |
| 5.0                | 5.5                        |
| 6.0                | 6.8                        |

1. Calculate the squared differences:
   \((3.0 - 2.8)^2 = 0.04\)
   \((4.5 - 4.2)^2 = 0.09\)
   \((5.0 - 5.5)^2 = 0.25\)
   \((6.0 - 6.8)^2 = 0.64\)

2. Compute the mean of squared differences:
   \((0.04 + 0.09 + 0.25 + 0.64) / 4 = 0.255\)

3. Take the square root:
   \(\sqrt{0.255} \approx 0.505\)

The RMSE is approximately 0.505.

---

## Conclusion
RMSE is a powerful metric for evaluating regression models, offering a clear measure of prediction accuracy. By understanding its strengths and limitations, you can use RMSE effectively to assess and improve your models.
