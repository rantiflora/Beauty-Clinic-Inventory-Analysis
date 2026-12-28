# Power BI Dashboard

A three-page report that turns the SQL analysis into a view the clinic team can act on.

**File:** `clinic_inventory_dashboard.pbix` (open with Power BI Desktop)

> Built on a synthetic, AI-generated practice dataset. Data period: 1 January to 10 November 2026.

## Data Model
- `suppliers` to `product master` (Supplier_ID, one to many)
- `product master` to `stock movements` (Product_ID, one to many)
- `product master` to `purchase orders` (Product_ID, one to many)

The reorder visuals use the exported results of the SQL reorder analysis.

## Page 1: Overview and Stock
![Overview and Stock](01_overview_stock.png)

- **Shows:** stock value, expired and near-expiry value, critical products.
- **Insight:** 30 products have no usable stock, and 41.8% of stock value is expired or near expiry.
- **Action:** reorder critical products first, apply FEFO and set expiry alerts.

## Page 2: Supplier and Reorder
![Supplier and Reorder](02_supplier_reorder.png)

- **Shows:** late delivery rate, pending orders, reorder budget and reorder list.
- **Insight:** 55.7% of delivered orders arrived late, and all 18 pending orders are overdue.
- **Action:** verify pending orders first and plan with actual lead times.

## Page 3: Discount
![Discount](03_discount.png)

- **Shows:** margin and average quantity by discount level, total discount cost.
- **Insight:** quantity stays around 8 units while margin falls from 66.1% to 60.3%.
- **Action:** test lower discounts and track transaction count and quantity.

## Main Measures (DAX)
Stock Value, Expired Value, Near-Expiry Value, Value at Risk %, Critical Products, Late PO Rate, Pending POs, Margin %, Discount Cost.
