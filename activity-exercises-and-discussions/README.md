<h1>
  <span class="headline">Evaluation Metrics for Supervised ML Models</span>
  <span class="subhead">Activity: Exercises and Discussions</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Understand and calculate classification metrics (Accuracy, Precision, Recall, F1-Score).
- Understand regression model metrics (MAE, MSE, RMSE and R-Squared)



## Exercise: Classification Metrics Exercise

### Dataset
Below is a dataset containing **predicted labels**, **actual labels**, and **probabilities** for a binary classification task.

| **Sample ID** | **Predicted Label** | **Actual Label** | **Probability (Positive Class)** |
|---------------|----------------------|------------------|-----------------------------------|
| 1             | 1                   | 1                | 0.85                              |
| 2             | 0                   | 0                | 0.20                              |
| 3             | 1                   | 1                | 0.78                              |
| 4             | 1                   | 0                | 0.65                              |
| 5             | 0                   | 0                | 0.10                              |
| 6             | 1                   | 1                | 0.92                              |
| 7             | 0                   | 1                | 0.30                              |
| 8             | 0                   | 0                | 0.15                              |
| 9             | 1                   | 1                | 0.88                              |
| 10            | 0                   | 0                | 0.05                              |


### Task
- Identify the following:
  - True Positives (TP)
  - True Negatives (TN)
  - False Positives (FP)
  - False Negatives (FN)
- Construct a confusion matrix using the predicted and actual labels and calculate Precision, Recall and F-1 Score

<details>
<summary>✅ Click for Solution</summary>

**True Positives (TP):** Predicted label = 1 and Actual label = 1\
      -   Samples: 1, 3, 6, 9\
      -   **TP = 4**

**True Negatives (TN):** Predicted label = 0 and Actual label = 0\
    -   Samples: 2, 5, 8, 10\
    -   **TN = 4**

**False Positives (FP):** Predicted label = 1 but Actual label = 0\
    -   Sample: 4\
    -   **FP = 1**

**False Negatives (FN):** Predicted label = 0 but Actual label = 1\
    -   Sample: 7\
    -   **FN = 1**

**Confusion Matrix**

Here's how the confusion matrix looks based on the values above:

|  | **Predicted Positive** | **Predicted Negative** |
| --- | --- | --- |
| **Actual Positive** | TP = 4 | FN = 1 |
| **Actual Negative** | FP = 1 | TN = 4 |

</details>

## Discussion: Interpreting Regression Metrics
### Scenario
Imagine you are building a regression model to predict house prices in a metropolitan area. After training the model, you obtain the following metrics:

  | **Metric**            | **Value**   |
  |------------------------|-------------|
  | Mean Absolute Error (MAE)  | $3,500     |
  | Mean Squared Error (MSE)   | $20,000,000 |
  | Root Mean Squared Error (RMSE) | $4,472     |
  | R-Squared              | 0.85        |

### Discussion Questions
- What does the Mean Absolute Error (MAE) tell you about the average error magnitude, and why might this be important for your stakeholders?
- The Mean Squared Error (MSE) is significantly larger than the MAE. What does this indicate about the presence of outliers in your data?
- Why is the Root Mean Squared Error (RMSE) a useful metric in this scenario? How does its interpretation differ from MAE and MSE?
- With an R-Squared value of 0.85, how well is the model explaining the variance in house prices? What might this indicate about features not included in the model?
- Based on these metrics, what steps would you take to improve the model's performance? Consider data preprocessing, feature engineering, or adjustments to the model itself.

### Discussion Summary
- Regression metrics like Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-Squared provide essential insights into the performance of regression models.
- MAE offers a straightforward interpretation of average error magnitude, making it accessible for stakeholders.
- MSE heavily penalizes larger errors, providing a more sensitive view of outliers in the data.
- RMSE bridges interpretability and error magnitude by presenting the error in the same units as the dependent variable.
- R-Squared measures how well the model explains the variance in the target variable but does not account for performance on unseen data.

### Discussion Takeaways
- **MAE** is useful for understanding average prediction errors but may overlook large outliers.
- **MSE** emphasizes large errors, making it valuable for datasets where outliers are critical to identify.
- **RMSE** combines the advantages of MAE and MSE, providing an error magnitude in the target's units while still being sensitive to outliers.
- **R-Squared** is an effective indicator of overall model fit but should be complemented with other metrics for a complete evaluation.
- Selecting appropriate metrics depends on the specific goals of the model and the dataset characteristics, such as the presence of outliers or imbalanced error costs.
