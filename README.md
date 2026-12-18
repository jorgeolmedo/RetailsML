# Retail Sales Performance Analysis

**End-to-end sales analysis project using the Superstore dataset**

This project analyzes retail sales performance to identify trends, profitability drivers, customer behavior, and actionable business insights. It covers revenue aggregation, discount impact, cohort retention, RFM segmentation, and **predictive churn modeling**.

---

## Project Objectives

- Analyze overall sales and profit performance
- Identify the most and least profitable categories and sub-categories
- Understand the impact of discounts on profitability
- Detect trends over time (2023–2026)
- Perform **Customer Cohort Analysis** to measure retention
- Segment customers using **RFM (Recency, Frequency, Monetary)** analysis
- Build a **90-day customer churn prediction model** and identify high-risk customers
- Provide clear business recommendations

---

## Dataset

- **Source**: Tableau Sample Superstore
- **Period**: January 2023 – December 2026
- **Records**: 10,194 rows
- **Unique Orders**: 5,111
- **Unique Customers**: 804
- **Geographic Coverage**: United States and Canada

---

## Key Insights

### Overall Performance
- Total Sales: **$2,326,534**
- Total Profit: **$292,297**
- Profit Margin: **12.56%**

### Category Performance
| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | $839,893 | $146,543 | 17.45% |
| Office Supplies | $731,893 | $126,023 | 17.22% |
| Furniture | $754,748 | $19,730 | 2.61% |

![Sales vs Profit by Category](images/sales_vs_profit_category.png)

**Main Findings**
- **Technology** is the strongest category, combining the highest sales ($839,893) with a healthy 17.45% margin.
- **Office Supplies** delivers nearly the same margin (17.22%) on slightly lower revenue, making it highly efficient.
- **Furniture** generates high volume ($754,748) but has an extremely thin 2.61% margin ($19,730 profit)—driven largely by losses in Tables and Bookcases.
- Higher discounts are strongly associated with negative or near-zero profits.

---

## Discount Impact on Profitability

![Discount vs Profit by Category](images/discount_vs_profit.png)

### Discount Insights
- At **0% discount**, most transactions are profitable across all categories.
- As discounts increase beyond **20–30%**, profit drops sharply toward zero and turns negative.
- High discounts (50–80%) consistently produce losses, especially in **Furniture** and **Technology** large-ticket items.
- **Action**: Cap discounts at levels that preserve positive unit margins instead of using blanket percentage discounts.

---

## Sub-Category Profitability

![Total Profit by Sub-Category](images/profit_by_subcategory.png)

### Sub-Category Insights
- Top profit drivers: **Copiers**, **Phones**, **Accessories**, and **Paper**.
- **Tables** and **Bookcases** are the biggest loss-makers, dragging down the entire Furniture category.
- **Action**: Re-evaluate pricing and discount policies for Tables and Bookcases, and prioritize marketing on high-margin sub-categories.

---

## Monthly Sales & Profit Trend (2023–2026)

![Monthly Sales & Profit Trend](images/monthly_sales_profit_trend.png)

### Trend Insights
- Sales and profit show clear **seasonality**, with peaks typically occurring in Q4 (holiday/end-of-year periods) and dips in Q1.
- Profit volatility is higher than sales volatility—certain high-sales months have disproportionately lower profit due to discounting.
- Overall revenue trends upward from 2023 to 2026, with a notable spike in late 2026.
- **Action**: Align inventory and staffing with Q4 peaks and protect margins during high-volume promotional periods.

---

## Customer Cohort Analysis

We analyzed customer retention by grouping customers according to the month of their first purchase.

![Customer Cohort Retention Heatmap](images/cohort_retention_heatmap.png)

### Cohort Insights
- Retention drops sharply after the first purchase for most cohorts.
- Long-term retention (after 12 months) is generally below 25%.
- Recent cohorts show higher percentages mainly due to smaller sample sizes.
- **Opportunity**: Improve the post-purchase experience in the first 60–90 days to increase repeat purchase rate.

---

## Customer RFM Segmentation

To translate retention patterns into targeted marketing actions, we performed an **RFM (Recency, Frequency, Monetary)** analysis scoring each customer from 1 to 5 across all three dimensions.

![RFM Segments: Revenue vs Profit](images/rfm_segments_revenue_profit.png)

![RFM Segment Analysis](images/rfm_segment_analysis.png)

### RFM Insights
- **Champions & Loyal Customers** drive the majority of revenue and profit; they order frequently, recently, and with high margins.
- **At Risk (High Value)** customers have historically spent heavily but haven't purchased recently—re-engaging them is the highest-ROI retention move.
- **Hibernating / Lost** customers have low frequency and monetary scores, and represent minimal revenue upside without heavy discounting.
- **New / Promising** customers show recent activity; converting them into repeat buyers within the first 60–90 days directly addresses the sharp cohort drop-off.
- High-value segments also exhibit healthier profit margins, whereas discount-heavy low-margin orders cluster in lower-frequency segments.

### Segment-Specific Recommendations
| Segment | Strategy |
|---|---|
| **Champions** | VIP loyalty perks, early access to new products, referral incentives |
| **Loyal Customers** | Cross-sell high-margin sub-categories (Copiers, Paper, Accessories, Phones) |
| **At Risk (High Value)** | Personalized win-back offers within 30 days; avoid blanket discounts |
| **New / Promising** | 60–90 day onboarding and second-purchase incentive campaign |
| **Hibernating / Lost** | Low-cost reactivation emails only; do not allocate heavy discount budget |

---

## Customer Churn Prediction (90-Day Horizon)

To turn retention insights into proactive action, we built a supervised model to predict whether a customer will churn (no purchase within 90 days after a snapshot cutoff).

### Setup
- **Snapshot cutoff:** `2026-09-30` (leaves 90 days of post-cutoff data to define the label)
- **Features (pre-cutoff only to avoid leakage):** `recency`, `tenure_days`, `frequency`, `monetary`, `profit`, `avg_order_value`, `avg_discount`, `total_quantity`, `n_categories`, `n_subcategories`, `profit_margin`, `orders_per_month`
- **Target:** `Churn = 1` if the customer has no purchase in the following 90 days, else `0`
- **Models:** Logistic Regression (baseline) and Random Forest (`class_weight='balanced'`)

![ROC Curve — 90-Day Churn Model](images/churn_roc.png)

### Model Performance & Honest Limitations
- **ROC-AUC:** ~0.56 for both Logistic Regression and Random Forest.
- The low AUC indicates that **90-day purchase behavior is largely noisy / near-random** when using customer-level aggregate features from a single snapshot. Purchase cycles in the Superstore dataset vary heavily by customer.
- Class weighting was applied to handle imbalance, which shifts recall toward at-risk customers even when overall discrimination is modest.

![Churn Drivers — Feature Importance](images/churn_feature_importance.png)

### Feature Importance & SHAP Insights
- **Top drivers:** `orders_per_month`, `monetary`, `profit`, `profit_margin`, and `total_quantity`.
- **SHAP summary:** High `total_quantity` and high `monetary` push predictions toward lower churn risk (blue dots on the negative/left side), while high `orders_per_month` and high `avg_discount` correlate with higher churn risk for certain cohorts.
- High-discount customers show mixed risk—discounting alone does not guarantee loyalty.

![SHAP Summary — Churn Risk Drivers](images/churn_shap_summary.png)

### Risk Tiers & Actionable Output
Customers were scored and assigned to risk tiers based on predicted churn probability (`<0.4` Low, `0.4–0.7` Medium, `>0.7` High):

![Customers by Churn Risk Tier](images/churn_risk_tiers.png)

- **Low Risk:** 195 customers
- **Medium Risk:** 594 customers
- **High Risk:** 12 customers

The high-risk list is exported to `outputs/high_risk_customers.csv` and can be used for:
- 90-day win-back campaigns
- Personalized re-engagement offers for medium/high-risk cohorts
- Combining with RFM segments (e.g., "At Risk (High Value)") for prioritized outreach

### Next Model Iteration (Future Work)
To improve predictive power beyond AUC 0.56:
- Use **order-level / sequence features** (days between purchases, category transitions, recency trends) instead of flat aggregates
- Try **survival analysis (Cox / Kaplan-Meier)** or **time-to-next-purchase regression** rather than binary 90-day classification
- Expand the dataset or use rolling snapshots so the model sees multiple behavior windows per customer

---

## Business Recommendations

1. Protect and grow **Technology** and **Office Supplies**.
2. Review pricing and discount strategy for **Tables** and **Bookcases**, and cap discounts above 20–30% without approval.
3. Implement stricter discount controls—high discounts consistently produce negative margins, especially in Furniture.
4. Launch retention campaigns targeting customers in the first 60–90 days after their first purchase to reduce cohort drop-off.
5. Prioritize high-margin products (**Copiers, Paper, Accessories, Phones**) in marketing campaigns.
6. Use **RFM segmentation** to tailor outreach: VIP perks and cross-sell for **Champions/Loyal**, and win-back offers for **At Risk (High Value)**.
7. Trigger proactive **90-day churn-risk alerts** for medium/high-risk customers before they lapse, rather than relying only on blanket discounting.
8. Plan inventory and promotions around **Q4 seasonal peaks** while monitoring monthly profit margin to avoid unprofitable high-sales months.

---

## Tools Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook / Google Colab
- Git & GitHub
- Future: Tableau Public dashboard

---

## Repository Structure