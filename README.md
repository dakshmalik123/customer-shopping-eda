# Customer Shopping EDA

Exploratory analysis of retail transaction data (`Project1_Customer_Shopping_EDA.ipynb`) covering revenue trends, mall/category drivers, demographics, and payment mix.

## Business Questions
1. How does total revenue trend over time, and are there any data-quality anomalies?
2. Which product categories drive the majority of total revenue?
3. Which shopping malls lead in revenue, and is it driven by higher order volume or higher spend per order (AOV)?
4. How does revenue differ by gender, and what drives the gap?
5. Which age groups contribute the most revenue?
6. Which payment methods dominate transactions, and how do product categories perform across age groups?

## Data Caveats
- Unlabeled currency units; some charts use `1e6` / `1e7` scaling.
- Covers `2021-01-01` to `2023-03-08` (27 months); `2023-03` is partial (970 invoices, `683,721.31`).
- Verified `orders == rows` (one row per order). Raw/cleaned CSV (`8.4 MB`) is kept outside the repo for clean version control.

## Key Findings
**Revenue trend:** Monthly revenue stays mostly steady between ~2.3M and ~2.8M (1e6 scale) from 2021-01 to 2023-02, then drops sharply in the partial final month of 2023-03 (970 invoices, 683,721.31).

**Categories:** Clothing (45.33%), Shoes (26.46%), and Technology (23.01%) drive over 94% of total revenue; the other four categories stay under 3% each.

**Shopping malls:** Mall of Istanbul (~13.85M) and Kanyon (~13.71M) lead, followed by Metrocity (~10.25M). Average spend per line item stays nearly flat (~683–695), so order volume (~19.9K at the top vs. ~5K at the bottom) drives the gap.

**Gender:** Female shoppers generate more revenue (~40.93M across 59,482 orders) than Male shoppers (~27.62M across 39,975 orders), driven by volume rather than AOV (~688 vs. ~691).

**Age groups:** The 56+ bucket leads (~18.24M across 26,587 orders, ~686 per line item—partially aided by a wider age span), middle groups sit around 13M–14M, and 18–25 is lowest (~10.5M).

**Payments & heatmap:** Cash leads (~30.7M, 44.4K orders) over Credit Card (~24.1M) and Debit Card (~13.8M) on volume rather than AOV (~687–691). Clothing leads every age bucket, peaking at ~8.32M in 56+.

