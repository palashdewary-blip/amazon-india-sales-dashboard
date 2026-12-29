# Amazon India Sales Dashboard

**Student:** Palash Dewary  
**Tools used:** Python (Jupyter Notebook), Pandas, NumPy, data visualisation libraries, and Microsoft Power BI

## 1. Project Overview

This project analyses Amazon India order and sales data to understand business performance across sales, profit, products, order status, payment methods, fulfilment methods, and states.

The Power BI dashboard brings key performance indicators (KPIs) and business charts together in one view. It is intended to help managers monitor recorded performance and identify areas that may need further attention.

## 2. Dataset

The analysis uses the Amazon India sales dataset supplied for the Sapphire IQ project.

- **Rows:** 10,000
- **Columns:** 13
- **Date range:** 1 January 2024 to 30 August 2026

The dataset contains order details, order dates, product categories and names, quantities, unit prices, discounts, recorded sales, recorded profit, payment methods, fulfilment methods, order statuses, and shipping states.

The analysis and dashboard cover overall performance and monthly trends; category and product performance; order status, returns, and cancellations; and payment, fulfilment, and state performance.

## 3. Data Preparation

The analysis was carried out in Python using Jupyter Notebook. Pandas and NumPy were used for data handling and analysis, along with visualisation libraries for exploratory analysis.

The original dataset was loaded, and a separate working copy was created using `df_clean = df.copy()`.

The following checks were performed:

- **Missing values:** Checked with `isnull().sum()`; no missing values were found.
- **Duplicate rows:** Checked with `duplicated().sum()`; no duplicate rows were found.
- **Duplicate order IDs:** Checked; no duplicate `Order_ID` values were found.
- **Date type:** `Order_Date` was converted to datetime using `pd.to_datetime(..., errors="coerce")`; no invalid dates were found after conversion.
- **Value checks:** Negative values in `Quantity`, `Total_Sales_INR`, and `Profit_INR` were checked; none were found.
- **Sales validation:** Recalculated sales as `Quantity × Unit_Price_INR × (1 − Discount_Pct)` and compared the result with `Total_Sales_INR`. There were zero mismatches using a tolerance of ₹0.02.

The notebook also uses grouped summaries to analyse sales, profit, quantities, and order counts by month, category, product, order status, payment method, fulfilment method, and shipping state.

**Treatment of cancelled and returned orders:** Cancelled and returned records were retained in the dataset and included in the recorded sales and profit summaries; their amounts were not removed or adjusted. Therefore, the sales and profit figures in this project represent *recorded values*, not confirmed realised revenue or final profit after refunds and cancellations. The dashboard separately shows the order-status distribution. The dataset does not provide refund amounts or return reasons.

## 4. KPI Definitions

| KPI | Definition | Result |
|---|---|---:|
| Total Recorded Sales | `SUM(Total_Sales_INR)` | ₹155,789,893.89 (approximately ₹155.79M) |
| Total Recorded Profit | `SUM(Profit_INR)` | ₹33,167,008.49 (approximately ₹33.17M) |
| Total Orders | Count of `Order_ID` | 10,000 |
| Total Units Sold | `SUM(Quantity)` | 24,926 (approximately 25K) |
| Average Order Value (AOV) | Total Recorded Sales ÷ Total Orders | ₹15,578.99 (approximately ₹15.58K) |
| Profit Margin | (Total Recorded Profit ÷ Total Recorded Sales) × 100 | 21.29% |
| Return Rate | (Returned Orders ÷ Total Orders) × 100 | 4.85% |
| Cancellation Rate | (Cancelled Orders ÷ Total Orders) × 100 | 5.00% |

## 5. Dashboard Preview

![Amazon India Management Dashboard](Screenshots/Dashboard_Screenshot.png)

The Power BI dashboard file is saved in the `Dashboard/` folder. It includes:

- KPI cards for recorded sales, recorded profit, order count, units sold, average order value, and profit margin.
- Monthly recorded sales and profit trends.
- Recorded sales and profit by category.
- Order-status distribution.
- Recorded sales by payment method and fulfilment method.
- Recorded sales by state.
- Top 10 products by recorded sales.

## 6. Key Findings

1. **Electronics & Mobiles is the leading category.** It records approximately ₹123.57M in sales and ₹26.31M in profit, making it the largest contributor among the five categories in the dataset.
2. **Most orders are delivered, while some orders require further review.** Delivered orders account for 8,147 orders (81.47%). Returned orders account for 485 (4.85%), and cancelled orders account for 500 (5.00%).
3. **UPI is the largest payment-method contributor** to recorded sales in the dataset.
4. **Amazon (FBA) is the largest fulfilment contributor** to recorded sales and recorded profit, followed by Seller Flex and Merchant (FBM).
5. **Maharashtra leads geographic performance** by recorded sales and recorded profit, with Karnataka and Delhi also among the leading states.

## 7. Business Recommendations

1. **Review Electronics & Mobiles performance at product level.** Since this category contributes approximately ₹123.57M in recorded sales, management should monitor product-level demand, stock availability, and profit margins to support planning.
2. **Investigate returns and cancellations.** Review the 485 returned and 500 cancelled orders by product, category, and fulfilment method. The dataset does not contain the reasons, so those reasons should be collected before deciding on corrective action.
3. **Review fulfilment and regional performance.** Study the processes behind Amazon (FBA)'s leading contribution and compare service and profitability across Maharashtra, Karnataka, and Delhi before making resource-allocation decisions.

## 8. How to Use the Dashboard

Open `Dashboard/Amazon_India_Management_Dashboard.pbix` in Power BI Desktop.

Select a chart element, such as a category, state, payment method, or fulfilment method, to cross-filter or highlight other visuals where visual interactions are enabled. Use the visual header or drill controls, where available, to inspect data at a different level. The monthly trend is displayed by month; the date hierarchy can also be used to view the data by year.

## 9. Limitations

- The dataset does not contain refund amounts, so recorded sales and profit cannot be interpreted as net realised revenue and final profit after returns or cancellations.
- Return and cancellation reasons are not provided. The analysis can identify counts and patterns, but cannot establish why an order was returned or cancelled.
- Category-wise return counts are counts, not category-specific return rates. A category-specific return rate would require dividing returned orders in that category by all orders in that category.
- The analysis is descriptive and based on the supplied historical dataset. It does not forecast future sales or establish causal relationships.
- The dashboard reports the fields available in the supplied dataset; it does not include customer-level or marketing-cost analysis.

## 10. Project Folder Structure

```text
SapphireIQ-Project/
├── README.md
├── Data/
│   └── Amazon Sales Data India.xlsx
├── Notebook/
│   └── Amazon India Sales Dashboard.ipynb
├── Dashboard/
│   └── Amazon_India_Management_Dashboard.pbix
└── Screenshots/
    └── Dashboard_Screenshot.png
```

Keep the original dataset unchanged in the `Data/` folder. The notebook is included as supporting work. The README, Power BI dashboard file, full dashboard screenshot, and original dataset are the main project materials. A PDF export of the dashboard may also be included if required by the project submission instructions.

**Note:** The file and folder names shown above should match the actual names in the submitted project. If a filename or extension differs on your computer, update the corresponding path in this README before submission.
