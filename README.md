# Retail Sales Performance Analysis

**End-to-end sales analysis project using the Superstore dataset**

This project analyzes retail sales performance to identify trends, profitability drivers, customer behavior, and actionable business insights.  
It focuses on revenue aggregation, trend recognition, discount impact, and **customer cohort analysis**.

---

## Project Objectives

- Analyze overall sales and profit performance
- Identify the most and least profitable categories and sub-categories
- Understand the impact of discounts on profitability
- Detect trends over time (2023–2026)
- Perform **Customer Cohort Analysis** to measure retention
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

## Business Recommendations

1. Protect and grow **Technology** and **Office Supplies**.
2. Review pricing and discount strategy for **Tables** and **Bookcases**.
3. Implement stricter discount controls (avoid discounts >20–30% without approval).
4. Launch retention campaigns targeting customers in the first 60–90 days after their first purchase.
5. Focus marketing efforts on high-margin products (Copiers, Paper, Accessories, Phones).
6. Plan inventory and promotions around Q4 seasonal peaks while monitoring profit margins monthly.

---

## Tools Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook / Google Colab
- Git & GitHub
- Future: Tableau Public dashboard

---

## Repository Structure