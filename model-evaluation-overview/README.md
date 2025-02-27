<h1>
  <span class="headline">Evaluation Metrics for Supervised ML Models</span>
  <span class="subhead">Model Evaluation Overview</span>
</h1>

Learning Objectives
------------------

By the end of this lesson, students will be able to:

-   Explain why evaluating machine learning models is essential for performance assessment and decision-making.
-   Identify key factors that influence the choice of evaluation metrics.
-   Understand the trade-offs involved in different metrics and how they impact model performance.

* * * * *

Why Model Evaluation Matters
----------------------------

Building an ML model is only half the battle---evaluating its performance is **critical** to ensuring it makes accurate predictions in real-world applications. Without proper evaluation, models may:

-   Provide misleading results.
-   Overfit or underfit the data.
-   Fail to meet business objectives.

### Key Considerations in Model Evaluation

Choosing the right evaluation metric depends on:

-   **The type of ML task**: Classification vs. regression models require different metrics.
-   **The data characteristics**: Class imbalance, outliers, and noise can affect how useful certain metrics are.
-   **The business impact**: A false negative in fraud detection is worse than a false positive in a spam filter.

* * * * *

Choosing the Right Evaluation Metric
------------------------------------

Different tasks require different approaches to measuring success. Below is a **high-level guide** to common ML tasks and their corresponding evaluation metrics:

| **ML Task** | **Common Metrics** | **When to Use** |
| --- | --- | --- |
| **Classification** | Accuracy, Precision, Recall, F1-score | When predicting categories (spam detection, fraud detection) |
| **Regression** | Mean Squared Error (MSE), R², MAE | When predicting continuous values (house prices, sales forecasts) |

### Understanding Trade-offs

-   **Accuracy vs. Precision/Recall**: Accuracy may not be useful in imbalanced datasets (e.g., detecting rare diseases).
-   **MSE vs. MAE**: MSE penalizes large errors more than MAE, which may or may not be desirable.

* * * * *

Quick Knowledge Check
---------------------

**Question**: You are building a model to detect fraudulent transactions. Which metric would be most appropriate to use and why?

-   *Think about the impact of false positives vs. false negatives in this scenario.*