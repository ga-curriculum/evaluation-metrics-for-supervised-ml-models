
### **Precision, Recall, and F1 Score**

---

#### **1. Precision**

**Definition**:  
Precision measures the proportion of correctly predicted positive observations out of all observations predicted as positive.

**Formula**:  
```
Precision = TP / (TP + FP)
```

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **FP (False Positive):** Instances incorrectly predicted as positive.

**Use Case**:  
Precision is useful when the cost of false positives is high, such as in spam detection, where incorrectly marking legitimate emails as spam can be problematic.

**Example**:  
If a model predicts 100 emails as spam, and 80 of them are actually spam, then:
- **TP = 80**, **FP = 20**
- Precision = 80 / (80 + 20) = 0.8 = 80%

---

#### **2. Recall (Sensitivity or True Positive Rate)**

**Definition**:  
Recall measures the proportion of correctly predicted positive observations out of all actual positive observations.

**Formula**:  
```
Recall = TP / (TP + FN)
```

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **FN (False Negative):** Instances incorrectly predicted as negative.

**Use Case**:  
Recall is critical when missing positive instances has severe consequences, such as in disease diagnosis, where failing to detect a condition can be life-threatening.

**Example**:  
If there are 100 spam emails and the model correctly identifies 80 of them, but misses 20:
- **TP = 80**, **FN = 20**
- Recall = 80 / (80 + 20) = 0.8 = 80%

---

#### **3. F1 Score**

**Definition**:  
The F1 Score is the harmonic mean of Precision and Recall. It balances the trade-off between Precision and Recall, especially useful when the dataset is imbalanced.

**Formula**:  
```
F1 Score = 2 * (Precision * Recall) / (Precision + Recall)
```

**Use Case**:  
The F1 Score is ideal when both false positives and false negatives are equally costly, such as in fraud detection.

**Example**:  
If Precision = 80% and Recall = 70%, then:
- F1 Score = 2 * (0.8 * 0.7) / (0.8 + 0.7) = 0.746 = 74.6%

---

### **Comparison Table**

| Metric      | Focus                                  | Formula                     | Best Use Case                          |
|-------------|----------------------------------------|-----------------------------|----------------------------------------|
| Precision   | Minimizing False Positives             | `TP / (TP + FP)`            | When false positives are costly (e.g., spam detection). |
| Recall      | Minimizing False Negatives             | `TP / (TP + FN)`            | When false negatives are costly (e.g., disease diagnosis). |
| F1 Score    | Balancing Precision and Recall         | `2 * (Precision * Recall) / (Precision + Recall)` | When both false positives and false negatives are important. |

---

### **Key Takeaways**
- **Precision** focuses on the accuracy of positive predictions.
- **Recall** ensures that all actual positives are captured.
- **F1 Score** provides a balanced metric when Precision and Recall need to be optimized together.
