🧠 Customer Segmentation using K-Means Clustering

This project demonstrates how to apply K-Means clustering, an unsupervised machine learning algorithm, to perform customer segmentation using the Mall Customers dataset.

The goal is to group customers based on their Annual Income and Spending Score, helping businesses understand customer behavior and design better marketing strategies.

📌 Project Overview

Algorithm Used: K-Means Clustering

Type: Unsupervised Machine Learning

Dataset: Mall_Customers.csv

Language: Python

Libraries: pandas, matplotlib, scikit-learn

📊 Dataset Description

The dataset contains customer information collected from a shopping mall.

Columns Used:

CustomerID – Unique identifier (not used for clustering)

Gender – Male / Female (not used in this project)

Age – Customer age

Annual Income (k$) – Annual income in thousand dollars

Spending Score (1–100) – Score assigned based on customer spending behavior

For clustering, the following features are used:

Annual Income (k$)

Spending Score (1-100)

🎯 Objective

Segment customers into meaningful groups

Identify spending patterns

Predict the cluster of a new customer

Visualize clusters and centroids

⚙️ Workflow

Import required libraries

Load and inspect the dataset

Check for missing values

Select relevant features

Standardize features using StandardScaler

Determine optimal number of clusters using the Elbow Method

Apply K-Means clustering

Visualize clusters and centroids

Predict cluster for a new customer

📈 Elbow Method

The Elbow Method is used to find the optimal number of clusters by plotting:

WCSS (Within-Cluster Sum of Squares) vs Number of Clusters

The “elbow point” indicates the best value of K.

📉 Visualization

Scatter plot of customers based on income and spending score

Different colors represent different clusters

Cluster centers are marked with X

🔮 Prediction

The model can assign a new customer to an existing cluster based on their:

Annual Income

Spending Score
