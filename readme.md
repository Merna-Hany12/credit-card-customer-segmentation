# 💳 Credit Card Customer Segmentation Analysis

## 📌 Project Overview
This project performs an unsupervised machine learning analysis on a dataset of approximately 8950 active credit card holders. By identifying distinct behavioral patterns through clustering, we develop targeted marketing strategies and risk management protocols to optimize bank revenue and customer retention.

---

## 1. Model Selection & Dimensionality Reduction
### High-Dimensional Visualization (t-SNE)
Since the dataset contains 17 features, visualizing the clusters in 2D requires dimensionality reduction. While PCA is linear, we used **t-SNE (t-Distributed Stochastic Neighbor Embedding)** to capture non-linear relationships and local structures.
![t-sne visualization](images/tsne_visualization.png)
* **Insight:** The t-SNE plot confirms the robustness of our clusters. The **VIP Power Users (Cluster 5)** and **High-Spend Installment Seekers (Cluster 7)** form tight, distinct groupings, while the **Conservative Users (Cluster 1)** occupy a larger, more diffuse space, indicating varied but low-intensity activity.


### Gaussian Mixture Model (GMM)
Rather than using traditional K-Means, this project utilizes **Gaussian Mixture Models (GMM)** for clustering. GMM is a probabilistic model that assumes all the data points are generated from a mixture of a finite number of Gaussian distributions with unknown parameters.

* **Why GMM?**: Financial behavior is rarely "spherical." GMM allows for **elliptical cluster shapes**, which better fits the correlation between variables like `BALANCE` and `PURCHASES`.
* **Soft Clustering:** GMM provides a probability score for each customer. This allows us to identify "boundary customers" who might belong to two segments (e.g., a Moderate User trending toward a Power User), enabling more predictive marketing.

---

## 🔍 2. Cluster Identification and Profiles
Based on the heatmap of mean feature values, the customer base is segmented into eight distinct behavioral profiles:
![heatmap of mean feature values](images/heatmap.png)
| Cluster | Profile Name | Key Characteristics |
| :--- | :--- | :--- |
| **0** | **Moderate Users** | Average credit limits; mid-range payments. Regular, stable usage. |
| **1** | **Conservative/Low Usage** | Lowest values across all categories. Emergency-only users. |
| **2** | **Standard Revolvers** | Low purchases; moderate balances. Likely carrying month-to-month debt. |
| **3** | **Credit Starved** | High credit capacity but zero cash advances and very low balance. Inactive. |
| **4** | **Cash-Heavy Users** | High `CASH_ADVANCE` and `PAYMENTS`. Use card primarily for liquid cash. |
| **5** | **The VIP "Power Users"** | Highest `PURCHASES`, `PAYMENTS`, and `MINIMUM_PAYMENTS`. Top-tier clients. |
| **6** | **Occasional Transactors** | Zero `PURCHASES`; moderate `CASH_ADVANCE`. Periodic cash-only users. |
| **7** | **High-Spend Installment Seekers** | Very high `PURCHASES` and `CREDIT_LIMIT`. High-volume, efficient spenders. |

---

## 📊 3. Narrative Analysis
The analysis reveals that **Cluster 5** is the primary revenue driver, dominating almost every financial metric. Conversely, **Clusters 1 and 3** represent "sleeping" segments with high untapped credit capacity. 
![clusters counts](images/clusters_counts.png)

**Key Technical Insight:** The high `MINIMUM_PAYMENTS` observed in Cluster 5 suggests significant debt carryover despite high repayment volume. This necessitates close monitoring of debt-to-income ratios to mitigate default risk among high-value users.

---

## 💡 4. Business Recommendations

### 🚀 Maximizing High-Value Segments (Clusters 5 & 7)
* **Strategy:** Cluster 5 generates high fee revenue, while Cluster 7 drives transaction volume.
* **Action:** Enroll Cluster 7 in **"Platinum" or "Infinite" tier programs** with concierge services. For Cluster 5, offer **personalized wealth management** and premium rewards to ensure long-term retention.

### 🔄 Reactivating Inactive Segments (Clusters 1 & 3)
* **Strategy:** These users have credit capacity but lack spending incentives.
* **Action:** Launch **"Re-engagement" campaigns** featuring "First Purchase" cashback bonuses or limited-time interest-free periods on retail spending.

### ⚠️ Managing Cash-Reliant Risks (Clusters 4 & 6)
* **Strategy:** High cash advance usage indicates liquidity needs and carries higher credit risk.
* **Action:** Target these users with **"Balance Transfer" promotions**, moving high-interest revolving debt into structured, fixed-term personal loan products.

### 📈 Optimizing Mid-Tier Growth (Clusters 0 & 2)
* **Strategy:** These users are stable but "stuck" in mid-tier spending patterns.
* **Action:** Implement an **Automated Credit Limit Increase (CLI)** program for Cluster 2 users who maintain a clean 6-month payment history to encourage larger lifestyle purchases.

## 🚀 How to Use
1. Clone the repository:
   ```bash
   git clone [https://github.com/Merna-Hany12/credit-card-customer-segmentation.git](https://github.com/Merna-Hany12/credit-card-customer-segmentation.git)
    ```

2. Install dependencies:
```bash
pip install -r requirements.txt

```


3. Run the notebook:
```bash
jupyter notebook clustering_notebook.ipynb

```