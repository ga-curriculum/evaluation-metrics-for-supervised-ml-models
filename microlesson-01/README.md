<h1>
  <span class="headline">[Evaluation Metrics for Supervised ML Models]</span>
  <span class="subhead"> Model Performance Across Regression & Classification Tasks </span>
</h1>

   
  ### Table of Contents

### [I. Introduction to Machine Learning Workflow](#i-introduction-to-machine-learning-workflow)  
- **[A. Importance of the ML Workflow](#a-importance-of-the-ml-workflow)**  
- **[B. Discussion: Understanding the Importance of the ML Workflow](#b-discussion-understanding-the-importance-of-the-ml-workflow)**  

### [II. Key Steps in the Machine Learning Workflow](#ii-key-steps-in-the-machine-learning-workflow)  
- **[A. Problem Definition](#a-problem-definition)**  
  - [1. Key Elements of Problem Definition](#1-key-elements-of-problem-definition)  
  - [2. Questions to Ask During Problem Definition](#2-questions-to-ask-during-problem-definition)  
  - [3. Example: Customer Churn Prediction](#3-example-customer-churn-prediction)  
  - [4. Importance of Proper Problem Definition](#4-importance-of-proper-problem-definition)  

### [III. Data Collection](#iii-data-collection)  
- **[A. Steps in Data Collection](#a-steps-in-data-collection)**  
- **[B. Challenges in Data Collection](#b-challenges-in-data-collection)**  
- **[C. Best Practices for Data Collection](#c-best-practices-for-data-collection)**  
- **[D. Activity: Evaluating and Improving Data Collection](#d-activity-evaluating-and-improving-data-collection)**  
- **[E. Discussion](#e-discussion)**  

### [IV. Data Preprocessing](#iv-data-preprocessing)  
- **[A. Key Steps in Data Preprocessing](#a-key-steps-in-data-preprocessing)**  
- **[B. Challenges in Data Preprocessing](#b-challenges-in-data-preprocessing)**  
- **[C. Best Practices for Data Preprocessing](#c-best-practices-for-data-preprocessing)**  

### [V. Exploratory Data Analysis (EDA)](#v-exploratory-data-analysis-eda)  
- **[A. Goals of EDA](#a-goals-of-eda)**  
- **[B. Key Steps in Exploratory Data Analysis](#b-key-steps-in-exploratory-data-analysis)**  
  - [1. Univariate Analysis](#1-univariate-analysis)  
  - [2. Bivariate Analysis](#2-bivariate-analysis)  
  - [3. Multivariate Analysis](#3-multivariate-analysis)  
- **[C. Common Techniques in EDA](#c-common-techniques-in-eda)**  
- **[D. Feature Engineering](#d-feature-engineering)**  
- **[E. Activity: Applying Exploratory Data Analysis](#e-activity-applying-exploratory-data-analysis)**  

### [VI. Bias, Variance, and Bias-Variance Tradeoff](#vi-bias-variance-and-bias-variance-tradeoff)  
- **[A. Understanding Bias and Variance](#a-understanding-bias-and-variance)**  
- **[B. Detecting Bias-Variance Issues](#b-detecting-bias-variance-issues)**  
- **[C. Addressing the Tradeoff](#c-addressing-the-tradeoff)**  

### [VII. Train-Test Splitting](#vii-train-test-splitting)  
- **[A. Key Concepts](#a-key-concepts)**  
- **[B. Best Practices](#b-best-practices)**  

### [VIII. Cross Validation](#viii-cross-validation)  
- **[A. Step-by-Step Process](#a-step-by-step-process)**  
- **[B. Example Illustration](#b-example-illustration)**  
- **[C. Key Considerations](#c-key-considerations)**  
- **[D. Advantages of Cross-Validation](#d-advantages-of-cross-validation)**  

### [IX. Breaking Down a Problem to Identify Challenges](#ix-breaking-down-a-problem-to-identify-challenges)  
- **[A. Addressing Key Machine Learning Challenges](#a-addressing-key-machine-learning-challenges)**  
- **[B. Examples of Challenges in ML Projects](#b-examples-of-challenges-in-ml-projects)**  
- **[C. Discussion: Ways to Address Challenges in Accuracy, Latency, and Cost](#c-discussion-ways-to-address-challenges-in-accuracy-latency-and-cost)**  
- **[D. Activity: Proposing Solutions for Real-World ML Challenges](#d-activity-proposing-solutions-for-real-world-ml-challenges)**  
- **[E. Conclusion](#e-conclusion)**  


## Learning Objectives  
By the end of this lesson, students will be able to:  
- Explain the importance of evaluating machine learning models, highlighting their role in improving predictive performance and decision-making.  
- Identify key metrics for evaluating both classification and regression tasks, such as accuracy, precision, recall, F1-score, mean squared error, and R-squared.  
- Analyze machine learning tasks and datasets to determine the most appropriate evaluation metrics for the context.  
- Interpret evaluation metrics to assess the performance of supervised machine learning models in real-world applications.  
- Apply foundational concepts of evaluation to critique and improve supervised ML models effectively.   

---

## I. Introduction to Model Evaluation (10 Mins)  

Model evaluation is the process of assessing how well a machine learning model performs on unseen data. It is a crucial step in machine learning that helps determine whether the model is suitable for deployment or requires further tuning.

---

### **A. Purpose of Model Evaluation**


#### **1. Assess Performance**  
The primary purpose of model evaluation is to measure the model's performance using relevant metrics. For classification, metrics like accuracy, precision, and recall are used, while regression models often use mean squared error (MSE) or mean absolute error (MAE). Performance evaluation helps determine whether the model meets the task's requirements.

**ShopSmart Example:**  
ShopSmart evaluates the *Personalized Recommendations* feature by tracking metrics like click-through rate (CTR). For instance, if users viewing "Winter Jackets" are clicking on 35% of recommendations for related products like "Woolen Scarves," the system’s recommendation model is deemed successful.


#### **2. Generalization**  
Generalization measures how well a model performs on unseen or new data. A model should not only perform well on the training data but also generalize effectively to diverse datasets. Techniques such as cross-validation or testing on holdout data are used to evaluate generalization.

**ShopSmart Example:**  
The *Price Alerts* feature is tested on various product categories to ensure it works for diverse user needs. For example, if a user tracking smartphones gets an alert for a price drop, and another user tracking groceries receives similar timely notifications, it confirms the system generalizes well across product types.


#### **3. Compare Models**  
Model evaluation helps compare multiple algorithms or versions to identify the best-performing one. Using consistent metrics, such as F1-score or RMSE, ensures a fair comparison, enabling the selection of the most effective model for deployment.

**ShopSmart Example:**  
ShopSmart tests two algorithms for *Spending Insights*: one using historical spending trends and another employing real-time budgeting. If the second model helps users reduce overspending by 20% compared to the first, it is chosen for deployment as it better addresses user needs.


#### **4. Improve Decision-Making**  
The ultimate goal of model evaluation is to improve decision-making by ensuring the model is reliable and produces actionable results. A well-evaluated model enables businesses or users to make data-driven decisions with confidence.

**ShopSmart Example:**  
The *Spending Insights* feature helps users make better decisions by providing actionable insights. For instance, if a user’s monthly report highlights overspending on luxury items and suggests reducing purchases in that category, the model supports smarter budgeting and financial planning.


#### **5. Discussion:Importance of Model Evalution**
ShopSmart's improper model evaluation caused misaligned customer segmentation, leading to irrelevant offers, a flawed fraud detection model missing fraudulent transactions, and a poorly-performing recommendation system. Customers faced dissatisfaction and distrust, while the business suffered financial losses and reputational damage. Robust metrics like Silhouette Score and AUC-ROC could have prevented these issues.

---

## II. Evaluation Metrics for Classification Models (35 Mins)


## A.**Confusion Matrix**

The confusion matrix is a performance evaluation tool for classification models. It summarizes the predictions made by a model compared to the actual labels in a tabular format, showing the counts for correctly and incorrectly classified instances. 

### **Structure of a Confusion Matrix**

|         +/-             | **Predicted Positive** | **Predicted Negative** |
|----------------------|-------------------------|-------------------------|
| **Actual Positive**  | True Positive (TP)     | False Negative (FN)     |
| **Actual Negative**  | False Positive (FP)    | True Negative (TN)      |



### 1 **Key Terms in the Confusion Matrix**

   - **True Positive (TP)**:  
   - Instances where the model correctly predicts the positive class.  
   - Example: A spam email correctly classified as spam.

   - **True Negative (TN)**:  
   - Instances where the model correctly predicts the negative class.  
   - Example: A legitimate email correctly classified as not spam.

   - **False Positive (FP)**:  
   - Instances where the model incorrectly predicts the positive class.  
   - Example: A legitimate email incorrectly classified as spam (Type I error).

   - **False Negative (FN)**:  
   - Instances where the model incorrectly predicts the negative class.  
   - Example: A spam email incorrectly classified as not spam (Type II error).


---

**B Accuracy Metric**

**1. How it Works**

**Accuracy** is one of the simplest and most commonly used metrics for evaluating the performance of a classification model. It measures the proportion of correctly classified instances (both true positives and true negatives) out of the total number of predictions.


**2. Formula**
The formula for **Accuracy** is:

Accuracy = (TP + TN) / (TP + TN + FP + FN)

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **TN (True Negative):** Correctly predicted negative instances.
- **FP (False Positive):** Incorrectly predicted positive instances.
- **FN (False Negative):** Incorrectly predicted negative instances.

 **3. How It Works**
Accuracy is calculated as the ratio of correctly classified instances (TP + TN) to the total number of instances in the dataset. It provides a quick snapshot of how often the model is right.


 **4. Example**
Suppose ShopSmart is building a model to classify whether an email is **spam (positive)** or **not spam (negative)**. ShopSmart tests the model on a dataset of 100 emails, and the results are as follows:
- **True Positives (TP):** 40 emails correctly classified as spam.
- **True Negatives (TN):** 50 emails correctly classified as not spam.
- **False Positives (FP):** 5 emails incorrectly classified as spam.
- **False Negatives (FN):** 5 emails incorrectly classified as not spam.

The accuracy is calculated as:
Accuracy = (TP + TN) / (TP + TN + FP + FN) Accuracy = (40 + 50) / (40 + 50 + 5 + 5) Accuracy = 90 / 100 = 0.9 = 90%

 **5. Advantages of Accuracy**
1. **Simplicity:** Easy to understand and compute.
2. **General Applicability:** Works well for balanced datasets.
3. **Single Metric Summary:** Provides an overall view of model performance.


 **6 Limitations of Accuracy**
1. **Not Suitable for Imbalanced Datasets:** Accuracy can be misleading when one class dominates the dataset.
   - Example: In a dataset with 95% negative instances, a model that always predicts "negative" would have 95% accuracy but is not useful.
2. **Does Not Differentiate Between Types of Errors:** Treats false positives and false negatives equally, which might not align with real-world requirements.


**7. When to Use Accuracy**
- **Balanced Datasets:** Accuracy works well when the dataset has an equal distribution of classes.
- **When All Errors Are Equally Costly:** Accuracy is useful when false positives and false negatives have similar impacts.


**8. Alternatives to Accuracy**
When accuracy is not suitable, consider the following metrics:
- **Precision:** Focuses on minimizing false positives.
- **Recall:** Focuses on minimizing false negatives.
- **F1 Score:** Balances precision and recall, especially useful for imbalanced datasets.


**9. Key Takeaways**
1. Accuracy is a straightforward metric to evaluate classification models.
2. It is best suited for balanced datasets and when all types of errors are equally important.
3. It should be complemented with other metrics like precision, recall, or F1 score for imbalanced datasets or when error types matter.

---

**C. Precision, Recall, and F1 Score**


#### **1. Precision**
  
Precision measures the proportion of correctly predicted positive observations out of all observations predicted as positive.

- **Formula**:  
```
Precision = TP / (TP + FP)
```

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **FP (False Positive):** Instances incorrectly predicted as positive.

- **Use Case**:  
Precision is useful when the cost of false positives is high, such as in spam detection, where incorrectly marking legitimate emails as spam can be problematic.

-**Example**:  
If a model predicts 100 emails as spam, and 80 of them are actually spam, then:
- **TP = 80**, **FP = 20**
- Precision = 80 / (80 + 20) = 0.8 = 80%

---

#### **2. Recall (Sensitivity or True Positive Rate)**

Recall measures the proportion of correctly predicted positive observations out of all actual positive observations.

- **Formula**:  
```
Recall = TP / (TP + FN)
```

Where:
- **TP (True Positive):** Correctly predicted positive instances.
- **FN (False Negative):** Instances incorrectly predicted as negative.

- **Use Case**:  
Recall is critical when missing positive instances has severe consequences, such as in disease diagnosis, where failing to detect a condition can be life-threatening.

- **Example**:  
If there are 100 spam emails and the model correctly identifies 80 of them, but misses 20:
- **TP = 80**, **FN = 20**
- Recall = 80 / (80 + 20) = 0.8 = 80%

---

#### **3. F1 Score**

**Definition**:  
The F1 Score is the harmonic mean of Precision and Recall. It balances the trade-off between Precision and Recall, especially useful when the dataset is imbalanced.

- **Formula**:  
```
F1 Score = 2 * (Precision * Recall) / (Precision + Recall)
```

- **Use Case**:  
The F1 Score is ideal when both false positives and false negatives are equally costly, such as in fraud detection.

- **Example**:  
If Precision = 80% and Recall = 70%, then:
- F1 Score = 2 * (0.8 * 0.7) / (0.8 + 0.7) = 0.746 = 74.6%

---

#### **4. Comparison Table**

| Metric      | Focus                                  | Formula                     | Best Use Case                          |
|-------------|----------------------------------------|-----------------------------|----------------------------------------|
| Precision   | Minimizing False Positives             | `TP / (TP + FP)`            | When false positives are costly (e.g., spam detection). |
| Recall      | Minimizing False Negatives             | `TP / (TP + FN)`            | When false negatives are costly (e.g., disease diagnosis). |
| F1 Score    | Balancing Precision and Recall         | `2 * (Precision * Recall) / (Precision + Recall)` | When both false positives and false negatives are important. |

---

-  **Key Takeaways**
- **Precision** focuses on the accuracy of positive predictions.
- **Recall** ensures that all actual positives are captured.
- **F1 Score** provides a balanced metric when Precision and Recall need to be optimized together.

---

#### D. ROC-AUC (Receiver Operating Characteristic - Area Under Curve)

ROC-AUC measures the ability of a classifier to distinguish between classes by plotting the True Positive Rate (TPR) against the False Positive Rate (FPR) at various thresholds. The Area Under Curve (AUC) represents the overall performance of the model.

#### 1 Formula:

The formulas for **True Positive Rate (TPR)** and **False Positive Rate (FPR)** are:

- **True Positive Rate (TPR):**
    TPR = TP / (TP + FN)

- **False Positive Rate (FPR):**
    FPR = FP / (FP + TN)

Where:
- **TPR**: True Positive Rate (Sensitivity)
- **FPR**: False Positive Rate



#### 2 Best Use:
- Comparing classification models across different thresholds.
- Suitable for balanced datasets.



#### 3 Limitations:
- May provide misleading results for highly imbalanced datasets.
- Does not capture precision explicitly.



#### 4 Scale:
- **Range**: 0 to 1 (Higher is better)
  - AUC = 1: Perfect classifier.
  - AUC = 0.5: No discriminative power (random guessing).


#### 5 Key Points:
- **High AUC** indicates better model performance in distinguishing between classes.
- **Low AUC** suggests that the model may not perform well.
- Useful for assessing binary classification models.


#### 6 Limitations:
This table summarizes key classification metrics, their best use cases, limitations, and scales.

| **Metric**             | **Best Use**                                                    | **Limitation**                                          | **Scale**                 |
|-------------------------|----------------------------------------------------------------|--------------------------------------------------------|---------------------------|
| **Accuracy**           | Balanced datasets with equal class distribution.              | Not reliable for imbalanced datasets.                 | 0 to 1 (higher is better) |
| **Precision**          | When false positives are costly (e.g., spam detection).        | Ignores false negatives, leading to incomplete evaluation. | 0 to 1 (higher is better) |
| **Recall (Sensitivity)** | When false negatives are costly (e.g., disease detection).     | Ignores false positives, which can also be critical.   | 0 to 1 (higher is better) |
| **F1 Score**           | Imbalanced datasets, balancing precision and recall.           | May not distinguish well when precision or recall is highly imbalanced. | 0 to 1 (higher is better) |
| **ROC-AUC**            | Comparing models across thresholds for balanced datasets.      | Can be misleading for imbalanced datasets.            | 0 to 1 (higher is better) |

- **Exploring Classification Metrics**

- **Scenario Description:** Imagine you are working on a binary classification model to predict whether a customer will churn (1) or not churn (0). Your team has just completed the model's training phase and generated the following metrics from the evaluation process:

  | **Metric**       | **Value** |
  |-------------------|-----------|
  | Accuracy          | 85%       |
  | Precision         | 75%       |
  | Recall            | 90%       |
  | F1 Score          | 82%       |
  | ROC-AUC           | 0.88      |

- **Discussion Questions:**
  - Based on the metrics provided, what can you infer about the model's performance? Which metric would you prioritize for this task, and why?
  - If the cost of a false positive is higher than a false negative, which metric should be given more weight, and why?
  - How might you interpret the high recall in the context of customer churn? What could be the trade-offs of this emphasis on recall?
  - What does the ROC-AUC score indicate about the model's ability to distinguish between churn and non-churn customers across different thresholds?
  - Suggest ways to improve the precision of this model without significantly compromising recall.

---

### III. Evaluation Metrics for Regression Models (35 Mins)
Regression tasks involve predicting continuous values. Metrics to evaluate regression models include:

 **A. Mean Absolute Error (MAE)**

 **1 Definition**
The **Mean Absolute Error (MAE)** is a commonly used metric for evaluating the performance of regression models. It calculates the average absolute difference between the predicted values and the actual values.

The formula for MAE is:

MAE = (1/n) * Σ |y_i - ŷ_i|


 Where:
 
 n: The total number of data points.

 y_i: The actual value.

 ŷ_i: The predicted value.
 
 **2. Key Characteristics**
- **Range**: MAE is always non-negative (\( MAE \geq 0 \)). A value of 0 indicates perfect predictions.
- **Units**: The error is expressed in the same units as the target variable.
- **Sensitivity**: MAE treats all errors equally, without emphasizing large or small errors.

**3. Advantages**
- Easy to understand and interpret.
- Not overly sensitive to outliers compared to metrics like Mean Squared Error (MSE).

 **4. Limitations**
- MAE does not penalize large errors more heavily than small ones, which might be undesirable in some cases.
- It may not capture the variability of errors as effectively as some other metrics.

**5. Use Cases**
- Ideal for applications where interpretability of error magnitude is crucial.
- Suitable when all prediction errors should be treated equally, regardless of size.

---

- **B. (Mean Squared Error (MSE)**
  

**1. Definition**
The **Mean Squared Error (MSE)** is a regression evaluation metric that measures the average of the squared differences between the predicted values and the actual values. It is widely used in regression analysis and machine learning to evaluate the performance of models.

The formula for MSE is:

MSE = (1/n) * Σ (y_i - ŷ_i)^2

Where:
- **n**: The total number of data points.
- **y_i**: The actual value.
- **ŷ_i**: The predicted value.

**2. Key Characteristics**
- **Range**: MSE ≥ 0, with 0 indicating perfect predictions.
- **Penalization**: Larger errors are penalized more heavily because they are squared.
- **Units**: The error is expressed in squared units of the target variable.

**3. Advantages**
1. Sensitive to large errors, making it useful when avoiding significant deviations is crucial.
2. Differentiable, making it ideal for optimization in machine learning algorithms.

**4.  Limitations**
1. Not robust to outliers, as large errors disproportionately affect the MSE value.
2. Difficult to interpret due to its squared units.

---

- **C Root Mean Squared Error (RMSE)**

Root Mean Squared Error (RMSE) is one of the most commonly used metrics for evaluating the performance of regression models. It measures the average magnitude of errors between predicted values and actual values, providing insights into how well a model predicts continuous outcomes.


**1.Formula**
RMSE = sqrt( (1/n) * Σ(yᵢ - ŷᵢ)² )

Where:
- yᵢ: Actual value
- ŷᵢ: Predicted value
- n: Total number of data points



**2. Key Characteristics** 
- **Range:** RMSE ranges from 0 to infinity, where lower values indicate better model performance.
- **Impact of Outliers:** RMSE is strongly influenced by outliers as it squares the errors before averaging them.
- **Units:** RMSE has the same unit as the dependent variable, making it interpretable in the context of the data.



**3. Advantages**
1. Provides a direct interpretation of error magnitude.
2. Useful for comparing different regression models.



**4. Limitations**
1. Strongly influenced by outliers due to squaring of errors.
2. Does not provide information about the direction of errors (over or underestimation).



- **Example Calculation**
Consider a ShopSmart has a dataset with the following actual and predicted values:

| Actual Value (yᵢ)       | Predicted Value (ŷᵢ)          |
|--------------------------|-------------------------------|
| 3.0                      | 2.8                           |
| 4.5                      | 4.2                           |
| 5.0                      | 5.5                           |
| 6.0                      | 6.8                           |


1. Calculate the squared differences:
   ((3.0 - 2.8)^2 = 0.04)
   ((4.5 - 4.2)^2 = 0.09)
   ((5.0 - 5.5)^2 = 0.25)
   ((6.0 - 6.8)^2 = 0.64)

2. Compute the mean of squared differences:
   ((0.04 + 0.09 + 0.25 + 0.64) / 4 = 0.255)

3. Take the square root:
   (sqrt{0.255} approx 0.505)

The RMSE is approximately 0.505.

---

#### **D. R-Squared**

 Overview
R-Squared (also called the coefficient of determination) is a statistical metric used to evaluate the goodness of fit of a regression model. It indicates how well the independent variables explain the variability of the dependent variable in the model.

**1. Definition** 
R-Squared represents the proportion of the variance in the dependent variable that is predictable from the independent variables.


**2. Formula**
R² = 1 - (SS_res / SS_tot)

Where:
- SS_res: Residual sum of squares (sum of squared differences between actual and predicted values)
- SS_tot: Total sum of squares (sum of squared differences between actual values and the mean of the actual values)

**3. Characteristics**
- **Range:** 0 to 1, where 1 indicates a perfect fit.
- **Interpretation:** Higher values suggest a better model fit.


**4.Key Characteristics**
- **Explained Variance:** R-Squared shows the proportion of the dependent variable's variance explained by the model.
- **Simplicity:** It is straightforward to calculate and interpret.



**5 Use Cases**
- Evaluating the performance of regression models.
- Comparing multiple models to identify the one with the best fit.

#### Example Calculations

#### Example 1: Simple Linear Regression
Consider a regression model where:
- Total Sum of Squares (SS_tot) = 200
- Residual Sum of Squares (SS_res) = 50

The R-Squared value is calculated as:
R² = 1 - (SS_res / SS_tot)
R² = 1 - (50 / 200) = 0.75

This indicates that 75% of the variance in the dependent variable is explained by the independent variables.

#### Example 2: Multiple Linear Regression
In a multiple regression model:
- Total Sum of Squares (SS_tot) = 300
- Residual Sum of Squares (SS_res) = 120

The R-Squared value is calculated as:
R² = 1 - (SS_res / SS_tot)
R² = 1 - (120 / 300) = 0.6

Here, 60% of the variance in the dependent variable is explained by the model. This result may suggest that additional variables or interactions could improve the model fit.

---


| Metric Name             | Best Use                                                                                      | Limitation                                                                                   | Scale                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Mean Absolute Error (MAE) | When interpretability is important and absolute errors are meaningful.                         | Less sensitive to outliers compared to other metrics.                                         | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| Mean Squared Error (MSE) | When large errors should be penalized more significantly than smaller ones.                     | Sensitive to outliers due to the squaring of errors.                                           | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| Root Mean Squared Error (RMSE) | When error magnitude should be in the same units as the dependent variable.                 | More challenging to interpret compared to MAE and affected by outliers.                     | 0 to ∞ (lower is better, 0 indicates perfect accuracy).                                       |
| R-Squared               | To evaluate the overall fit of the model and how well it explains variance.                    | Does not indicate how well the model performs on unseen data.                                  | 0 to 1 (1 indicates the model explains all variance; negative values possible for poor models). |

### IV.  Exercises and Discussions (10 Mins)

- **Classification Metrics Exercise**

#### **Dataset**

Below is a dataset containing **predicted labels**, **actual labels**, and **probabilities** for a binary classification task.

| **Sample ID** | **Predicted Label** | **Actual Label** | **Probability (Positive Class)** |
|---------------|----------------------|------------------|-----------------------------------|
| 1             | 1                   | 1                | 0.85                              |
| 2             | 0                   | 0                | 0.20                              |
| 3             | 1                   | 1                | 0.78                              |
| 4             | 1                   | 0                | 0.65                              |
| 5             | 0                   | 0                | 0.10                              |
| 6             | 1                   | 1                | 0.92                              |
| 7             | 0                   | 1                | 0.30                              |
| 8             | 0                   | 0                | 0.15                              |
| 9             | 1                   | 1                | 0.88                              |
| 10            | 0                   | 0                | 0.05                              |

---

#### **Questions**

#### **1. Confusion Matrix**
- Construct a confusion matrix using the predicted and actual labels and calculate Precission , RecalL and F-1 Score
- Identify the following:
  - True Positives (TP)
  - True Negatives (TN)
  - False Positives (FP)
  - False Negatives (FN)

---

#### **Expected Learning Outcomes**
- Understand and calculate classification metrics (Accuracy, Precision, Recall, F1-Score).

---

#### **B : Interpreting Regression Metrics**

- **Scenario Description:** Imagine you are building a regression model to predict house prices in a metropolitan area. After training the model, you obtain the following metrics:

  | **Metric**            | **Value**   |
  |------------------------|-------------|
  | Mean Absolute Error (MAE)  | $3,500     |
  | Mean Squared Error (MSE)   | $20,000,000 |
  | Root Mean Squared Error (RMSE) | $4,472     |
  | R-Squared              | 0.85        |

- **Discussion Questions:**
  - What does the Mean Absolute Error (MAE) tell you about the average error magnitude, and why might this be important for your stakeholders?
  - The Mean Squared Error (MSE) is significantly larger than the MAE. What does this indicate about the presence of outliers in your data?
  - Why is the Root Mean Squared Error (RMSE) a useful metric in this scenario? How does its interpretation differ from MAE and MSE?
  - With an R-Squared value of 0.85, how well is the model explaining the variance in house prices? What might this indicate about features not included in the model?
  - Based on these metrics, what steps would you take to improve the model's performance? Consider data preprocessing, feature engineering, or adjustments to the model itself.

- **Objective:** Students will analyze the provided regression metrics, interpret their implications, and suggest actionable steps for improving the model's performance based on the context.


- #### ** ShopSmart Examples**

- **MAE Example**:  
ShopSmart uses MAE to evaluate its sales prediction model. If the predicted daily revenue differs from the actual revenue by an average of $500, MAE provides a clear understanding of the average prediction error, helping refine revenue forecasts.

- **MSE Example**:  
ShopSmart applies MSE to emphasize large errors in predicting product demand. For example, overestimating demand for a product by 1,000 units significantly impacts inventory management, and MSE highlights such errors.

- **RMSE Example**:  
ShopSmart uses RMSE to assess its recommendation system's performance. If RMSE for predicting user spending patterns is $300, it provides an error magnitude in dollar terms, offering actionable insights.

- **R-Squared Example**:  
ShopSmart evaluates the fit of its seasonal sales prediction model using R-Squared. If the model explains 85% of the variance in sales, it shows how well the model captures patterns in the data, aiding decision-making during peak seasons.

By selecting metrics like MAE, MSE, RMSE, or R-Squared based on specific goals, ShopSmart ensures its models are optimized for tasks like sales forecasting, inventory planning, and customer behavior analysis.

## **V. Summary and Key Takeaways**(5 Mins)

#### **Summary**
- Regression metrics like Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-Squared provide essential insights into the performance of regression models.
- MAE offers a straightforward interpretation of average error magnitude, making it accessible for stakeholders.
- MSE heavily penalizes larger errors, providing a more sensitive view of outliers in the data.
- RMSE bridges interpretability and error magnitude by presenting the error in the same units as the dependent variable.
- R-Squared measures how well the model explains the variance in the target variable but does not account for performance on unseen data.

#### **Key Takeaways**
- **MAE** is useful for understanding average prediction errors but may overlook large outliers.
- **MSE** emphasizes large errors, making it valuable for datasets where outliers are critical to identify.
- **RMSE** combines the advantages of MAE and MSE, providing an error magnitude in the target's units while still being sensitive to outliers.
- **R-Squared** is an effective indicator of overall model fit but should be complemented with other metrics for a complete evaluation.
- Selecting appropriate metrics depends on the specific goals of the model and the dataset characteristics, such as the presence of outliers or imbalanced error costs.



