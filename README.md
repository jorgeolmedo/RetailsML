\# Retail Sales Performance Analysis



\*\*End-to-end sales analysis project using the Superstore dataset\*\*



This project analyzes retail sales performance to identify trends, profitability drivers, customer behavior, and actionable business insights.

It focuses on revenue aggregation, trend recognition, and \*\*customer cohort analysis\*\*.



\---



\## Project Objectives



\- Analyze overall sales and profit performance

\- Identify the most and least profitable categories and sub-categories

\- Understand the impact of discounts on profitability

\- Detect trends over time (2023–2026)

\- Perform \*\*Customer Cohort Analysis\*\* to measure retention

\- Provide clear business recommendations



\---



\## Dataset



\- \*\*Source\*\*: Tableau Sample Superstore

\- \*\*Period\*\*: January 2023 – December 2026

\- \*\*Records\*\*: 10,194 rows

\- \*\*Unique Orders\*\*: 5,111

\- \*\*Unique Customers\*\*: 804

\- \*\*Geographic Coverage\*\*: United States and Canada



\---



\## Key Insights



\### Overall Performance

\- Total Sales: \*\*$2,326,534\*\*

\- Total Profit: \*\*$292,297\*\*

\- Profit Margin: \*\*12.56%\*\*



\### Category Performance

| Category          | Sales       | Profit     | Margin  |

|-------------------|-------------|------------|---------|

| Technology        | $839,893    | $146,543   | 17.45%  |

| Office Supplies   | $731,893    | $126,023   | 17.22%  |

| Furniture         | $754,748    | $19,730    | 2.61%   |



\*\*Main Findings\*\*

\- Technology is the strongest category (highest sales + healthy margin).

\- Furniture generates high volume but extremely low profitability (especially Tables).

\- Higher discounts are strongly associated with lower profits.



\---



\## Customer Cohort Analysis



We analyzed customer retention by grouping customers according to the month of their first purchase.



!\[Customer Cohort Retention Heatmap]

(https://raw.githubusercontent.com/jorgeolmedo/RetailsML/main/images/cohort\_retention\_heatmap.png)



\### Cohort Insights

\- Retention drops sharply after the first purchase for most cohorts.

\- Long-term retention (after 12 months) is generally below 25%.

\- Recent cohorts show higher percentages mainly due to smaller sample sizes.

\- \*\*Opportunity\*\*: Improve the post-purchase experience in the first 60–90 days to increase repeat purchase rate.



\---



\## Business Recommendations



1\. Protect and grow \*\*Technology\*\* and \*\*Office Supplies\*\*.

2\. Review pricing and discount strategy for \*\*Tables\*\* and \*\*Bookcases\*\*.

3\. Implement stricter discount controls.

4\. Launch retention campaigns targeting customers in the first 60–90 days after their first purchase.

5\. Focus marketing efforts on high-margin products (Copiers, Paper, Accessories, Phones).



\---



\## Tools Used



\- Python (Pandas, NumPy, Matplotlib, Seaborn)

\- Jupyter Notebook / Google Colab

\- Git \& GitHub

\- Future: Tableau Public dashboard



\---



\## Repository Structure

