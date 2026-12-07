#  Retail Sales Analytics – Excel Dashboard

An interactive Excel dashboard that turns 500 raw retail orders (Jan 2023 – Dec 2025) into clear answers about **sales, profit, customers, products and regions**. It was built with data cleaning, PivotTables, slicers, charts and VBA macros.

---

##  Dashboard Preview
` Sales_Analysis_Dashboard `

![alt text](Retail_Sales_Dashboard.png)

` Customer_&_Product_Analyis_Dashboard `

![alt text](Customer_&_Product_Dashboard.png)


<!-- Add screenshots to an /images folder, then uncomment: -->
<!-- ![Sales Analysis Dashboard](images/sales_dashboard.png) -->
<!-- ![Customer & Product Dashboard](images/customer_product_dashboard.png) -->

---

##  Project Objective

 Retail business answer questions such as:

- How much revenue and profit are we generating, and how is it trending?
- Which categories, products, regions and cities drive (or drain) profit?
- How much are discounts costing us in margin?
- Who are our most valuable customers?
- Where are we losing money to cancellations and returns?

---

##  Key Metrics (all 500 orders)

| KPI | Value |
|---|---|
| Total Net Sales | ₹23.04 lakh (₹2,304,228) |
| Total Profit | ₹6.38 lakh (₹638,208) |
| Profit Margin | 27.7% |
| Total Orders | 500 |
| Unique Customers | 143 |
| Cancelled / Returned Orders | 30 / 26 (6.0% / 5.2%) |

---

##  Top Business Insights

1. **Furniture is the biggest revenue driver but the weakest on margin.** It brings in 40% of sales at a 22% margin, while Clothing earns 41% margin on just 10% of sales.
2. **Heavy discounting destroys profit.** Orders with no discount earn a 34% margin, but 20–25% discounts drop it to 13–19%. Those orders are 12.6% of volume and only 5.7% of profit.
3. **Home & Kitchen has a returns problem.** Its return rate is 13.1%, against 2.6–4.5% for every other category, and it accounts for 11 of the 26 returns.
4. **Sales grew 63% in 2025, but margin fell** from about 29% to 25.6%. Growth appears to be coming at the expense of profitability.
5. **Strong seasonality.** Q3 and Q4 deliver 57% of sales, and August is the peak month. Q2 is the weakest quarter.
6. **South leads regionally** (24.7% of sales), while Central is the smallest (13.8%).
7. **UPI is the most profitable payment method** (30% margin, lowest average discount of 7%). Cash on Delivery has the lowest margin (26%) and above-average discounts.
8. **Customer base is broad, not concentrated.** The top 10 customers account for only about 22% of sales, with an average of 3.5 orders per customer. This is a good base for loyalty and repeat-purchase campaigns.

 Full analysis and recommendations: [Business_Insights.md](Business_Insights.md)

---

##  Workbook Structure

| Sheet | Purpose |
|---|---|
| `Sales Analysis_Dashboard` | Sales, profit, trend and regional dashboard with slicers |
| `Customer_&_Product_Dashboard` | Top customers, products and category performance |
| `Business_Insights` | Written insights and strategic recommendations |
| `Data_Dictionary` | Definition and data type of every column |
| `Raw_Data` | Original 500-order dataset |
| `Data_Clean` / `Table3` | Cleaned data with calculated columns |
| `Pivot_table` / `PivotT_2` | PivotTables that feed the dashboards |
| `Data_Quality` | Data validation checks |

### Calculated columns

| Column | Formula |
|---|---|
| `Net_Sales` | `Quantity × Unit_Price × (1 − Discount_Percent/100)` |
| `Total_Cost` | `Quantity × Unit_Cost` |
| `Profit` | `Net_Sales − Total_Cost` |
| `Profit_Margin` | `Profit / Net_Sales × 100` |
| `Include_in_Sales` | Yes/No flag (excludes returned orders) |
| `Month`, `Year` | Extracted from `Order_Date` |

---

##  Tools & Techniques

- **Microsoft Excel** (`.xlsm`)
- Data cleaning and validation (duplicates, blanks, invalid quantities and discounts)
- Calculated columns and Excel Tables
- **PivotTables** and **PivotCharts**
- **Slicers** for interactive filtering
- **VBA macros**
- KPI cards and dashboard design

---

##  How to Use

1. Clone or download this repository.
2. Open `Retail_Sales_Analytics_Excel_Dashboard.xlsm` in Excel (desktop version recommended).
3. Click **Enable Content** when prompted so that macros and slicers work.
4. Use the slicers on the dashboard sheets to filter by region, category, year and more.
5. Right-click any PivotTable and choose **Refresh** if you change the data.

---

##  Data Quality Notes

- 500 records, with no blank order IDs or dates, no duplicates, no non-positive quantities and no invalid discounts.
- Cancelled orders (30) are still included in the sales totals. Applying a "Delivered/Shipped/Processing only" filter would reduce net sales to about ₹20.65 lakh.
- Customer names repeat across different Customer IDs, so analysis by `Customer_ID` is more reliable than by name.
- Monthly figures combine all three years.

---

##  Repository Structure

```
Retail-Sales-Analytics-Dashboard/
│
├── Retail_Sales_Analytics_Excel_Dashboard.xlsm
├── README.md
├── Business_Insights.md
└── images/
    ├── sales_dashboard.png
    └── customer_product_dashboard.png
```

---

## 👤 Author

**Mithun Das**
📧 md82846@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

⭐ If you found this project useful, consider giving it a star!
