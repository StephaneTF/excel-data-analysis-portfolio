# Regional Sales Report

## Business objective

Compare sales across regions and product categories. Determine
whether the leading region sold more because it had more transactions
or because its average sale was higher.

## Dataset and workbook

[View the Excel workbook](./regional_sales_report.xlsx)

The dataset contains 1,000 fictional transactions from December 2026,
covering four regions and three product categories.

- **Sales Data** contains one row per transaction.
- **Regional Report** compares total sales, transaction counts, and
  average sales by region, with a breakdown by product category.
- **Quality Checks** reconciles report totals and transaction counts
  against the source data.

## Excel methods

`SUMIF` and `COUNTIF` calculate sales and transaction counts by region.
Average sale is total sales divided by transaction count. `SUMIFS`
calculates sales for each region-category pair, using mixed references
so the same formula can be copied across and down.

## Findings

- **Western led regional sales at $21,500.** All four regions recorded
  250 transactions. Western's average sale of $86 was the highest,
  compared with $80 for Atlantic, the second-highest region.
- **Paper led category sales at $25,872**, followed by Planning at
  $25,628 and Writing at $25,500.

## Verify the report

1. On **Regional Report**, add Western's Paper ($7,224), Writing
   ($7,122), and Planning ($7,154) sales to verify its $21,500 total.
2. On **Quality Checks**, confirm that the source contains 1,000
   transactions and $77,000 in sales, and that all three differences
   equal zero.
