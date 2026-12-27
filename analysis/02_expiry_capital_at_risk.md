# Problem 2: How Much Capital Is Lost or at Risk from Expiry?
 
## 1. Business Problem
A large share of stock has expired or is close to expiry, so the clinic's money is tied up or already lost.
 
## 2. Stakeholder Question
> "Why is there so much expired stock? Are we losing a lot of money?"
> (Finance Manager)
 
## 3. Business Questions
| Query | Question |
|---|---|
| A | How much capital sits in each stock status? |
| B | Which category holds the most expired and near-expiry value? |
| C | How much near-expiry stock is unlikely to be used in time? |
| D | Was any stock moved after its expiry date? |
 
## 4. Assumptions
- Capital value = stock x `Manufacturing_Cost_JPY`. Negative stock counts as 0.
- Stock is a snapshot as of 10 November 2026.
- Daily usage = total `Qty_Out` / 314 days, with both batches combined.
- The near-expiry batch is used first (FEFO: first expired, first out).
 
## 5. Analysis
 
### Query A: Capital by stock status
**Question answered:** How much capital sits in each stock status?
 
**Purpose:** To measure the size of the problem in money.
 
```sql
SELECT Stock_Status,
  COUNT(*) AS total_sku,
  SUM(GREATEST(Current_Stock, 0)) AS total_unit,
  SUM(GREATEST(Current_Stock, 0) * Manufacturing_Cost_JPY) AS nilai_modal_jpy
FROM `beauty_clinic_inventory.clean_dim_product_master`
GROUP BY Stock_Status
ORDER BY nilai_modal_jpy DESC;
```
 
**Result** ([full CSV](../results/02_query_a.csv))
 
| Stock_Status | SKUs | Units | Capital (JPY) |
|---|--:|--:|--:|
| Healthy Stock | 146 | 13,171 | 42,723,240 |
| Expired (Write-Off) | 30 | 5,333 | 18,238,450 |
| Near Expiry (<30 Days) | 30 | 3,708 | 13,081,530 |
| Low Stock (Below ROP) | 34 | 289 | 973,400 |
| Stockout (0 Stock) | 60 | 0 | 0 |
 
**Takeaway:** Expired and near-expiry stock is worth JPY 31.3 million, about 42% of the JPY 75 million total.
 
### Query B: Value by category
**Question answered:** Which category holds the most expired and near-expiry value?
 
**Purpose:** To decide where to focus first.
 
```sql
SELECT Category,
  SUM(IF(Stock_Status = 'Expired (Write-Off)',
      Current_Stock * Manufacturing_Cost_JPY, 0)) AS expired_jpy,
  SUM(IF(Stock_Status = 'Near Expiry (<30 Days)',
      Current_Stock * Manufacturing_Cost_JPY, 0)) AS near_expiry_jpy
FROM `beauty_clinic_inventory.clean_dim_product_master`
GROUP BY Category
ORDER BY expired_jpy DESC;
```
 
**Result** ([full CSV](../results/02_query_b.csv))
 
| Category | Expired (JPY) | Near expiry (JPY) |
|---|--:|--:|
| Doctor Treatment | 13,197,010 | 8,808,030 |
| Skincare | 3,400,900 | 2,507,530 |
| Pharma & Prescription | 1,640,540 | 1,765,970 |
 
**Takeaway:** Doctor Treatment items account for JPY 22 million, about 70% of the expired and near-expiry value.
 
### Query C: Near-expiry stock at risk
**Question answered:** How much near-expiry stock is unlikely to be used in time?
 
**Purpose:** To find the items that need action now.
 
```sql
WITH pemakaian AS (
  SELECT p.Product_Name, SUM(m.Qty_Out) / 314 AS pakai_per_hari
  FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
  JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
  GROUP BY p.Product_Name
),
hitung AS (
  SELECT p.Product_Name, p.Category, p.Current_Stock, p.Days_To_Expiry,
    p.Manufacturing_Cost_JPY,
    GREATEST(p.Current_Stock
      - FLOOR(IFNULL(u.pakai_per_hari, 0) * p.Days_To_Expiry), 0) AS unit_berisiko
  FROM `beauty_clinic_inventory.clean_dim_product_master` AS p
  LEFT JOIN pemakaian AS u USING (Product_Name)
  WHERE p.Stock_Status = 'Near Expiry (<30 Days)'
)
SELECT Product_Name, Category, Current_Stock, Days_To_Expiry, unit_berisiko,
  unit_berisiko * Manufacturing_Cost_JPY AS nilai_berisiko_jpy,
  SUM(unit_berisiko * Manufacturing_Cost_JPY) OVER () AS total_berisiko_jpy
FROM hitung
ORDER BY nilai_berisiko_jpy DESC;
```
 
**Result, top 5 of 30** ([full CSV](../results/02_query_c.csv))
 
| Product | Stock | Days left | Units at risk | Value at risk (JPY) |
|---|--:|--:|--:|--:|
| TCA 35% Peel (Clinic Jumbo) | 190 | 18 | 184 | 2,027,680 |
| Profhilo H+L (Regular) | 162 | 28 | 151 | 1,993,200 |
| HA Dermal Filler (Clinic Jumbo) | 134 | 8 | 132 | 1,663,200 |
| Vitaran PN (Regular) | 121 | 5 | 120 | 1,170,000 |
| Botulinum Toxin 100U (Travel) | 144 | 7 | 141 | 755,760 |
 
**Takeaway:** About 3,409 of 3,708 near-expiry units may not be used in time, worth around JPY 12.3 million.
 
### Query D: Movements after expiry
**Question answered:** Was any stock moved after its expiry date?
 
**Purpose:** To check patient safety and record quality.
 
```sql
SELECT m.Movement_ID, p.Product_Name, m.Movement_Type, m.Movement_Date,
  p.Expiry_Date,
  DATE_DIFF(m.Movement_Date, p.Expiry_Date, DAY) AS hari_lewat_expired,
  m.Qty_Out
FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
WHERE m.Movement_Date > p.Expiry_Date
ORDER BY hari_lewat_expired DESC;
```
 
**Result, top 5 of 12** ([full CSV](../results/02_query_d.csv))
 
| Product | Movement | Days past expiry | Qty |
|---|---|--:|--:|
| Vitaran PN (Travel) | Doctor Procedure Usage | 117 | 3 |
| Yuzu Vitamin C Drop (Travel) | Patient Retail Sale | 97 | 1 |
| L-Glutathione Caps (Travel) | Patient Retail Sale | 91 | 2 |
| Yuzu Vitamin C Drop (Travel) | Patient Retail Sale | 53 | 3 |
| Propolis Lip Mask (Regular) | Patient Retail Sale | 53 | 1 |
 
**Takeaway:** 12 transactions (19 units) are recorded after the expiry date: 10 retail sales and 2 doctor procedures.
 
## 6. Key Results
- Total stock value: JPY 75 million.
- Expired: JPY 18.2 million (30 SKUs).
- Near expiry: JPY 13.1 million (30 SKUs).
- Expired and near expiry combined: JPY 31.3 million (about 42%).
- Doctor Treatment share of that value: about 70%.
- Near-expiry units at risk: 3,409 of 3,708 (about JPY 12.3 million).
- Transactions after expiry: 12 (19 units).
 
## 7. Insights
1. **The loss is not over yet.** About 94% of near-expiry value is also at risk of being written off.
2. **The money is concentrated in treatment items.** High unit costs make them the priority.
3. **Expiry control is weak.** Movements after expiry point to a process or recording gap.
 
## 8. Recommendations
1. Separate expired stock from active stock and verify the 12 transactions with the clinic team.
2. Handle high-value treatment items first: use them where clinically appropriate or ask suppliers about returns.
3. Try bundles or promotions for skincare before it expires.
4. Set expiry alerts at 90, 60 and 30 days, apply FEFO, and review purchase quantities.
 
## 9. Limitations
- Units at risk are estimates based on average daily usage.
- Value is measured at manufacturing cost, not selling price.
- There is no data on supplier return policies.
- Movements after expiry could be data entry errors and need to be verified.
