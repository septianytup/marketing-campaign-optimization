# Marketing Campaign Optimization (Python Project)

## Project Overview

iFood is a food retail company offering five main product categories: wines, rare meat, exotic fruits, special fish, and sweet products, including premium (gold) products. The company operates through three primary channels: physical stores, catalogs, and its website.

Over the past three years, revenue has remained relatively flat, with forward-looking projections indicating slowing growth. This project focuses on optimizing marketing campaign performance by shifting from mass targeting to **data-driven customer prioritization**, ensuring marketing spend is allocated to customers most likely to generate high incremental revenue.

The analysis is based on a campaign population of **2,240 customers**, used to build predictive models and design a more efficient targeting strategy.

---

## Business Objectives

This project aims to:

- Identify customers with the highest probability of responding to campaigns.
- Prioritize customers with the greatest expected revenue contribution.
- Reduce wasted marketing spend through precision targeting.
- Support upsell and retention strategies based on customer value.

Campaign success is measured not only by response rate, but by how effectively high-impact customers are prioritized.

---

## Data Preparation & Data Quality

The dataset contains **2,240 rows and 28 columns**. Key data quality improvements include:

- Imputation of **24 missing values in the Income column** using the median to account for right-skewed distribution and outliers.
- Removal of unrealistic **Year_Birth values (≤ 1900)** to prevent distortion in age-related analysis.
- Data type corrections for `Income` and `Dt_Customer`.
- Column name standardization to support consistent feature engineering and modeling.

These steps ensure the model is trained on clean, realistic, and business-relevant customer data.

---

## Exploratory Analysis & Key Business Insights

Exploratory analysis reveals clear behavioral and demographic patterns among customers who are most responsive to marketing campaigns.

### High-Value Customer Profile

Customers with the highest campaign response typically exhibit the following characteristics:

- Age range **35–50**.
- Higher education levels (PhD, Master, Graduation).
- **Single** and **Widow** marital status.
- **High income** relative to other segments.
- **No dependents**.
- Joined during **August–October** and long-tenured customers (since **2012**).
- **Low recency**, indicating recent purchase activity.
- **High total spending**, particularly in wines, meat, and premium (gold) products.
- High purchase frequency, especially through **catalog and website** channels.
- Prior acceptance of campaigns, especially **Campaign 1 and Campaign 5**.

From a business standpoint, this defines a core segment:

> **Active, loyal, high-value customers with a demonstrated history of campaign responsiveness.**

---

### Lower-Response Segments

Lower campaign response is observed among customers who:

- Have long periods of inactivity.
- Show low total spending and low purchase frequency.
- Have multiple dependents.
- Visit the website frequently without converting to purchases.
- Show no meaningful relationship between complaints and campaign response.
- Exhibit geographic differences, with **ME** showing the highest response, while **IND** and **US** perform relatively lower.

These results indicate that **actual purchasing behavior and historical value are far stronger predictors of response than passive engagement metrics**.

---

## Predictive Modeling & Model Selection

Two models were evaluated to predict campaign response:

| Model               | Validation ROC-AUC | Test ROC-AUC |
|---------------------|--------------------|--------------|
| Logistic Regression | 0.745              | 0.751        |
| Random Forest       | 0.859              | 0.868        |

The **Random Forest** model was selected because it:

- Significantly outperforms Logistic Regression in discriminating high- vs low-propensity customers.
- Demonstrates strong and stable generalization on the test set.
- Is better suited as a **customer ranking and prioritization engine** for campaign targeting.

Rather than being used as a strict binary classifier, the model is applied to **rank customers by predicted response likelihood**, enabling more effective budget allocation.

---

## Model Interpretation (SHAP Insights)

SHAP-based interpretation highlights the key drivers of campaign response:

- **Recency** (time since last purchase).
- **Previous campaign acceptance** (AcceptedCmp1, AcceptedCmp3, AcceptedCmp5).
- **Customer tenure** (`Dt_Customer_Year`).
- **Income** and **TotalAmount_Spent**.
- Spending in **Wines**, **Meat**, and **GoldProducts**.

These insights confirm that **recent activity, loyalty, and historical value are the dominant drivers of campaign success**.

---

## Campaign Strategy Recommendation

### Targeting Strategy

Based on predictive modeling and business insights, the recommended approach is to:

- Target customers in the **top 20–30%** based on predicted response probability.
- Prioritize customers with:
  - Recent purchase behavior  
  - High historical spending  
  - Prior campaign acceptance  
  - Strong spend in wines, meat, and premium (gold) categories  

### Expected Business Impact

This strategy is expected to:

- Increase campaign response rates versus mass targeting.
- Lower cost per conversion.
- Increase incremental revenue.
- Improve overall marketing ROI by focusing spend on high-expected-value customers.

---

## Business Conclusion

Campaign performance is driven not by the volume of customers contacted, but by the **quality of customer selection**.

By combining historical data, predictive modeling, and behavioral insights, this project demonstrates how marketing campaigns can be transformed from broad, inefficient outreach into a focused, revenue-driven growth engine.

---

## Tools & Techniques

- Python (Pandas, NumPy, Scikit-learn)
- Random Forest & Logistic Regression
- SHAP for model interpretability
- Exploratory Data Analysis (EDA)
- Feature Engineering & Data Cleaning
- ROC-AUC for model evaluation

---

## Key Takeaway

Data-driven precision targeting shifts marketing strategy from maximizing reach to maximizing impact — enabling higher revenue contribution with more efficient use of marketing budgets.

---

## Contact

For discussions related to this project, data analytics work, or potential collaboration, you can contact me at:

- **Email:** tupseptiany@gmail.com  
- **LinkedIn:** https://linkedin.com/in/septianytup
