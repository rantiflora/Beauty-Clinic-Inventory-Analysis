# Problem 5: Are Discounts Worth It?
 
## 1. Business Problem
The clinic gives discounts often, but does not know whether they increase sales or only reduce profit.
 
## 2. Stakeholder Question
> "We give discounts all the time. Is it actually doing anything?"
> (Marketing Manager)
 
## 3. Business Questions
| Query | Question |
|---|---|
| A | Do patients buy more when there is a discount? |
| B | How much does margin drop in each category? |
| C | For the same product, does quantity rise when discounted? |
| D | How much money is spent on discounts? |
 
## 4. Assumptions
- Only `Patient Retail Sale` transactions are included.
- Margin = profit / net sales.
- Discount value = quantity x retail price x discount percentage.
- The data covers 1 January to 10 November 2026.
 
## 5. Analysis
 
### Query A: Results by discount level
**Question answered:** Do patients buy more when there is a discount?
 
**Purpose:** To compare the outcome of each discount level.
 
```sql
SELECT Discount_Pct,
  COUNT(*) AS total_transaksi,
  ROUND(AVG(Qty_Out), 2) AS rata_qty,
  ROUND(AVG(Profit_Amount_JPY), 0) AS rata_profit,
  ROUND(SUM(Profit_Amount_JPY) * 100 / SUM(Net_Amount_JPY), 1) AS margin_persen
FROM `beauty_clinic_inventory.clean_fact_stock_movements`
WHERE Movement_Type = 'Patient Retail Sale'
GROUP BY Discount_Pct
ORDER BY Discount_Pct;
```
 
**Result** ([full CSV](../results/05_query_a.csv))
 
| Discount | Transactions | Avg quantity | Avg profit (JPY) | Margin % |
|--:|--:|--:|--:|--:|
| 0% | 1,514 | 8.01 | 25,143 | 66.1 |
| 5% | 765 | 7.81 | 22,487 | 64.4 |
| 10% | 805 | 7.91 | 21,872 | 62.3 |
| 15% | 728 | 8.12 | 19,385 | 60.3 |
 
**Takeaway:** Quantity stays at about 8 units, while margin falls from 66% to 60%.
 
### Query B: Margin by category
**Question answered:** How much does margin drop in each category?
 
**Purpose:** To check that the pattern is not caused by product mix between categories.
 
```sql
SELECT p.Category, m.Discount_Pct,
  ROUND(AVG(m.Qty_Out), 2) AS rata_qty,
  ROUND(SUM(m.Profit_Amount_JPY) * 100 / SUM(m.Net_Amount_JPY), 1) AS margin_persen
FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
WHERE m.Movement_Type = 'Patient Retail Sale'
GROUP BY p.Category, m.Discount_Pct
ORDER BY p.Category, m.Discount_Pct;
```
 
**Result** ([full CSV](../results/05_query_b.csv))
 
| Category | Discount | Avg quantity | Margin % |
|---|--:|--:|--:|
| Pharma & Prescription | 0% | 8.01 | 66.4 |
| Pharma & Prescription | 5% | 7.88 | 64.8 |
| Pharma & Prescription | 10% | 7.96 | 62.5 |
| Pharma & Prescription | 15% | 7.65 | 60.8 |
| Skincare | 0% | 8.01 | 66.0 |
| Skincare | 5% | 7.77 | 64.2 |
| Skincare | 10% | 7.89 | 62.2 |
| Skincare | 15% | 8.36 | 60.0 |
 
**Takeaway:** Margin falls in both categories, and quantity does not rise consistently.
 
### Query C: Same-product comparison
**Question answered:** For the same product, does quantity rise when discounted?
 
**Purpose:** To make a fairer comparison.
 
```sql
WITH per_produk AS (
  SELECT p.Product_Name,
    AVG(IF(m.Discount_Pct > 0, m.Qty_Out, NULL)) AS qty_diskon,
    AVG(IF(m.Discount_Pct = 0, m.Qty_Out, NULL)) AS qty_normal
  FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
  JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
  WHERE m.Movement_Type = 'Patient Retail Sale'
  GROUP BY p.Product_Name
)
SELECT COUNT(*) AS total_produk,
  COUNTIF(qty_diskon > qty_normal) AS qty_naik,
  COUNTIF(qty_diskon < qty_normal) AS qty_turun,
  COUNTIF(qty_diskon = qty_normal) AS qty_sama,
  ROUND(AVG(qty_diskon), 2) AS rata_diskon,
  ROUND(AVG(qty_normal), 2) AS rata_normal
FROM per_produk
WHERE qty_diskon IS NOT NULL AND qty_normal IS NOT NULL;
```
 
**Result** ([full CSV](../results/05_query_c.csv))
 
| Products | Quantity up | Quantity down | Same | Avg discounted | Avg full price |
|--:|--:|--:|--:|--:|--:|
| 114 | 57 | 55 | 2 | 7.86 | 7.85 |
 
**Takeaway:** Half of the products sell more per transaction and half sell less. On average there is practically no difference.
 
### Query D: Cost of discounts
**Question answered:** How much money is spent on discounts?
 
**Purpose:** To measure the impact in money.
 
```sql
SELECT p.Category,
  ROUND(SUM(m.Qty_Out * p.Retail_Unit_Price_JPY * m.Discount_Pct), 0) AS biaya_diskon_jpy,
  SUM(m.Profit_Amount_JPY) AS total_profit_jpy
FROM `beauty_clinic_inventory.clean_fact_stock_movements` AS m
JOIN `beauty_clinic_inventory.clean_dim_product_master` AS p USING (Product_ID)
WHERE m.Movement_Type = 'Patient Retail Sale'
GROUP BY p.Category
ORDER BY biaya_diskon_jpy DESC;
```
 
**Result, rounded** ([full CSV](../results/05_query_d.csv))
 
| Category | Discount cost (JPY) | Profit (JPY) |
|---|--:|--:|
| Skincare | 5.31 million | 52.70 million |
| Pharma & Prescription | 3.36 million | 34.28 million |
 
**Takeaway:** Discounts cost about JPY 8.7 million, equal to roughly 10% of retail profit.
 
## 6. Key Results
- 3,812 retail transactions, about 60% of them discounted.
- Average quantity is about 8 units with or without a discount.
- Margin is 66.1% without a discount and 60.3% at a 15% discount.
- Total discount cost is about JPY 8.7 million.
 
## 7. Insights
1. **Discounts do not appear to increase quantity per transaction.**
2. **Bigger discounts mean lower margins.**
3. **Most transactions are discounted**, so the effect on profit is significant.
 
## 8. Recommendations
1. Test lower discounts on a set of products and monitor transaction count and quantity.
2. Use discounts for a clear goal, such as near-expiry skincare.
3. Record the reason for each discount and a patient ID, so the effect can be measured.
 
## 9. Limitations
- There is no patient ID, so effects on loyalty or new patients cannot be measured.
- Discounts may increase the number of transactions, which this data cannot prove.
- This is a historical comparison, not an experiment.
- Prescription products may have promotion rules that need to be checked with the clinic team.
