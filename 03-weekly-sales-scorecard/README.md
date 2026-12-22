# Weekly Sales Scorecard

## Business objective

Give a store manager a one-page view of daily sales and show how
many weekdays have reported. This helps the manager interpret
the sales figures while a report is still pending.

## Workbook

- **Daily Sales** contains five fictional weekday records, including
  one pending report and one confirmed zero-sales day.
- **Weekly Scorecard** shows total, average, lowest, and highest
  reported sales, along with the number of days reported and expected.

## Results

Four of five weekdays reported sales. The reported total was $540
and the average was $135 per reported day. Thursday had the highest
reported sales at $240. Friday reported $0, and Wednesday was pending.

## Excel methods

`SUM`, `AVERAGE`, `MIN`, and `MAX` summarize the numeric sales
entries. `COUNT` counts days with numeric sales, including zero.
`COUNTA` counts the weekday labels to determine how many reports
are expected.

## Reproduce the validation

1. Open `weekly_sales_scorecard.xlsx` in Microsoft Excel.
2. On **Daily Sales**, replace `Pending` in `B4` with `160`.
3. On **Weekly Scorecard**, verify that the total updates to $700,
   the average to $140, and the number of days reported to 5.
4. Restore `Pending` to return to the original scenario.
