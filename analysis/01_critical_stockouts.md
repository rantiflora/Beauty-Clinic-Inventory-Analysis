# Problem 1: Which Stockouts Are Truly Critical?
 
## 1. Business Problem
Many products are flagged as out of stock, and the team cannot tell which ones need action first.
 
## 2. Stakeholder Question
> "So many items are out of stock. What should we worry about first?"
> (Clinic Operations Manager)
 
## 3. Business Questions
| Query | Question |
|---|---|
| A | How many SKUs are in each stock status? |
| B | Which out-of-stock products have no usable stock in any batch? |
| C | How fast does each product move? |
| D | Which critical products should be prioritized, and is an order already pending? |
 
## 4. Assumptions
- One product = one `Product_Name`, with both batches combined.
- Usable stock is stock that has not expired (near-expiry stock is included). Negative stock counts as 0.
- The reorder point (ROP) of a product is the highest ROP among its SKUs.
- Average daily usage = total `Qty_Out` / 314 days (1 January to 10 November 2026).
 
## 5. Analysis
 
### Query A: Stock status overview
**Question answered:** How many SKUs are in each stock status?
 
**Purpose:** To measure the size of the problem.
 
```sql
SELECT Stock_Status, COUNT(*) AS total_sku
FROM `beauty_clinic_inventory.clean_dim_product_master`
GROUP BY Stock_Status
ORDER BY total_sku DESC;
```
 
**Result**([full CSV](../results/01_query_a.csv))
 
| Stock_Status | total_sku |
|---|--:|
| Healthy Stock | 146 |
| Stockout (0 Stock) | 60 |
| Low Stock (Below ROP) | 34 |
| Expired (Write-Off) | 30 |
| Near Expiry (<30 Days) | 30 |
 
**Takeaway:** About half of all SKUs need attention, and 1 in 5 is out of stock.
 
### Query B: Real stockouts
**Question answered:** Which out-of-stock products have no usable stock in any batch?
 
**Purpose:** To separate real stockouts from false alarms.
 
```sql
WITH stock AS (
  SELECT Product_Name,
    COUNTIF(Stock_Status = 'Stockout (0 Stock)') AS stockout_sku,
    SUM(IF(Days_To_Expiry > 0, GREATEST(Current_Stock, 0), 0)) AS usable_stock,
    MAX(Reorder_Point_ROP) AS rop
  FROM `beauty_clinic_inventory.clean_dim_product_master`
  GROUP BY Product_Name
)
SELECT Product_Name, usable_stock, rop,
  CASE WHEN usable_stock = 0 THEN 'Critical'
       WHEN usable_stock <= rop THEN 'Low'
       ELSE 'Covered by other batch' END AS actual_status
FROM stock
WHERE stockout_sku > 0
ORDER BY usable_stock;
```
 
**Result** ([full CSV](../results/01_query_b.csv))
 
| actual_status | products |
|---|--:|
| Critical | 30 |
| Covered by other batch | 30 |
 
**Takeaway:** Only 30 of the 60 out-of-stock SKUs are real product stockouts. The other 30 are still covered by another batch.
 
### Query C: Product movement speed
**Question answered:** How fast does each product move?
 
**Purpose:** To find the products where a stockout has the biggest impact.
 
```sql
SELECT p.Product_Name, p.Usage_Type,
  SUM(m.Qty_Out) AS total_out,
  ROUND(SUM(m.Qty_Out) / 314, 2) AS avg_daily_out
FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
GROUP BY p.Product_Name, p.Usage_Type
ORDER BY avg_daily_out DESC;
```
 
**Result, top 5 of 150** ([full CSV](../results/01_query_c.csv))
 
| Product | total_out | avg_daily_out |
|---|--:|--:|
| L-Glutathione 500mg Caps (Clinic Jumbo) | 488 | 1.55 |
| Hydroquinone 4% Cream (Travel) | 472 | 1.50 |
| Matcha Cica Gel Cleanser (Travel) | 429 | 1.37 |
| Collagen Peptide Eye Cream (Travel) | 417 | 1.33 |
| UV Aqua Sunscreen SPF50+ (Travel) | 411 | 1.31 |
 
**Takeaway:** Retail products move faster than internal clinic items (about 0.85 vs 0.38 units per day on average).
 
### Query D: Priority list
**Question answered:** Which critical products should be prioritized, and is an order already pending?
 
**Purpose:** To give the team a clear action list.
 
```sql
WITH stock AS (
  SELECT Product_Name, Usage_Type,
    COUNTIF(Stock_Status = 'Stockout (0 Stock)') AS stockout_sku,
    SUM(IF(Days_To_Expiry > 0, GREATEST(Current_Stock, 0), 0)) AS usable_stock
  FROM `beauty_clinic_inventory.clean_dim_product_master`
  GROUP BY Product_Name, Usage_Type
),
sales AS (
  SELECT p.Product_Name, SUM(m.Qty_Out) AS total_out
  FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
  JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
  GROUP BY p.Product_Name
),
pending AS (
  SELECT p.Product_Name, SUM(o.Order_Qty) AS pending_qty
  FROM `beauty_clinic_inventory.clean_fact_purchase_orders` AS o
  JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
  WHERE o.Delivery_Status = 'In-Transit / Pending'
  GROUP BY p.Product_Name
)
SELECT s.Product_Name, s.Usage_Type,
  ROUND(x.total_out / 314, 2) AS avg_daily_out,
  IFNULL(o.pending_qty, 0) AS pending_qty
FROM stock AS s
LEFT JOIN sales AS x USING (Product_Name)
LEFT JOIN pending AS o USING (Product_Name)
WHERE s.stockout_sku > 0 AND s.usable_stock = 0
ORDER BY avg_daily_out DESC;
```
 
**Result, top 5 of 30** ([full CSV](../results/01_query_d.csv))
 
| Product | Usage_Type | avg_daily_out | pending_qty |
|---|---|--:|--:|
| Biotin 10000mcg Gummies (Regular) | Retail Product | 1.19 | 0 |
| Benzoyl Peroxide 5% Wash (Clinic Jumbo) | Retail Product | 1.18 | 0 |
| Gold 24K Eye Patch (Regular) | Retail Product | 1.18 | 0 |
| Centella Ampoule (Travel) | Retail Product | 1.18 | 0 |
| Zinc Picolinate Tabs (Clinic Jumbo) | Retail Product | 1.15 | 0 |
 
**Takeaway:** 27 of the 30 critical products have no pending order.
 
## 6. Insights
1. **SKU-level status overstates urgency.** Half of the 60 stockout alerts are covered by another batch.
2. **The real risk is the lack of incoming supply.** Most critical products (27 of 30) have nothing on order.
3. **Sales speed alone is not enough to set priority.** 8 critical products are internal clinic items. They generate no direct sales in this data, but a shortage could disrupt treatments.
 
## 7. Recommendations
1. Order the 27 critical products that have no pending order, starting with internal clinic items and the fastest-moving retail products.
2. Follow up on the 3 pending orders instead of placing duplicate ones.
3. Report stock status at product level (all batches combined), not only at SKU level.
 
## 8. Limitations
- Stock levels are a single snapshot as of 10 November 2026.
- There are no stockout dates, so lost sales cannot be measured.
- Daily usage is a simple average and may understate demand for products that ran out.
- The data does not link clinic items to specific treatments, so the impact on procedures is an assumption to confirm with the clinic team.
