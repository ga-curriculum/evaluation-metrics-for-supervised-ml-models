<h1>
  <span class="headline">Evaluation Metrics for Supervised ML Models</span>
  <span class="subhead">Case Study & Discussion</span>
</h1>

# Case Study & Discussion: Evaluating Model Performance

## Learning Objective
By the end of this lesson, students will be able to:
- Apply classification and regression evaluation metrics to real-world datasets.
- Analyze model performance using computed metrics.
- Recommend improvements based on evaluation results.

---

## 🏢 Real-World Scenario
Imagine you are a data scientist at a healthcare company developing two models:
1. A **classification model** to detect whether a tumor is malignant or benign.
2. A **regression model** to predict patient recovery time after surgery.

Your task is to evaluate both models and determine if they meet business requirements.

---

## 🔎 **Case Study: Classification Model (Tumor Detection)**
You are given a dataset with tumor characteristics and a binary label (`1 = Malignant`, `0 = Benign`). The model’s predictions are:

### **Predicted vs. Actual Labels**
```python
import numpy as np
from sklearn.metrics import classification_report

# True labels
y_true = np.array([1, 0, 1, 1, 0, 1, 0, 0, 1, 0])

# Model predictions
y_pred = np.array([1, 0, 1, 0, 0, 1, 1, 0, 1, 0])

print("Classification Report:")
print(classification_report(y_true, y_pred))
```

### **Discussion Questions**
- What metric (accuracy, precision, recall, or F1-score) is most important in this scenario?
- How would you improve this model’s performance?

---

## 📈 **Case Study: Regression Model (Recovery Time Prediction)**
Your team has built a model to predict patient recovery time (in days). The actual vs. predicted values are:

```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

# True recovery times
y_true = np.array([10, 12, 15, 14, 18, 20, 25, 22, 30, 28])

# Model predictions
y_pred = np.array([9, 14, 14, 15, 19, 18, 24, 23, 29, 27])

mae = mean_absolute_error(y_true, y_pred)
mse = mean_squared_error(y_true, y_pred)
rmse = np.sqrt(mse)
r2 = r2_score(y_true, y_pred)

print(f"Mean Absolute Error (MAE): {mae:.2f}")
print(f"Mean Squared Error (MSE): {mse:.2f}")
print(f"Root Mean Squared Error (RMSE): {rmse:.2f}")
print(f"R-squared (R²): {r2:.2f}")
```

### **Discussion Questions**
- Is RMSE a good measure for recovery time prediction? Why or why not?
- How would you adjust the model to improve its predictive accuracy?

---

## 💡 **Key Takeaways**
- Different evaluation metrics highlight different aspects of model performance.
- The best metric depends on the **business impact** and **data characteristics**.
- Always interpret metrics in context before making adjustments.

---

**Next Steps**: Now that we’ve analyzed model evaluation in real-world cases, let’s explore techniques to improve model performance.
