# Customer Data Analytics & RFM Behavior Segmentation

## 📌 Business Problem Statement
A mid-sized retail enterprise sought to decode behavioral patterns within its customer base to minimize churn, optimize marketing budget spend, and systematically identify high-value buyers. 

This project processes a dataset of **23,050 raw retail transactions** mapping across **1,000 unique customers** to engineer an algorithmic RFM (Recency, Frequency, Monetary) framework.

---

## 📊 Analytical Methodology
The project is built sequentially across a structured data science pipeline:
1. **Data Quality Assessment:** Identifying and treating incomplete profiles, schema inconsistencies, and duplicate transactional records using `Pandas`.
2. **Feature Engineering:** Calculating custom metrics to determine relative customer velocity:
   * **Recency:** Days elapsed since the customer's last transaction date.
   * **Frequency:** Total volume of transactions executed within the active period.
   * **Monetary:** Total gross financial value contributed by the customer profile.
3. **Behavioral Cohort Modeling:** Quantifying mathematical distributions into actionable strategic segments (e.g., *Champions*, *Potential Loyalists*, *At Risk*, and *Lost*).

---

## 🛠️ Tech Stack & Frameworks
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

---

## 💡 Strategic Marketing Insights
* **Targeting Champions:** Identified top-tier accounts contributing disproportionate revenue. Recommended Strategy: Early-access product testing and premium loyalty club enrollment.
* **Nurturing Potential Loyalists:** Identified high-recency, moderate-frequency users ripe for habit-formation. Recommended Strategy: Triggered promotional bundles on their 3rd and 4th purchases to increase customer lifetime value (LTV).
* **Mitigating At-Risk Accounts:** Isolated formerly high-frequency historical buyers whose transaction gaps have widened. Recommended Strategy: Targeted win-back discount campaigns before absolute churn.

---

## 📁 Repository Structure
* `customer-segmentation-analysis.ipynb`: The complete source notebook detailing tracking formulas, data handling, and visual distributions.
* `customer_master_data.csv`: Demographic and operational master profiles.
* `customer_transactions.csv`: Raw transactional logs capturing volumes and transaction dates.
