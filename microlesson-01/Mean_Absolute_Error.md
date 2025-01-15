# Mean Absolute Error (MAE)

## Definition
The **Mean Absolute Error (MAE)** is a commonly used metric for evaluating the performance of regression models. It calculates the average absolute difference between the predicted values and the actual values.

The formula for MAE is:

\[
MAE = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|
\]

Where:
- \( n \): The total number of data points.
- \( y_i \): The actual value.
- \( \hat{y}_i \): The predicted value.

## Key Characteristics
- **Range**: MAE is always non-negative (\( MAE \geq 0 \)). A value of 0 indicates perfect predictions.
- **Units**: The error is expressed in the same units as the target variable.
- **Sensitivity**: MAE treats all errors equally, without emphasizing large or small errors.

## Advantages
- Easy to understand and interpret.
- Not overly sensitive to outliers compared to metrics like Mean Squared Error (MSE).

## Limitations
- MAE does not penalize large errors more heavily than small ones, which might be undesirable in some cases.
- It may not capture the variability of errors as effectively as some other metrics.

## Use Cases
- Ideal for applications where interpretability of error magnitude is crucial.
- Suitable when all prediction errors should be treated equally, regardless of size.
