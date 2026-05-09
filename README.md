# E-Commerce Customer Segmentation using Machine Learning

This project demonstrates how to segment e-commerce customers based on their purchasing behavior using Machine Learning. It applies **RFM (Recency, Frequency, Monetary)** analysis combined with **K-Means Clustering** to divide the customer base into meaningful groups.

## Overview
Customer segmentation allows businesses to tailor marketing strategies to specific groups based on their buying habits. The notebook covers data loading, preprocessing, feature engineering, and unsupervised machine learning clustering techniques.

## Features & Workflow
1. **Data Cleaning:** Handling missing values and data inconsistencies.
2. **Feature Engineering (RFM Analysis):**
   * **Recency:** Number of days since the customer's last purchase.
   * **Frequency:** Total number of transactions per customer.
   * **Monetary (Amount):** Total spend per customer.
3. **Outlier Treatment:** Removing extreme values using the Interquartile Range (IQR) method.
4. **Data Normalization:** Scaling the RFM features using `StandardScaler` so that all metrics have an equal impact on the clustering algorithm.
5. **K-Means Clustering:** 
   * Finding the optimal number of clusters using the **Elbow Method**.
   * Assigning cluster labels (K=3) to segment the customers.

## Technologies Used
* **Python** 3.x
* **Pandas**: Data manipulation and aggregation
* **Matplotlib & Seaborn**: Data visualization and Elbow curve plotting
* **Scikit-Learn**: Data scaling and K-Means clustering algorithm

## Dataset
Ensure you have the dataset located at `../datasets/OnlineRetail.csv` before running the notebook. The dataset usually consists of transaction-level e-commerce data containing Invoice Numbers, Customer IDs, Quantity, Unit Price, and Invoice Dates.

## Getting Started
1. Clone or download this repository.
2. Install the required dependencies:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn