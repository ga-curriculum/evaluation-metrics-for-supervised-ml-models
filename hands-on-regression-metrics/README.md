<h1>
  <span class="headline">Evaluation Metrics for Supervised ML Models</span>
  <span class="subhead">Evaluation Metrics for Classification Models</span>
</h1>

**Learning objective:** By the end of this lesson, you will be able to evaluate and summarize the performance of classification models by appropriately using:
- Confusion Matrix
- Accuracy
- Precision, Recall and F1 Score
- ROC-AUC

## Confusion Matrix

The confusion matrix is a performance evaluation tool for classification models. It summarizes the predictions made by a model compared to the actual labels in a tabular format, showing the counts for correctly and incorrectly classified instances. 

### Structure of a Confusion Matrix

|         +/-             | **Predicted Positive** | **Predicted Negative** |
|:----------------------:|:-------------------------:|:-------------------------:|
| **Actual Positive**  | True Positive (TP)     | False Negative (FN)     |
| **Actual Negative**  | False Positive (FP)    | True Negative (TN)      |

### Key Terms

#### True Positive (TP)  
  - Instances where the model correctly predicts the positive class.  
  - Example: A spam email correctly classified as spam.

#### True Negative (TN)  
  - Instances where the model correctly predicts the negative class.  
  - Example: A legitimate email correctly classified as not spam.

### False Positive (FP)
  - Instances where the model incorrectly predicts the positive class.  
  - Example: A legitimate email incorrectly classified as spam (Type I error).

### False Negative (FN)  
  - Instances where the model incorrectly predicts the negative class.  
  - Example: A spam email incorrectly classified as not spam (Type II error).


## Metric # 1: Accuracy
**Accuracy** is one of the simplest and most commonly used metrics for evaluating the performance of a classification model. Accuracy is calculated as the ratio of correctly classified instances (TP + TN) to the total number of instances in the dataset. It provides a quick snapshot of how often the model is right. The formula for Accuracy is:
```
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```
Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **TN (True Negative):** Correctly predicted negative instances.
- **FP (False Positive):** Incorrectly predicted positive instances.
- **FN (False Negative):** Incorrectly predicted negative instances.

#### Example
Suppose ShopSmart is building a model to classify whether an email is **spam (positive)** or **not spam (negative)**. ShopSmart tests the model on a dataset of 100 emails, and the results are as follows:
- **True Positives (TP):** 40 emails correctly classified as spam.
- **True Negatives (TN):** 50 emails correctly classified as not spam.
- **False Positives (FP):** 5 emails incorrectly classified as spam.
- **False Negatives (FN):** 5 emails incorrectly classified as not spam.

The accuracy is calculated as:
```
Accuracy = (TP + TN) / (TP + TN + FP + FN) 
Accuracy = (40 + 50) / (40 + 50 + 5 + 5) 
Accuracy = 90 / 100 = 0.9 = 90%
```

### Advantages of Accuracy
1. **Simplicity:** Easy to understand and compute.
2. **General Applicability:** Works well for balanced datasets.
3. **Single Metric Summary:** Provides an overall view of model performance.

### Limitations of Accuracy
1. **Not Suitable for Imbalanced Datasets:** Accuracy can be misleading when one class dominates the dataset. For example, in a dataset with 95% negative instances, a model that always predicts "negative" would have 95% accuracy but is not useful.
2. **Does Not Differentiate Between Types of Errors:** Treats false positives and false negatives equally, which might not align with real-world requirements.
3. **Can Hide Overfitting:** A high accuracy score on training data compared to test data can indicate overfitting. This means the model has memorized the training data rather than learning generalizable patterns.

### Real-World Applications of Accuracy
- **Quality Control:** In manufacturing, where defect detection needs balanced error costs.
- **Document Classification:** When categorizing documents into different types with similar importance.
- **Basic Image Recognition:** For initial model validation in simple image classification tasks.

### When to Use Accuracy
- **Balanced Datasets:** Accuracy works well when the dataset has an equal distribution of classes.
- **When All Errors Are Equally Costly:** Accuracy is useful when false positives and false negatives have similar impacts.

### Alternatives to Accuracy
When accuracy is not suitable, consider the following metrics:
- **Precision:** Focuses on minimizing false positives.
- **Recall:** Focuses on minimizing false negatives.
- **F1 Score:** Balances precision and recall, especially useful for imbalanced datasets.

### Key Takeaways
1. Accuracy is a straightforward metric to evaluate classification models.
2. It is best suited for balanced datasets and when all types of errors are equally important.
3. It should be complemented with other metrics like precision, recall, or F1 score for imbalanced datasets or when error types matter.

## Metric # 2: Precision, Recall, and F1 Score
### Precision  
Precision measures the proportion of correctly predicted positive observations out of all observations predicted as positive. The formula for precision is:
```
Precision = TP / (TP + FP)
```

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **FP (False Positive):** Instances incorrectly predicted as positive.
 
Precision is useful when the cost of false positives is high, such as in spam detection where incorrectly marking legitimate emails as spam can be problematic.

### Real-World Applications of Precision
- **Spam Detection:** Where marking legitimate emails as spam is costly.
- **Medical Screening:** When false positives lead to unnecessary, expensive tests.
- **Fraud Detection:** Where false accusations can damage customer relationships.

### Recall (_also called Sensitivity or True Positive Rate_)

Recall measures the proportion of correctly predicted positive observations out of all actual positive observations. The formula for recall is:
```
Recall = TP / (TP + FN)
```

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **FN (False Negative):** Instances incorrectly predicted as negative.

Recall is critical when missing positive instances has severe consequences, such as in disease diagnosis where failing to detect a condition can be life-threatening.

### Real-World Applications of Recall
- **Disease Detection:** Where missing a positive case could be life-threatening.
- **Criminal Activity Detection:** When failing to identify suspicious behavior is high-risk.
- **Mechanical Failure Prediction:** Where missing potential equipment failures is costly.

### F1 Score 
The F1 Score is the harmonic mean of Precision and Recall. It balances the trade-off between Precision and Recall, especially useful when the dataset is imbalanced. The formula for F1 score is:
```
F1 Score = 2 * (Precision * Recall) / (Precision + Recall)
```

The F1 Score is ideal when both false positives and false negatives are equally costly, such as in fraud detection.

### Real-World Applications of F1 Score
- **Search Results Ranking:** Balancing relevance and completeness.
- **Content Recommendation:** Finding the right mix of suggested items.
- **Customer Churn Prediction:** Identifying at-risk customers accurately.

### Comparison chart

| Metric      | Focus                                  | Formula                     | Best Use Case                          |
|-------------|----------------------------------------|-----------------------------|----------------------------------------|
| Precision   | Minimizing False Positives             | `TP / (TP + FP)`            | When false positives are costly (e.g., spam detection). |
| Recall      | Minimizing False Negatives             | `TP / (TP + FN)`            | When false negatives are costly (e.g., disease diagnosis). |
| F1 Score    | Balancing Precision and Recall         | `2 * (Precision * Recall) / (Precision + Recall)` | When both false positives and false negatives are important. |

### Key Takeaways
- **Precision** focuses on the accuracy of positive predictions.
- **Recall** ensures that all actual positives are captured.
- **F1 Score** provides a balanced metric when Precision and Recall need to be optimized together.


## Metric # 3: ROC-AUC (Receiver Operating Characteristic - Area Under Curve)
ROC-AUC measures the ability of a classifier to distinguish between classes by plotting the True Positive Rate (TPR) against the False Positive Rate (FPR) at various thresholds. The Area Under Curve (AUC) represents the overall performance of the model. True Positive Rate and False Positive Rate are calculated using the formula:
```
True Positive Rate (TPR) = TP / (TP + FN)
False Positive Rate (FPR) = FP / (FP + TN)
```

### Using ROC-AUC
- The value of Area Under Curve can range from 0 to 1.
- **High AUC** indicates better model performance in distinguishing between classes.
- **Low AUC** suggests that the model may not perform well.
- An AUC of 0.5 indicates that the model has no discriminative power (random guessing).

### Advantages
It is best suited for:
- Comparing classification models across different thresholds.
- Balanced datasets.
- Binary classification models.

### Limitations
- It may provide misleading results for highly imbalanced datasets.
- It does not capture precision explicitly.

### Real-World Applications of ROC-AUC
- **Credit Scoring:** Evaluating risk assessment models.
- **Medical Diagnosis:** Comparing different diagnostic tests.
- **Marketing Campaign Targeting:** Assessing customer response prediction models.

## Comparison of Classification Model Metrics
This table summarizes key classification metrics, their best use cases, limitations, and scales.

| **Metric**| **Best Use**| **Limitation**| **Scale**|
|-----------|-------------|---------------|----------|
| **Accuracy**           | Balanced datasets with equal class distribution.              | Not reliable for imbalanced datasets.                 | 0 to 1 (higher is better) |
| **Precision**          | When false positives are costly (e.g., spam detection).        | Ignores false negatives, leading to incomplete evaluation. | 0 to 1 (higher is better) |
| **Recall (Sensitivity)** | When false negatives are costly (e.g., disease detection).     | Ignores false positives, which can also be critical.   | 0 to 1 (higher is better) |
| **F1 Score**           | Imbalanced datasets, balancing precision and recall.           | May not distinguish well when precision or recall is highly imbalanced. | 0 to 1 (higher is better) |
| **ROC-AUC**            | Comparing models across thresholds for balanced datasets.      | Can be misleading for imbalanced datasets.            | 0 to 1 (higher is better) |

## 🗣️ Discussion Activity: Exploring Classification Metrics

### Scenario
Imagine you are working on a binary classification model to predict whether a customer will churn (1) or not churn (0). Your team has just completed the model's training phase and generated the following metrics from the evaluation process:

| **Metric**       | **Value** |
|-------------------|-----------|
| Accuracy          | 85%       |
| Precision         | 75%       |
| Recall            | 90%       |
| F1 Score          | 82%       |
| ROC-AUC           | 0.88      |

### Discussion Questions
- Based on the metrics provided, what can you infer about the model's performance? Which metric would you prioritize for this task, and why?
- If the cost of a false positive is higher than a false negative, which metric should be given more weight, and why?
- How might you interpret the high recall in the context of customer churn? What could be the trade-offs of this emphasis on recall?
- What does the ROC-AUC score indicate about the model's ability to distinguish between churn and non-churn customers across different thresholds?
- Suggest ways to improve the precision of this model without significantly compromising recall.