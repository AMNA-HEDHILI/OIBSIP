# Customer Segmentation with RFM and K-Means

Grouping 350 customers by their buying behaviour, to help a business choose the right marketing action for each group.

This project is part of my Data Analytics internship at **Oasis Infobyte**.

## Objective

- Understand how customers buy: how recently, how much, and how many items
- Group similar customers with K-Means clustering
- Recommend one marketing action for each group

## Dataset

The dataset has 350 customers, with one row per customer. The clustering uses three columns:

| RFM feature | Column | Meaning |
|---|---|---|
| Recency | `Days Since Last Purchase` | Days since the customer last bought (lower is better) |
| Frequency | `Items Purchased` | Number of items bought |
| Monetary | `Total Spend` | Total amount spent |

## Tools

Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Steps

1. **Descriptive statistics** of the numerical columns
2. **Customer value metrics:** average purchase value, purchase frequency and customer lifetime value
3. **Feature selection** with the RFM method
4. **Standardization** with `StandardScaler`, so each feature counts equally
5. **K-Means clustering**, choosing K with the Elbow Method and the Silhouette Score
6. **Visualization and profiling** of each cluster
7. **Marketing recommendations** for each segment

## Choosing the number of clusters

Both methods point to **K = 6**: the inertia becomes almost flat after 6, and the silhouette score is highest at 6 (about 0.70).

![Elbow Method](Images/Elbow_Method.png)
![Silhouette Score](Images/Silhouette_score.png)

## Results

![Total Spend vs Days Since Last Purchase](Images/clusters_spend_recency.png)
![Total Spend vs Items Purchased](Images/clusters_spend_items.png)
![Number of Customers per Cluster](Images/customers_per_cluster.png)

Average values per cluster:

| Cluster | Customer type | Customers | Spend | Items | Days since last purchase | Marketing action |
|---|---|---|---|---|---|---|
| 2 | Best customers | 58 | 1,460 | 20.0 | 11 | VIP programme with early access to new products |
| 1 | Loyal high spenders | 59 | 1,165 | 15.3 | 25 | Loyalty points that expire after 30 days |
| 5 | Recent medium spenders | 59 | 805 | 11.7 | 15 | Product recommendations based on their last purchase |
| 3 | Medium spenders at risk | 34 | 704 | 12.8 | 53 | "We miss you" email with a strong, limited-time discount |
| 4 | Low spenders, becoming inactive | 82 | 550 | 9.6 | 39 | Automatic low-cost email campaign with a small offer |
| 0 | Low spenders, still active | 58 | 447 | 7.6 | 23 | Product bundles, like "buy 2, get 10% off" |

## Key insights

- Clusters 1 and 2 are about a third of the customers, but bring in about **52% of total spend**. Keeping them is the top priority.
- Clusters 3 and 4 (116 customers) have the longest time since their last purchase and need reactivation.
- Clusters 3 and 5 have similar spend and items. **Recency** is what separates them.

## Limitations

- The dataset has no order count, so `Items Purchased` is used in place of purchase frequency.
- Customer lifetime value reflects past spending only. It is not a prediction.

## How to run

1. Install the libraries:

   ```bash
   pip install pandas scikit-learn matplotlib seaborn jupyter
   ```

2. Open the notebook in Jupyter or VS Code and run all the cells.

## Author

**Amna Hedhili** | [GitHub](https://github.com/AMNA-HEDHILI)
