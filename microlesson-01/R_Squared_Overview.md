
# R-Squared

## Overview
R-Squared (also called the coefficient of determination) is a statistical metric used to evaluate the goodness of fit of a regression model. It indicates how well the independent variables explain the variability of the dependent variable in the model.

---

## Definition
R-Squared represents the proportion of the variance in the dependent variable that is predictable from the independent variables.


### Formula
R² = 1 - (SS_res / SS_tot)

Where:
- SS_res: Residual sum of squares (sum of squared differences between actual and predicted values)
- SS_tot: Total sum of squares (sum of squared differences between actual values and the mean of the actual values)

### Characteristics
- **Range:** 0 to 1, where 1 indicates a perfect fit.
- **Interpretation:** Higher values suggest a better model fit.

---

## Key Characteristics
- **Explained Variance:** R-Squared shows the proportion of the dependent variable's variance explained by the model.
- **Simplicity:** It is straightforward to calculate and interpret.

---

## Use Cases
- Evaluating the performance of regression models.
- Comparing multiple models to identify the one with the best fit.

---

## Example Calculations

### Example 1: Simple Linear Regression
Consider a regression model where:
- Total Sum of Squares (SS_tot) = 200
- Residual Sum of Squares (SS_res) = 50

The R-Squared value is calculated as:
R² = 1 - (SS_res / SS_tot)
R² = 1 - (50 / 200) = 0.75

This indicates that 75% of the variance in the dependent variable is explained by the independent variables.

### Example 2: Multiple Linear Regression
In a multiple regression model:
- Total Sum of Squares (SS_tot) = 300
- Residual Sum of Squares (SS_res) = 120

The R-Squared value is calculated as:
R² = 1 - (SS_res / SS_tot)
R² = 1 - (120 / 300) = 0.6

Here, 60% of the variance in the dependent variable is explained by the model. This result may suggest that additional variables or interactions could improve the model fit.

---
## Conclusion
R-Squared is a fundamental metric for assessing the fit of regression models. By understanding its value and limitations, you can better evaluate model performance and make informed decisions in model selection.

---

## Conclusion
R-Squared is a fundamental metric for assessing the fit of regression models. By understanding its value and limitations, you can better evaluate model performance and make informed decisions in model selection.
