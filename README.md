# Beauty Clinic Inventory Analysis

End-to-end inventory analysis for a Japanese-style beauty clinic: data cleaning, SQL analysis and a Power BI dashboard.

> **Note:** This project uses a synthetic, AI-generated dataset created for practice. It does not contain real clinic or patient data.

## Business Problem
The clinic faces stockouts, expiring stock and late deliveries, and does not know whether its discounts work.

## Tools
- **Power Query:** data cleaning
- **BigQuery (SQL):** business analysis
- **Power BI (DAX):** dashboard

## Data
| Table | Rows | Content |
|---|--:|---|
| Product master | 300 | SKU, stock, cost, price, expiry |
| Suppliers | 8 | Origin, lead time, MOQ |
| Purchase orders | 600 | Order and arrival dates, delays |
| Stock movements | 5,000 | Retail sales and clinic usage |

Period: 1 January to 10 November 2026. Currency: JPY.

## Process
1. **Cleaning:** removed duplicates, fixed data types and text, handled missing values and flagged invalid records. See [docs](docs).
2. **Analysis:** answered five business questions with SQL.
3. **Dashboard:** built a three-page Power BI report.

## Business Questions and Key Findings
| # | Question | Key finding |
|:-:|---|---|
| 1 | [Which stockouts are truly critical?](analysis/01_critical_stockouts.md) | Only 30 of 60 out-of-stock SKUs are real product stockouts |
| 2 | [How much capital is lost or at risk from expiry?](analysis/02_expiry_capital_at_risk.md) | 41.8% of stock value is expired or near expiry |
| 3 | [Which suppliers are least reliable?](analysis/03_supplier_reliability.md) | Imports are late far more often than domestic orders |
| 4 | [What should we reorder?](analysis/04_reorder_plan.md) | Only 38 of 94 system reorder flags are needed |
| 5 | [Are discounts worth it?](analysis/05_discount_effectiveness.md) | Quantity stays flat while margin falls from 66.1% to 60.3% |

## Dashboard
### Overview and Stock
![Overview and Stock](dashboard/01_overview_stock.png)

### Supplier and Reorder
![Supplier and Reorder](dashboard/02_supplier_reorder.png)

### Discount
![Discount](dashboard/03_discount.png)

## Recommendations
1. Reorder the critical products first and check stock at product level, not SKU level.
2. Apply FEFO and set expiry alerts at 90, 60 and 30 days.
3. Verify the 18 overdue pending orders and plan with actual lead times.
4. Test lower discounts and track the results.

## Limitations
- Stock is a single snapshot, so lost sales cannot be measured.
- There is no patient ID, so discount effects on loyalty are unknown.
- Delay causes are not recorded.

## Repository Structure
```
analysis/   SQL analysis for each business question
dashboard/  Power BI file and screenshots
data/       Datasets
docs/       Data cleaning notes
results/    Query results (CSV)
```

## Author
**Putri Surantih (Ranti)**, aspiring data analyst with 3 years of experience in beauty clinic inventory and sales reporting.
