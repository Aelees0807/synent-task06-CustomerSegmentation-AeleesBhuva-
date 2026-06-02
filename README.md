# Task 6: Customer Segmentation

## Problem Statement
The objective of this project is to analyze a customer base and group individuals into distinct segments based on their purchasing behavior and profitability. By identifying these clusters, targeted marketing strategies can be developed to maximize customer retention and revenue.

## Dataset Details
* **Dataset Name:** Mall Customer Dataset 
* **File:** `Mall_Customers.csv`
* **Features Used:** Annual Income (k$) and Spending Score (1-100)
* **Dataset Shape:** 200 rows, 5 columns

## Approach
The segmentation was developed in a Jupyter Notebook using Python (`pandas`, `scikit-learn`, `matplotlib`, `seaborn`) following these steps:
1. **Data Preprocessing:** Loaded the data and extracted the relevant numerical features for behavior analysis.
2. **Feature Scaling:** Applied `StandardScaler` to normalize the Annual Income and Spending Score to ensure equal weighting during distance calculations.
3. **Optimal Cluster Determination:** Utilized the **Elbow Method** (plotting inertia against $k$) to determine the optimal number of clusters, which was identified as $k=5$.
4. **Model Training:** Applied the **K-Means Clustering** algorithm with $k=5$ to assign every customer to a specific group.
5. **Evaluation & Visualization:** Generated scatter plots mapping out the different clusters and their calculated centroids to visually validate the groupings.

## Results & Insights
The K-Means algorithm successfully partitioned the customer base into 5 distinct segments. The detailed breakdown and actionable insights are as follows:

* **Cluster 0 (Regular Customers):** Average Income ($55.30k), Average Spending (49.52)
  * *Strategy:* Standard marketing approaches and regular communication.
* **Cluster 1 (VIP Customers):** High Income ($86.54k), High Spending (82.13)
  * *Strategy:* Focus on premium products, exclusive offers, and loyalty programs.
* **Cluster 2 (Impulsive Buyers):** Low Income ($25.73k), High Spending (79.36)
  * *Strategy:* Maintain high engagement, but be mindful of their limited disposable income.
* **Cluster 3 (Potential Targets):** High Income ($88.20k), Low Spending (17.11)
  * *Strategy:* Deploy aggressive marketing campaigns to increase their spending score, as they have the capital to spend.
* **Cluster 4 (Budget Conscious):** Low Income ($26.30k), Low Spending (20.91)
  * *Strategy:* Offer heavy discounts, bundles, and value-focused deals to incentivize purchases.

The final dataset, appended with a newly engineered "Cluster" column for each user, was exported for business use as `customers_with_clusters.csv`.

## Deliverables Included
* Jupyter Notebook containing the full code and clustering logic.
* Original dataset: `Mall_Customers.csv`
* Segmented output dataset: `customers_with_clusters.csv`
* Visualizations: `elbow_curve.png` and `customer_clusters.png`
* Demonstration Video Link: `coming soon`
