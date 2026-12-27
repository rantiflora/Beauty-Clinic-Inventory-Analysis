# Problem 4: What Should We Reorder, How Much, and When?
 
## 1. Business Problem
The system asks the team to reorder many items, but not all of those orders may be needed.
 
## 2. Stakeholder Question
> "Our budget is limited. What do we actually need to buy?"
> (Operations Manager)
 
## 3. Business Questions
| Query | Question |
|---|---|
| A | Are the system's reorder recommendations correct? |
| B | Which products really need to be reordered? |
| C | When should each one be ordered? |
| D | How many units and how much money, per supplier? |
 
## 4. Assumptions
- Analysis is by `Product_Name`, as of 10 November 2026.
- Expired stock is excluded. Near-expiry stock counts only up to what can be used in time.
- Pending orders are not counted as incoming stock because all of them are overdue.
- Lead time is each supplier's actual average.
- A product needs reordering when usable stock is at or below the reorder point (ROP).
- Order quantity covers lead time plus 60 days, rounded up to the supplier's minimum order quantity (MOQ).
 
## 5. Analysis
 
### Setup: reusable view
A view keeps the same business logic consistent across all queries.
 
```sql
CREATE OR REPLACE VIEW `beauty_clinic_inventory.v_reorder` AS
WITH pemakaian AS (
  SELECT p.Product_Name, SUM(m.Qty_Out) / 314 AS daily
  FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
  JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
  GROUP BY p.Product_Name
),
lead_time AS (
  SELECT Supplier_ID,
    AVG(DATE_DIFF(Actual_Arrival_Date, Order_Date, DAY)) AS lead_days
  FROM `beauty_clinic_inventory.clean_fact_purchase_orders`
  WHERE po_flag = 'OK' AND Actual_Arrival_Date IS NOT NULL
  GROUP BY Supplier_ID
),
stok AS (
  SELECT p.Product_Name, p.Supplier_ID, p.Usage_Type, p.Manufacturing_Cost_JPY,
    SUM(CASE
      WHEN p.Days_To_Expiry <= 0 THEN 0
      WHEN p.Stock_Status = 'Near Expiry (<30 Days)'
        THEN LEAST(GREATEST(p.Current_Stock, 0),
                   FLOOR(IFNULL(u.daily, 0) * p.Days_To_Expiry))
      ELSE GREATEST(p.Current_Stock, 0)
    END) AS usable,
    MAX(p.Reorder_Point_ROP) AS rop,
    LOGICAL_OR(STARTS_WITH(p.What_To_Reorder_Decision, 'REORDER')) AS system_reorder
  FROM `beauty_clinic_inventory.clean_dim_product_master` AS p
  LEFT JOIN pemakaian AS u USING (Product_Name)
  GROUP BY p.Product_Name, p.Supplier_ID, p.Usage_Type, p.Manufacturing_Cost_JPY
)
SELECT s.*, u.daily, l.lead_days, sp.Supplier_Name, sp.Standard_MOQ
FROM stok AS s
LEFT JOIN pemakaian AS u USING (Product_Name)
LEFT JOIN lead_time AS l USING (Supplier_ID)
LEFT JOIN `beauty_clinic_inventory.clean_dim_suppliers` AS sp USING (Supplier_ID);
```
 
### Query A: System recommendation audit
**Question answered:** Are the system's reorder recommendations correct?
 
**Purpose:** To avoid unnecessary purchases.
 
```sql
SELECT system_reorder, usable <= rop AS benar_perlu,
  COUNT(*) AS total_produk
FROM `beauty_clinic_inventory.v_reorder`
GROUP BY system_reorder, benar_perlu
ORDER BY system_reorder DESC, benar_perlu DESC;
```
 
**Result** ([full CSV](../results/04_query_a.csv))
 
| System says reorder | Really needed | Products |
|:-:|:-:|--:|
| Yes | Yes | 38 |
| Yes | No | 56 |
| No | No | 56 |
 
**Takeaway:** Of the 94 products the system flags for reorder, only 38 really need it.
 
### Query B: Reorder list
**Question answered:** Which products really need to be reordered?
 
**Purpose:** To build the shopping list.
 
```sql
SELECT Product_Name, Usage_Type, usable, rop,
  ROUND(daily, 2) AS pakai_per_hari
FROM `beauty_clinic_inventory.v_reorder`
WHERE usable <= rop
ORDER BY usable, daily DESC;
```
 
**Result, top 5 of 38** ([full CSV](../results/04_query_b.csv))
 
| Product | Usable stock | ROP | Daily usage |
|---|--:|--:|--:|
| Biotin Gummies (Regular) | 0 | 11 | 1.19 |
| Benzoyl Peroxide Wash (Clinic Jumbo) | 0 | 11 | 1.18 |
| Gold 24K Eye Patch (Regular) | 0 | 16 | 1.18 |
| Centella Ampoule (Travel) | 0 | 16 | 1.18 |
| Zinc Picolinate Tabs (Clinic Jumbo) | 0 | 10 | 1.15 |
 
**Takeaway:** 38 products need reordering, and 30 of them have no usable stock at all.
 
### Query C: Order timing
**Question answered:** When should each product be ordered?
 
**Purpose:** To set the order of action.
 
```sql
SELECT Product_Name, usable,
  ROUND(SAFE_DIVIDE(usable, daily), 1) AS cukup_hari,
  ROUND(lead_days, 1) AS lead_days,
  CASE
    WHEN usable = 0 THEN '1. Habis, pesan hari ini'
    WHEN SAFE_DIVIDE(usable, daily) <= lead_days THEN '2. Pesan sekarang'
    ELSE '3. Pesan segera'
  END AS prioritas
FROM `beauty_clinic_inventory.v_reorder`
WHERE usable <= rop
ORDER BY prioritas, cukup_hari;
```
 
**Result, summary** ([full CSV](../results/04_query_c.csv))
 
| Priority | Label in query | Products |
|---|---|--:|
| 1. Out of stock, order today | Habis, pesan hari ini | 30 |
| 2. Order now | Pesan sekarang | 0 |
| 3. Order soon | Pesan segera | 8 |
 
**Takeaway:** 30 products are urgent. The other 8 have enough stock to last beyond the supplier's lead time.
 
### Query D: Quantity and budget by supplier
**Question answered:** How many units and how much money, per supplier?
 
**Purpose:** To prepare purchase orders and the budget.
 
```sql
WITH pesanan AS (
  SELECT Supplier_Name, Manufacturing_Cost_JPY,
    GREATEST(CEIL((daily * (lead_days + 60) - usable) / Standard_MOQ), 1)
      * Standard_MOQ AS qty_pesan
  FROM `beauty_clinic_inventory.v_reorder`
  WHERE usable <= rop
)
SELECT Supplier_Name,
  COUNT(*) AS total_produk,
  SUM(qty_pesan) AS total_unit,
  SUM(qty_pesan * Manufacturing_Cost_JPY) AS biaya_jpy
FROM pesanan
GROUP BY Supplier_Name
ORDER BY biaya_jpy DESC;
```
 
**Result** ([full CSV](../results/04_query_d.csv))
 
| Supplier | Products | Units | Cost (JPY) |
|---|--:|--:|--:|
| Gangnam Bio-Med | 4 | 135 | 1,418,850 |
| Geneva Swiss | 5 | 150 | 1,292,600 |
| Seoul K-Beauty | 6 | 480 | 638,100 |
| Milan DermaTech | 3 | 120 | 606,750 |
| Nihon Pharma | 7 | 475 | 595,250 |
| Kyoto Bio-Ferment | 5 | 380 | 545,000 |
| Tokyo DermaLab | 4 | 275 | 466,500 |
| Osaka Botanical | 4 | 300 | 382,200 |
 
**Takeaway:** The total order is 2,315 units, about JPY 5.9 million.
 
## 6. Key Results
- System flags 94 products; only 38 really need reordering.
- 30 products are out of stock and 8 should be ordered soon.
- Estimated budget: JPY 5,945,250.
 
## 7. Insights
1. **SKU-level logic inflates reorders.** 56 flagged products still have enough stock in another batch.
2. **Reordering has been too late.** Most products that need ordering are already at zero.
3. **The biggest spend goes to suppliers that are often late** (Gangnam and Geneva).
 
## 8. Recommendations
1. Order the 30 out-of-stock products first, then the other 8.
2. Change the system logic from SKU level to product level.
3. Order earlier from import suppliers and keep buffer stock.
4. Confirm pending orders before raising new ones to avoid duplicates.
 
## 9. Limitations
- The 60-day coverage target is an assumption to agree with the team.
- Average usage does not capture promotions or demand spikes.
- Cost excludes shipping and import taxes.
