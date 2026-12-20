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
- Verified `orders == rows` (one row per order). Raw/cleaned CSV (`8.4 MB`) is kept outside the repo due to size.
