# Superstore Sales Analysis

Analysis of a retail superstore's sales data (2014–2017) to find what drives profit and where the business is losing money. Built with Excel and Power BI.

![Dashboard](dashboard.png)

## Business Question

Sales grew 52% over four years, but total profit margin is only 12.5%. Which products, regions, and discount levels are hurting profit, and what should the store change?

## Dataset

- **Source:** [Superstore Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Size:** 9,994 rows, 21 columns (9,993 rows after cleaning)
- **Period:** January 2014 to December 2017
- **Contents:** orders, customers, regions, products, sales, quantity, discount, profit
- **Grain:** each row is one product within one order

## Tools

- **Excel:** Power Query, Pivot Tables, Calculated Fields, Conditional Formatting, formulas
- **Power BI Desktop:** DAX measures, interactive charts, slicers, conditional formatting

## Data Cleaning

| Issue | What I did |
|---|---|
| Dates were in US format (MM/DD/YYYY) but read as DD/MM/YYYY, causing errors | Imported through Power Query and converted using the English (United States) locale |
| Missing values | Checked every column with `COUNTBLANK`; none found |
| Duplicates | Removed 1 duplicate row (9,994 to 9,993 rows) |
| Invalid values | Checked min and max of Sales, Quantity, Discount; all valid. Max sale of 22,638 is an outlier but a real sale, so it was kept |
| Shipping dates | Created a `Days to Ship` column (range 0 to 7 days, no negatives) |

## Key Metrics

| Total Sales | Total Profit | Profit Margin | Orders |
|---|---|---|---|
| 22,96,919 | 2,86,409 | 12.5% | about 5,009 |

## Key Findings

**1. Furniture sells a lot but earns very little.**
Furniture and Office Supplies have similar sales (about 7.4 lakh and 7.2 lakh), but Furniture's profit margin is only 2.5% against 17.0% for Office Supplies.

**2. Tables and Bookcases are losing money.**
Tables lose 17,725 (margin -8.6%) and Bookcases lose 3,473 (margin -3.0%). Tables alone wipe out almost all of Furniture's profit. Supplies also loses money (-1,189) despite a low discount, which points to a pricing or cost issue rather than discounting.

**3. Discounts of 30% or more always lose money.**
- 0% discount: +30% margin
- 80% discount: -180% margin
- Orders with 0 to 20% discount earned 4,21,773 in profit; orders with 30%+ discount lost 1,35,363, wiping out about one third of that profit.

**4. Central is the weakest region.**
Central has the lowest margin and the highest average discount (24% vs 11% in West, the best region). It is also the only region where Furniture loses money (-2,871).

**5. Sales grew 52% from 2014 to 2017, with a dip in 2015.**
Office Supplies grew fastest (62%), then Technology (55%) and Furniture (37%). Technology is the largest category.

## Recommendations

1. **Cap discounts at 20%.** Every discount level of 30% or more lost money.
2. **Review pricing and discounts on Tables and Bookcases.**
3. **Investigate Supplies pricing and product costs.**
4. **Reduce heavy discounting in the Central region** and learn from how the West region operates.
5. **Keep growing Office Supplies and Technology,** which are profitable and fast-growing.

## Dashboard

The Power BI dashboard includes:
- KPI cards: Total Sales, Total Profit, Profit Margin, Total Orders
- Sales trend by category (line chart)
- Profit by sub-category (losses in red)
- Profit margin by discount level (losses in red)
- Year and Region slicers that filter every visual

DAX measures used:

```
Total Sales   = SUM(Superstore[Sales])
Total Profit  = SUM(Superstore[Profit])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Total Orders  = DISTINCTCOUNT(Superstore[Order ID])
```

## Files

- `Superstore_Project.xlsx`: cleaned data and pivot table analysis
- `superstore_dashboard.pbix`: Power BI dashboard
- `dashboard.png`: dashboard screenshot

## What I Learned

- Always check data types: a wrong date format silently changes results
- Compare profit margin, not just sales; more sales did not mean more profit
- A pattern is a clue, not proof: discounts appear to be a major cause of losses, but not the only one (Supplies)
- Drill down from category to sub-category to find the real cause
