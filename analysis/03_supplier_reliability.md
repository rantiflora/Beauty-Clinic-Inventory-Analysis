# Problem 3: Which Suppliers Are the Least Reliable?
 
## 1. Business Problem
Deliveries often arrive late, which puts the clinic at risk of running out of stock.
 
## 2. Stakeholder Question
> "Why do our orders take so long to arrive? Do we have a supplier problem?"
> (Purchasing Manager)
 
## 3. Business Questions
| Query | Question |
|---|---|
| A | How often are purchase orders late? |
| B | Which suppliers are late most often and by how long? |
| C | Does performance differ by supplier origin? |
| D | Which orders have not arrived although they are past the expected date? |
 
## 4. Assumptions
- An order is late when `Supplier_Delay_Days` is greater than 0.
- Queries B and C exclude pending orders and orders flagged with an invalid arrival date.
- Overdue days are counted up to 10 November 2026.
 
## 5. Analysis
 
### Query A: Delivery status overview
**Question answered:** How often are purchase orders late?
 
**Purpose:** To measure the size of the problem.
 
```sql
SELECT Delivery_Status,
  COUNT(*) AS total_po,
  ROUND(COUNT(*) * 100 / SUM(COUNT(*)) OVER (), 1) AS persen
FROM `beauty_clinic_inventory.clean_fact_purchase_orders`
GROUP BY Delivery_Status
ORDER BY total_po DESC;
```
 
**Result** ([full CSV](../results/03_query_a.csv))
 
| Delivery_Status | Orders | Share |
|---|--:|--:|
| On-Time Delivery | 261 | 43.5% |
| Severe Customs Delay (3d+) | 171 | 28.5% |
| Minor Delay (1-2d) | 150 | 25.0% |
| In-Transit / Pending | 18 | 3.0% |
 
**Takeaway:** More than half of all purchase orders (53.5%) are marked as delayed.
 
### Query B: Supplier performance
**Question answered:** Which suppliers are late most often and by how long?
 
**Purpose:** To decide which suppliers need a review.
 
```sql
SELECT s.Supplier_Name, s.Supplier_Origin,
  COUNT(*) AS total_po,
  ROUND(COUNTIF(o.Supplier_Delay_Days > 0) * 100 / COUNT(*), 1) AS persen_telat,
  ROUND(AVG(o.Supplier_Delay_Days), 2) AS rata_delay,
  s.Contract_Lead_Time_Days AS lead_time_kontrak,
  ROUND(AVG(DATE_DIFF(o.Actual_Arrival_Date, o.Order_Date, DAY)), 1) AS lead_time_aktual
FROM `beauty_clinic_inventory.clean_fact_purchase_orders` AS o
JOIN `beauty_clinic_inventory.clean_dim_suppliers` AS s USING (Supplier_ID)
WHERE o.po_flag = 'OK' AND o.Actual_Arrival_Date IS NOT NULL
GROUP BY s.Supplier_Name, s.Supplier_Origin, s.Contract_Lead_Time_Days
ORDER BY persen_telat DESC;
```
 
**Result** ([full CSV](../results/03_query_b.csv))
 
| Supplier | Orders | Late % | Avg delay (days) | Contract lead time | Actual lead time |
|---|--:|--:|--:|--:|--:|
| Milan DermaTech | 32 | 90.6 | 3.72 | 10 | 13.7 |
| Geneva Swiss | 26 | 88.5 | 3.92 | 10 | 13.9 |
| Gangnam Bio-Med | 92 | 87.0 | 3.57 | 9 | 12.6 |
| Seoul K-Beauty | 88 | 78.4 | 3.16 | 8 | 11.2 |
| Nihon Pharma | 86 | 43.0 | 0.65 | 6 | 6.7 |
| Kyoto Bio-Ferment | 101 | 37.6 | 0.60 | 6 | 6.6 |
| Osaka Botanical | 66 | 33.3 | 0.50 | 5 | 5.5 |
| Tokyo DermaLab | 82 | 25.6 | 0.40 | 5 | 5.4 |
 
**Takeaway:** Milan is late most often, Geneva has the longest average delay, and Tokyo is the most reliable.
 
### Query C: Performance by origin
**Question answered:** Does performance differ by supplier origin?
 
**Purpose:** To test whether imported supply carries more risk.
 
```sql
SELECT s.Supplier_Origin,
  COUNT(*) AS total_po,
  ROUND(COUNTIF(o.Supplier_Delay_Days > 0) * 100 / COUNT(*), 1) AS persen_telat,
  ROUND(COUNTIF(o.Supplier_Delay_Days >= 3) * 100 / COUNT(*), 1) AS persen_telat_parah,
  ROUND(AVG(o.Supplier_Delay_Days), 2) AS rata_delay
FROM `beauty_clinic_inventory.clean_fact_purchase_orders` AS o
JOIN `beauty_clinic_inventory.clean_dim_suppliers` AS s USING (Supplier_ID)
WHERE o.po_flag = 'OK' AND o.Actual_Arrival_Date IS NOT NULL
GROUP BY s.Supplier_Origin
ORDER BY persen_telat DESC;
```
 
**Result** ([full CSV](../results/03_query_c.csv))
 
| Origin | Orders | Late % | Severe % (3+ days) | Avg delay (days) |
|---|--:|--:|--:|--:|
| Europe Medical Import | 58 | 89.7 | 74.1 | 3.81 |
| South Korea Import | 180 | 82.8 | 70.0 | 3.37 |
| Japan Domestic | 335 | 35.2 | 0.0 | 0.55 |
 
**Takeaway:** Imported orders are late far more often, and every delay of 3 days or more comes from import suppliers.
 
### Query D: Overdue pending orders
**Question answered:** Which orders have not arrived although they are past the expected date?
 
**Purpose:** To create a follow-up list.
 
```sql
SELECT o.PO_Number, s.Supplier_Name, o.Order_Date,
  o.Expected_Arrival_Date, o.Order_Qty,
  DATE_DIFF(DATE '2026-11-10', o.Expected_Arrival_Date, DAY) AS hari_lewat
FROM `beauty_clinic_inventory.clean_fact_purchase_orders` AS o
JOIN `beauty_clinic_inventory.clean_dim_suppliers` AS s USING (Supplier_ID)
WHERE o.Delivery_Status = 'In-Transit / Pending'
ORDER BY hari_lewat DESC;
```
 
**Result, top 5 of 18** ([full CSV](../results/03_query_d.csv))
 
| PO number | Supplier | Expected arrival (2026) | Days overdue |
|---|---|---|--:|
| PO-2026-1378 | Geneva Swiss | 19 Jan | 295 |
| PO-2026-1570 | Seoul K-Beauty | 21 Jan | 293 |
| PO-2026-1186 | Nihon Pharma | 22 Jan | 292 |
| PO-2026-1346 | Gangnam Bio-Med | 17 Feb | 266 |
| PO-2026-1154 | Osaka Botanical | 24 Feb | 259 |
 
**Takeaway:** All 18 pending orders are overdue, 14 of them by more than 90 days.
 
## 6. Key Results
- 573 delivered orders have valid dates, and 319 of them (55.7%) arrived late.
- Late rate: Europe 89.7%, South Korea 82.8%, Japan 35.2%.
- Average delay: Europe 3.8 days, South Korea 3.4 days, Japan 0.55 days.
- Overdue pending orders: 18 of 18.
 
## 7. Insights
1. **Delays are concentrated in import suppliers.**
2. **Contract lead times for imports are too optimistic.** Actual deliveries take about 3 to 4 days longer.
3. **Old pending orders should not be counted as incoming stock.** They may be cancelled or not updated. This also applies to the 3 pending orders in Problem 1.
 
## 8. Recommendations
1. Verify the 18 pending orders, then close or reorder them.
2. Plan reorders with actual lead times instead of contract lead times.
3. Keep buffer stock for critical imported items.
4. Agree on on-time delivery targets with import suppliers and track them monthly.
 
## 9. Limitations
- The cause of each delay is not recorded, so the "customs" label cannot be confirmed.
- Europe has far fewer orders (58) than Japan (335).
- 9 orders with invalid arrival dates are excluded from Queries B and C.
- There is no data on product quality or price comparison.
