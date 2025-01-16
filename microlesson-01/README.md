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

#### 2.1 Classification Metrics
Binary classification is a type of classification task where the output is limited to two possible classes, often labeled as 0 and 1 or negative and positive. Evaluating the performance of binary classification models requires specific metrics to measure how well the model distinguishes between these two classes.The classification Metrics can be understood with the understanding of [Confusion Matrix](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Confusion_Matrix_with_Examples.md).

- [Accuracy Metric](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Lesson_on_Accuracy.md)
- [Precision, Recall, and F1 Score](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Precision_Recall_F1_Score.md)
- [ROC-AUC Curve](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/roc_auc_documentation.md)


This table summarizes key classification metrics, their best use cases, limitations, and scales.

| **Metric**             | **Best Use**                                                    | **Limitation**                                          | **Scale**                 |
|-------------------------|----------------------------------------------------------------|--------------------------------------------------------|---------------------------|
| **Accuracy**           | Balanced datasets with equal class distribution.              | Not reliable for imbalanced datasets.                 | 0 to 1 (higher is better) |
| **Precision**          | When false positives are costly (e.g., spam detection).        | Ignores false negatives, leading to incomplete evaluation. | 0 to 1 (higher is better) |
| **Recall (Sensitivity)** | When false negatives are costly (e.g., disease detection).     | Ignores false positives, which can also be critical.   | 0 to 1 (higher is better) |
| **F1 Score**           | Imbalanced datasets, balancing precision and recall.           | May not distinguish well when precision or recall is highly imbalanced. | 0 to 1 (higher is better) |
| **ROC-AUC**            | Comparing models across thresholds for balanced datasets.      | Can be misleading for imbalanced datasets.            | 0 to 1 (higher is better) |

---

### 3. Evaluation Metrics for Regression Models
Regression tasks involve predicting continuous values. Metrics to evaluate regression models include:

- [Mean Absolute Error (MAE)](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Mean_Absolute_Error.md)
- [Mean Squared Error (MSE)](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Mean_Squared_Error.md)
- [Root Mean Squared Error (RMSE)](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Root_Mean_Squared_Error_RMSE.md)
- [R-Squared](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/R_Squared_Overview.md)

| Metric Name             | Best Use                                                                                      | Limitation                                                                                   | Scale                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Mean Absolute Error (MAE) | When interpretability is important and absolute errors are meaningful.                         | Less sensitive to outliers compared to other metrics.                                         | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| Mean Squared Error (MSE) | When large errors should be penalized more significantly than smaller ones.                     | Sensitive to outliers due to the squaring of errors.                                           | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| Root Mean Squared Error (RMSE) | When error magnitude should be in the same units as the dependent variable.                 | More challenging to interpret compared to MAE and affected by outliers.                     | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| R-Squared               | To evaluate the overall fit of the model and how well it explains variance.                    | Does not indicate how well the model performs on unseen data.                                  | 0 to 1 (1 indicates the model explains all variance; negative values possible for poor models). |


