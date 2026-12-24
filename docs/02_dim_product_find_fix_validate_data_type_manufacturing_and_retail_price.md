### Find
Added a temporary column with `Value.Is([column], type text)` and filtered TRUE to find text stored in numeric columns.

| Column | Finding | Rows |
|---|---|---|
| Manufacturing_Cost_JPY | Text with ¥ symbol and commas | 18 |
| Retail_Unit_Price_JPY | Text with "JPY" prefix and commas | 15 |
| Retail_Unit_Price_JPY | Text "FREE (Doctor Use)" | 3 |

### Fix
1. Changed both columns to Text.
2. Replaced "FREE (Doctor Use)" with 0.
3. Removed "¥", "JPY" and commas.
4. Trimmed extra spaces.
5. Changed both columns to Whole Number.

### Validate
| Check | Result |
|---|---|
| Data type | Whole Number |
| Errors | 0 |
| Empty values | 0 |
| Row count | 300 |

**Note:** two outliers (SKU-043 price, SKU-133 cost) will be fixed in a separate step.
