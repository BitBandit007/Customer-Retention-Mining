# Customer Retention Mining

Which products are bought together, and does that help predict which customers won't come back?

This project mines association rules from 541,909 retail transactions, then uses those rules as features in a churn prediction model.

## Results

Customers who made no purchase in the final 90 days of the data are labelled as churned. Scores are on a held-out 20% test set.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Random Forest** | 0.671 | 0.598 | 0.720 | 0.653 | **0.747** |
| Decision Tree | 0.651 | 0.575 | 0.730 | 0.643 | 0.741 |
| Naive Bayes | 0.599 | 0.520 | 0.910 | 0.662 | 0.726 |
| Neural Network (MLP) | 0.666 | 0.626 | 0.557 | 0.590 | 0.726 |

![ROC curves](images/roc_curves.png)

## How it works

1. Clean the transactions
2. Find products bought together with Apriori and our own Eclat implementation
3. Build customer features: recency, frequency, spend, basket behaviour and rule matches
4. Train and compare four classifiers
5. Produce product bundles and a list of at-risk customers

The result tables are in [`outputs/`](outputs).

## Run it

1. Download the [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) and put the file next to the notebook.
2. Install the packages and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook customer_retention_mining.ipynb
```

3. In Step 1, set `DATA_PATH` to your file name and run only one of the two loading blocks.

## Team

Md. Mohaimin Mahin, Nur Azad Turzo, Md. Redwan Molla, Mohammad Anisur Rahman and Tahmid Hasan Siam. Data Mining Lab (CSE 450), BUBT.
