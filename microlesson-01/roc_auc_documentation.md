
## ROC-AUC (Receiver Operating Characteristic - Area Under Curve)

**Definition**:  
ROC-AUC measures the ability of a classifier to distinguish between classes by plotting the True Positive Rate (TPR) against the False Positive Rate (FPR) at various thresholds. The Area Under Curve (AUC) represents the overall performance of the model.

---

### Formula:

The formulas for **True Positive Rate (TPR)** and **False Positive Rate (FPR)** are:

- **True Positive Rate (TPR):**
  $$ \text{TPR} = \frac{\text{TP}}{\text{TP} + \text{FN}} $$

- **False Positive Rate (FPR):**
  $$ \text{FPR} = \frac{\text{FP}}{\text{FP} + \text{TN}} $$


Where:
- **TPR**: True Positive Rate (Sensitivity)
- **FPR**: False Positive Rate

---

### Best Use:
- Comparing classification models across different thresholds.
- Suitable for balanced datasets.

---

### Limitations:
- May provide misleading results for highly imbalanced datasets.
- Does not capture precision explicitly.

---

### Scale:
- **Range**: 0 to 1 (Higher is better)
  - AUC = 1: Perfect classifier.
  - AUC = 0.5: No discriminative power (random guessing).

---

### Example:

Imagine you are building a binary classification model to predict whether a tumor is malignant (1) or benign (0).  
Your test set has the following actual labels and predicted probabilities:

| **True Label** | **Predicted Probability** |
|----------------|----------------------------|
| 1              | 0.92                       |
| 0              | 0.10                       |
| 1              | 0.85                       |
| 0              | 0.40                       |
| 1              | 0.76                       |

Steps:
1. Sort predictions by probability and calculate True Positive Rate (TPR) and False Positive Rate (FPR) at various thresholds.
2. Plot TPR against FPR to generate the ROC curve.
3. Calculate the area under the curve (AUC).  
   For this example, the AUC might be **0.93**, indicating that the model has a high ability to distinguish between malignant and benign cases.

---

### Key Points:
- **High AUC** indicates better model performance in distinguishing between classes.
- **Low AUC** suggests that the model may not perform well.
- Useful for assessing binary classification models.
