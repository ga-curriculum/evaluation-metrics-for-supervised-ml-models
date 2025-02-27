<h1>
  <span class="headline">Evaluation Metrics for Supervised ML Models</span>
  <span class="subhead">Choosing the Right Evaluation Metrics</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to select appropriate evaluation metrics based on:
- Business requirements and stakeholder needs.
- The type of machine learning problem.
- Dataset characteristics.
- Error cost considerations.

## Why Metrics Matter

Evaluation metrics help us measure how well our machine learning models perform. Choosing the right metrics is essential because:

1. They guide model improvement.
2. They help communicate results to stakeholders.
3. They align model performance with business goals.
4. They identify potential issues early.

## Selecting Metrics Based on Business Requirements

Let's look at how different business needs influence metric selection:

### Example 1: Email Spam Detection
- **Business Need:** Minimize legitimate emails marked as spam.
- **Key Metric:** Precision.
- **Why:** False positives (marking legitimate emails as spam) are more costly than false negatives.

### Example 2: Fraud Detection
- **Business Need:** Catch as many fraudulent transactions as possible
- **Key Metric:** Recall
- **Why:** Missing fraud (false negatives) is more expensive than investigating non-fraud cases

### Example 3: Medical Diagnosis
- **Business Need:** Balance between catching diseases and avoiding unnecessary tests.
- **Key Metric:** F1 Score.
- **Why:** Both false positives and false negatives have significant costs.

## Metric Selection Framework

Follow these steps to choose appropriate metrics:

1. **Identify the Problem Type**
   - Classification: Accuracy, Precision, Recall, F1 Score.
   - Regression: MAE, MSE, RMSE, R-squared.

2. **Consider Data Characteristics**
   - Balanced vs Imbalanced Classes.
   - Presence of Outliers.
   - Data Scale and Units.

3. **Assess Error Costs**
   - Are false positives more costly?
   - Are false negatives more costly?
   - Are all errors equally important?

4. **Align with Stakeholder Needs**
   - Technical vs Non-technical audience.
   - Required level of detail.
   - Business KPIs.

## Common Scenarios and Recommended Metrics

| Scenario | Primary Metric | Supporting Metrics | Reason |
|----------|---------------|-------------------|---------|
| Customer Churn | Recall | F1 Score, ROC-AUC | Missing potential churners is costly |
| Price Prediction | RMSE | MAE, R-squared | Large errors are particularly problematic |
| Content Recommendation | Precision@K | MAP, NDCG | Focus on top recommendations |
| Risk Assessment | F1 Score | Precision, Recall | Balance between risk identification and false alarms |

## Practical Tips

1. **Use Multiple Metrics**
   - Primary metric for optimization.
   - Supporting metrics for comprehensive evaluation.

2. **Consider Interpretability**
   - MAE is easier to explain than RMSE.
   - Accuracy is simpler to understand than ROC-AUC.

3. **Monitor Trade-offs**
   - Precision vs Recall.
   - Bias vs Variance.
   - Complexity vs Interpretability.

## Exercise: Metric Selection

Consider this scenario:
You're building a model to predict which loan applications should be approved.

**Questions to Consider:**
1. What are the costs of different types of errors?
2. Which metrics would best capture these costs?
3. How would you explain your metric choices to:
   - The risk management team?
   - The business stakeholders?
   - The technical team?

## Key Takeaways

- Choose metrics that align with business goals.
- Consider the costs of different types of errors.
- Use multiple metrics for a complete evaluation.
- Keep your audience in mind when reporting results. 