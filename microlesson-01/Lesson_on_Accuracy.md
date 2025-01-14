### **Lesson on Accuracy**

---

#### **Definition**
**Accuracy** is one of the simplest and most commonly used metrics for evaluating the performance of a classification model. It measures the proportion of correctly classified instances (both true positives and true negatives) out of the total number of predictions.

---

#### **Formula**
The formula for **Accuracy** is:

\[
\text{Accuracy} = \frac{\text{True Positives (TP)} + \text{True Negatives (TN)}}{\text{True Positives (TP)} + \text{True Negatives (TN)} + \text{False Positives (FP)} + \text{False Negatives (FN)}}
\]

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **TN (True Negative):** Correctly predicted negative instances.
- **FP (False Positive):** Incorrectly predicted positive instances.
- **FN (False Negative):** Incorrectly predicted negative instances.

---

#### **How It Works**
Accuracy is calculated as the ratio of correctly classified instances (TP + TN) to the total number of instances in the dataset. It provides a quick snapshot of how often the model is right.

---

#### **Example**
Suppose you are building a model to classify whether an email is **spam (positive)** or **not spam (negative)**. You test the model on a dataset of 100 emails, and the results are as follows:
- **True Positives (TP):** 40 emails correctly classified as spam.
- **True Negatives (TN):** 50 emails correctly classified as not spam.
- **False Positives (FP):** 5 emails incorrectly classified as spam.
- **False Negatives (FN):** 5 emails incorrectly classified as not spam.

The accuracy is calculated as:

\[
\text{Accuracy} = \frac{\text{TP} + \text{TN}}{\text{TP} + \text{TN} + \text{FP} + \text{FN}} = \frac{40 + 50}{40 + 50 + 5 + 5} = \frac{90}{100} = 0.9 = 90\%
\]

---

#### **Advantages of Accuracy**
1. **Simplicity:** Easy to understand and compute.
2. **General Applicability:** Works well for balanced datasets.
3. **Single Metric Summary:** Provides an overall view of model performance.

---

#### **Limitations of Accuracy**
1. **Not Suitable for Imbalanced Datasets:** Accuracy can be misleading when one class dominates the dataset.
   - Example: In a dataset with 95% negative instances, a model that always predicts "negative" would have 95% accuracy but is not useful.
2. **Does Not Differentiate Between Types of Errors:** Treats false positives and false negatives equally, which might not align with real-world requirements.

---

#### **When to Use Accuracy**
- **Balanced Datasets:** Accuracy works well when the dataset has an equal distribution of classes.
- **When All Errors Are Equally Costly:** Accuracy is useful when false positives and false negatives have similar impacts.

---

#### **Alternatives to Accuracy**
When accuracy is not suitable, consider the following metrics:
- **Precision:** Focuses on minimizing false positives.
- **Recall:** Focuses on minimizing false negatives.
- **F1 Score:** Balances precision and recall, especially useful for imbalanced datasets.

---

#### **Key Takeaways**
1. Accuracy is a straightforward metric to evaluate classification models.
2. It is best suited for balanced datasets and when all types of errors are equally important.
3. It should be complemented with other metrics like precision, recall, or F1 score for imbalanced datasets or when error types matter.
