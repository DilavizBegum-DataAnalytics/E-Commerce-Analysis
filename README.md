# E-Commerce Sales Analysis | Power BI

## Background & Overview
This project explores an e-commerce dataset of **5,000 sales records** to understand sales trends, customer purchasing behaviour and product performance. By analysing historical sales data, it identifies key business patterns, uncovers insights and provides data-driven recommendations.

Insights and recommendations focus on four areas:
- **Sales analysis:** revenue performance across product categories
- **Segment analysis:** how product segments contribute to revenue
- **Customer rating analysis:** how ratings relate to sales across products
- **Regional comparison:** revenue and discount rates across regions

📊 **Interactive Power BI dashboard:** [add link here]

## Data Structure & Initial Checks
The database consists of a single table, `e-commerce analysis`, with **5,000 records**.

![Relationship diagram](add-image-path-here)

## Tools Used
Power BI · [add Excel / SQL / Python only if you used them]

## Executive Summary
Revenue grew steadily by **7.56%** from 2017 to 2021, then accelerated to roughly **15% growth from 2022** until the trend reversed. Starting in **Q3 2025**, revenue declined by **7.60%**, and the decline continued into 2026. Delivery days were tested as a possible cause but showed no meaningful difference across products, so they were ruled out. The decline appears to be linked to weaker customer ratings, particularly for **Beauty products**, which contribute the least revenue of all categories.

## Key Insights

### 1. Overall Revenue Trend
- **2017-2021:** steady growth of 7.56%, led by Electronics and Clothing.
- **2022 onward:** growth accelerated to about 15%.
- **Q3 2025 onward:** revenue declined by 7.60%, continuing into 2026. The decline was seen across all products, with Beauty contributing the least throughout.

### 2. Product Segment Performance
- Four categories: **Electronics, Clothing, Home, Beauty**.
- Electronics and Clothing generate **~70%** of revenue. Home and Beauty generate the remaining **~30%**.

### 3. Customer Ratings
- Ratings range from 1 to 5 across products.
- **Beauty products top out at a rating of 3**, with very few 4s, which likely contributes to their low sales.
- Ratings in **2025 and 2026 are lower** than in earlier years, coinciding with the revenue decline.

### 4. Delivery Days Analysis
- Delivery days were analysed as a potential driver of the decline.
- All products showed similar minimum and maximum delivery days, so delivery time **does not explain** the drop in revenue.

### 5. Regional Revenue Distribution
- Four regions: North, South, East, West.
- **West** generates the most revenue; **East** generates the least.

## Recommendations
1. **Fix the Beauty category first.** It is the lowest-rated and lowest-earning category. Review customer feedback, product quality, descriptions and packaging to find why ratings stall at 3.
2. **Investigate the 2025-2026 rating decline.** Check what changed around Q3 2025 (suppliers, product mix, customer service) and set up rating-monitoring alerts to catch drops early.
3. **Protect the core revenue drivers.** Electronics and Clothing generate ~70% of revenue, so prioritise stock availability, quality and marketing for them.
4. **Grow Home and Beauty through bundling.** Cross-sell them alongside Electronics and Clothing purchases to lift the 30% share.
5. **Replicate West's success in East.** Compare marketing, product mix and discounting between the two regions, and pilot West's strategies in the East.
6. **Review regional discounting.** Check whether higher discount rates actually produce higher revenue, and adjust where they don't.
7. **Look beyond delivery time.** Since delivery days are not the cause, focus further investigation on product quality, pricing and competition.

## Limitations & Next Steps
- Findings show associations, not proven causes (low ratings coincide with the decline but do not prove it).
- Future work: customer retention and repeat-purchase analysis, price and discount impact analysis, revenue forecasting.
