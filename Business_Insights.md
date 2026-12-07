# Business Insights & Strategic Recommendations

**Dataset:** 500 orders · Jan 2023 – Dec 2025 · 143 customers · 6 categories · 5 regions
**Currency:** INR (₹)

## 1. Headline Performance

| Metric | Value |
|---|---|
| Net Sales | ₹23.04 lakh |
| Profit | ₹6.38 lakh |
| Profit Margin | 27.7% |
| Orders | 500 |
| Delivered / Shipped / Processing | 64.2% / 15.2% / 9.4% |
| Cancelled / Returned | 6.0% / 5.2% |

| Year | Net Sales | Profit | Margin | Orders |
|---|---|---|---|---|
| 2023 | ₹8.21 L | ₹2.39 L | 29.1% | 181 |
| 2024 | ₹5.64 L | ₹1.64 L | 29.0% | 145 |
| 2025 | ₹9.19 L | ₹2.36 L | 25.6% | 174 |

**Takeaway:** 2025 sales rose 63% over 2024 and beat 2023, but profit grew far less than sales because margin fell by 3.4 points.

## 2. Category Performance

| Category | Sales | Share | Margin | Return Rate |
|---|---|---|---|---|
| Furniture | ₹9.28 L | 40.3% | 22.3% | 4.5% |
| Home & Kitchen | ₹4.09 L | 17.7% | 25.0% | **13.1%** |
| Office Supplies | ₹2.64 L | 11.4% | 27.8% | 3.3% |
| Electronics | ₹2.55 L | 11.1% | 32.6% | 3.7% |
| Clothing | ₹2.42 L | 10.5% | **40.6%** | 2.6% |
| Sports & Outdoors | ₹2.07 L | 9.0% | 36.1% | 3.9% |

- Furniture produces 40% of revenue but only 32% of profit.
- Clothing, Sports & Outdoors and Electronics have the highest margins and are smaller, so they have room to grow.
- The five lowest-margin products are all big-ticket items: Ergonomic Chair (20.0%), Filing Cabinet (20.8%), Study Table (21.1%), Mixer Grinder (21.2%) and Office Desk (21.8%).
- The top 4 products (Office Desk, Air Fryer, Study Table, Office Chair) generate about 36% of sales.

## 3. Discount Impact

| Discount | Sales Share | Profit Margin |
|---|---|---|
| 0% | 25.3% | 34.3% |
| 5% | 24.7% | 28.7% |
| 10% | 25.2% | 26.7% |
| 15% | 15.3% | 23.6% |
| 20% | 6.0% | 18.7% |
| 25% | 3.5% | 13.1% |

Each step of discount costs roughly 2–5 margin points. The 63 orders discounted at 20–25% bring in 9.5% of sales but only 5.7% of profit.

## 4. Regional & City View

- **South** is the largest region (₹5.69 L, 24.7%), followed by West and North. **Central** is the smallest (₹3.19 L, 13.8%).
- Margins across regions are close (26.8%–28.4%), so regional differences come from volume, not pricing.
- Top cities by sales: Pune, Kochi, Guwahati, Lucknow. Pune has a low margin (23.2%), while Lucknow earns 30.2%.
- Chandigarh (12.2%) and Bhubaneswar (12.4%) give the highest average discounts, which pull their margins down.

## 5. Seasonality

- Q4 (₹6.59 L) and Q3 (₹6.54 L) together make up 57% of sales. Q2 is the weakest (₹4.62 L).
- August is the strongest month (₹3.41 L, 14.8%). January and September are the weakest (3.5% and 4.7%).
- Monthly figures combine three years, so treat them as seasonal patterns rather than single-year results.

## 6. Customers & Payments

- There are 143 unique customers with an average of 3.5 orders each, and the top 10 account for about 22% of sales. Revenue is not dependent on a few accounts.
- Payment mix: Net Banking 23.2%, Credit Card 22.0%, Debit Card 20.4%, Cash on Delivery 18.2%, UPI 16.3%.
- UPI has the best margin (30.3%) with the lowest average discount (7.0%). Cash on Delivery has the lowest margin (26.1%).

## 7. Recommendations

| # | Recommendation | Why |
|---|---|---|
| 1 | **Set a discount cap** (for example 15%) and require approval above it | 20–25% discounts earn 13–19% margin |
| 2 | **Investigate Home & Kitchen returns** (product quality, packaging, descriptions) | 13.1% return rate vs 2.6–4.5% elsewhere |
| 3 | **Review Furniture pricing and supplier costs** | Largest category but the lowest margin |
| 4 | **Push high-margin categories** (Clothing, Sports, Electronics) through bundles and cross-sell | Margins of 33–41% with room to grow |
| 5 | **Plan inventory and campaigns around Q3/Q4** and run Q2 and January promotions | 57% of sales fall in Q3 and Q4 |
| 6 | **Encourage UPI and prepaid payments** | Highest margin and lowest discount dependence |
| 7 | **Launch a loyalty programme** for repeat buyers | Broad base averaging 3.5 orders per customer |
| 8 | **Grow Central region** with targeted marketing | Lowest share at 13.8% with healthy margins |
| 9 | **Watch 2025 margin closely** | Sales growth came with a 3.4-point margin drop |

## 8. Data Caveats

- The `Include_in_Sales` flag excludes only returned orders, so the ₹23.04 L headline includes cancelled orders (₹1.26 L). Excluding both cancelled and returned orders gives about ₹20.65 L in sales and ₹5.71 L in profit (27.6% margin).
- `Data_Quality` shows 0 cancelled orders, but `Raw_Data` contains 30. Update that check.
- The "Active Customers" KPI on the pivot sheet shows 500 because it counts orders. Unique customers by ID are 143.
- Customer names repeat across several Customer IDs, and many IDs appear in more than one region, so customer-level results depend on using `Customer_ID`.
