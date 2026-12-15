# Supply Chain & Delivery Delay EDA
Exploratory Data Analysis of global supply chain logistics, SLA delivery bottlenecks, and discount profitability using Python (`pandas`, `matplotlib`, `seaborn`).

## Business Goal
Analyze 180,000+ supply chain orders to identify root causes of late deliveries and evaluate whether discounts increase order volume or decrease profit margins.

## Key Findings
* **Expedited Shipping Misses SLAs Most Often:** **First Class (~95%)** and **Second Class (~77%)** have the highest late delivery rates, while **Standard Class (~38%)** is the most reliable tier due to realistic transit buffers.
* **Delays Are Systemic Across Regions:** Late delivery rates have a range between **55.3% and 58.0%** across all top 10 global regions (with Central Africa and South Asia in the lead), indicating global scheduling buffer issues rather than isolated regional carrier problems.
* **Heavy Discounts Decrease Margins Without Boosting Volume:** Order counts remain close (~10,028–10,029 orders per tier) across discount rates ranging from 0% to 25%, while average profit per order drops **34%** (from **$26.67** to **$17.68**).

## Visualizations
### Late Delivery Rate by Shipping Mode
![Late Delivery by Mode](images/late_delivery_by_mode.png)

### Top 10 Regions by Late Delivery Rate
![Late Delivery by Region](images/late_delivery_by_region.png)


### Average Order Profit vs. Discount Rate
![Profit vs Discounts](images/profit_vs_discounts.png)

## Dataset
* **Source:** DataCo Smart Supply Chain for Big Data Analysis (Kaggle)