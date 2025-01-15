<h1>
  <span class="headline">[Evaluation Metrics for Supervised ML Models]</span>
  <span class="subhead"> Model Performance Across Regression & Classification Tasks </span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to 
- Understand the importance of evaluating machine learning models.
- Learn about key metrics for both classification and regression tasks.
- Be able to select and interpret metrics based on the task and dataset.
- Develop a strong  foundation to assess supervised ML models.

---

## 1. Introduction to Model Evaluation
---

Model evaluation is the process of assessing how well a machine learning model performs on unseen data. It is a crucial step in machine learning that helps determine whether the model is suitable for deployment or requires further tuning.

---

### **Purpose of Model Evaluation**
1. **Assess Performance:** Evaluate the accuracy and reliability of predictions.
2. **Generalization:** Determine how well the model generalizes to new, unseen data.
3. **Compare Models:** Compare different models to select the best-performing one.
4. **Avoid [Overfitting/Underfitting](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Overfitting_and_Underfitting.md):** Ensure the model is neither too complex (overfitting) nor too simple (underfitting).
5. **Improve Decision-Making:** Provide insights into model behavior to aid decision-making in production.

---

### 2. Evaluation Metrics for Classification Models

#### 2.1 Binary Classification Metrics
Binary classification is a type of classification task where the output is limited to two possible classes, often labeled as 0 and 1 or negative and positive. Evaluating the performance of binary classification models requires specific metrics to measure how well the model distinguishes between these two classes.The classification Metrics can be understood with the understanding of [Confusion Matrix](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Confusion_Matrix_with_Examples.md).

- [Accuracy Metric](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Lesson_on_Accuracy.md)
- [Precision, Recall, and F1 Score](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Precision_Recall_F1_Score.md)
- [ROC-AUC Curve](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/roc_auc_documentation.md)

# Update the Markdown content by removing the last metric ("Specificity") from the table.

markdown_content = """
## Classification Metrics

This table summarizes key classification metrics, their best use cases, limitations, and scales.

| **Metric**             | **Best Use**                                                    | **Limitation**                                          | **Scale**                 |
|-------------------------|----------------------------------------------------------------|--------------------------------------------------------|---------------------------|
| **Accuracy**           | Balanced datasets with equal class distribution.              | Not reliable for imbalanced datasets.                 | 0 to 1 (higher is better) |
| **Precision**          | When false positives are costly (e.g., spam detection).        | Ignores false negatives, leading to incomplete evaluation. | 0 to 1 (higher is better) |
| **Recall (Sensitivity)** | When false negatives are costly (e.g., disease detection).     | Ignores false positives, which can also be critical.   | 0 to 1 (higher is better) |
| **F1 Score**           | Imbalanced datasets, balancing precision and recall.           | May not distinguish well when precision or recall is highly imbalanced. | 0 to 1 (higher is better) |
| **ROC-AUC**            | Comparing models across thresholds for balanced datasets.      | Can be misleading for imbalanced datasets.            | 0 to 1 (higher is better) |

---

These metrics are commonly used to evaluate classification models. The choice of metric depends on the problem's context, class balance, and specific objectives.
"""

file_path = "/mnt/data/classification_metrics_updated.md"

# Save the updated content to a new Markdown file.
with open(file_path, "w") as file:
    file.write(markdown_content)

file_path


---

#### 2.2 Multiclass Classification Metrics
Multiclass classification refers to tasks where the model predicts one of three or more classes. Evaluating the performance of multiclass classification models requires metrics that account for predictions across multiple classes.

- **Confusion Matrix for Multiclass:** A generalization of the confusion matrix to handle multiple classes. Each row corresponds to an actual class, and each column corresponds to a predicted class.
- **Macro, Micro, and Weighted F1 Scores:** Variants of the F1 score that aggregate results across multiple classes.
  - Macro: Averages F1 scores across classes without weighting.
  - Micro: Aggregates contributions of all classes to compute a single F1 score.
  - Weighted: Averages F1 scores weighted by the number of instances in each class.
- **Multiclass ROC and AUC:** Evaluates model performance for multiclass predictions by computing a one-vs-rest curve for each class.
- **Hamming Loss:** Measures the fraction of incorrect labels compared to the total number of labels.

---

#### 2.3 Imbalanced Dataset Challenges
- **Class Imbalance Impact on Metrics:** Imbalanced datasets can distort metrics like accuracy, making them unreliable.
- **Adjusted Metrics for Imbalanced Data:** Use metrics like weighted precision, recall, and F1 scores to account for class imbalance.

---

### 3. Evaluation Metrics for Regression Models
Regression tasks involve predicting continuous values. Metrics to evaluate regression models include:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- R-Squared and Adjusted R-Squared
- Explained Variance Score
