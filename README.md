# Credit Risk Model: Threshold and Cost Analysis

## Overview
This project examines how decision thresholds affect outcomes in a credit risk classification problem.  
Rather than focusing on building a complex model, the goal is to understand how different types of prediction errors influence decisions in a financial context.

In lending scenarios, missing a customer who later defaults is usually more costly than rejecting a customer who would have repaid the loan. This project explores how that imbalance should affect model evaluation.

---

## Data
The dataset contains individual-level information related to loan applicants, including:
- Demographic details  
- Employment history  
- Loan characteristics  
- Credit history  

The target variable indicates whether a loan defaulted.

Two numeric features — `person_emp_length` and `loan_int_rate` — contained missing values. These were imputed using the median to avoid dropping a large number of observations and altering the data distribution.

---

## Model
A logistic regression model was used for this analysis.

The model was intentionally kept simple so that the focus could remain on evaluation and decision thresholds rather than improving performance through model complexity. Logistic regression is also commonly used in credit risk settings due to its interpretability and probability outputs.

Categorical variables were converted to numeric form using one-hot encoding.

---

## Baseline Evaluation
The model was first evaluated using standard metrics:
- Accuracy  
- Precision  
- Recall  
- Confusion matrix  

The default decision threshold of **0.5** was used for this initial evaluation.

While these metrics provide a general sense of performance, they do not account for the different costs associated with false positives and false negatives.

---

## Threshold and Cost Analysis
To better reflect real-world decision making, predicted probabilities were evaluated across multiple decision thresholds.

A simple cost structure was assumed:

- **False negatives** (missed defaulters) were assigned a higher cost  
- **False positives** (rejecting good customers) were assigned a lower cost  

For each threshold, the number of false positives and false negatives was computed and used to calculate an expected cost.

This analysis shows that the threshold which maximizes accuracy is not necessarily the one that minimizes financial cost.

---

## Key Insight
Lowering the decision threshold reduces the number of missed defaulters, even though it increases the number of rejected low-risk customers.

In a credit risk setting, this trade-off may be acceptable when defaults are significantly more costly than customer rejection. The results highlight the importance of aligning model decisions with business priorities rather than relying on accuracy alone.

---

## Limitations
- The cost values used in this project are assumed and intended for illustration only.  
- Regulatory, fairness, and customer experience considerations were not included in this analysis.

---

## Conclusion
This project demonstrates that even simple models can support better financial decisions when evaluation focuses on costs and trade-offs. In credit risk applications, how a model is used can matter more than small gains in predictive performance.
