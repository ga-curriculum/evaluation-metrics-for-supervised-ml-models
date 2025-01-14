<h1>
  <span class="headline">[Evaluation Metrics for Supervised ML Models]</span>
  <span class="subhead"> Model Performance Across Regression & Classification Tasks </span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to 
- Understand the importance of evaluating machine learning models.
- Learn about key metrics for both classification and regression tasks.
- Be able to select and interpret metrics based on the task and dataset.
- Develop a strong theoretical foundation to assess supervised ML models.

---


### 1. Introduction to Model Evaluation
---

Model evaluation is the process of assessing how well a machine learning model performs on unseen data. It is a crucial step in machine learning that helps determine whether the model is suitable for deployment or requires further tuning.

---

## **Purpose of Model Evaluation**
1. **Assess Performance:** Evaluate the accuracy and reliability of predictions.
2. **Generalization:** Determine how well the model generalizes to new, unseen data.
3. **Compare Models:** Compare different models to select the best-performing one.
4. **Avoid [Overfitting/Underfitting](https://git.generalassemb.ly/modular-curriculum-all-courses/evaluation-metrics-for-supervised-ml-models/blob/main/microlesson-01/Overfitting_and_Underfitting.md):** Ensure the model is neither too complex (overfitting) nor too simple (underfitting).
5. **Improve Decision-Making:** Provide insights into model behavior to aid decision-making in production.

### 2. Evaluation Metrics for Classification Models
#### 2.1 Binary Classification Metrics
Binary classification is a type of classification task where the output is limited to two possible classes, often labeled as 0 and 1 or negative and positive. Evaluating the performance of binary classification models requires specific metrics to measure how well the model distinguishes between these two classes.

- Accuracy
- Precision, Recall, and F1 Score
- Specificity
- ROC-AUC Curve
- Precision-Recall Curve
- Log Loss (Cross-Entropy Loss)

#### 2.2 Multiclass Classification Metrics
- Confusion Matrix for Multiclass
- Macro, Micro, and Weighted F1 Scores
- Multiclass ROC and AUC
- Hamming Loss

#### 2.3 Imbalanced Dataset Challenges
- Class Imbalance Impact on Metrics
- Adjusted Metrics for Imbalanced Data (e.g., Weighted Precision)

### 3. Evaluation Metrics for Regression Models
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- R-Squared and Adjusted R-Squared
- Explained Variance Score

