# Delivery Performance Tracker

## Business objective

Help a logistics manager measure on-time delivery performance and
identify records that need follow-up before they can be assessed.

## Workbook

[Open the Excel workbook](./delivery_performance_tracker.xlsx).

- **Delivery Log** contains 750 fictional deliveries with carrier,
  region, promised date, and actual delivery date.
- **Performance Summary** reports delivery counts, the on-time rate,
  and a check that every record is accounted for.
- **Follow-Up** lists records with missing dates and identifies
  which date needs verification.

## Classification rules

| Status | Rule |
|---|---|
| On Time | Both dates are present and the delivery arrived on or before the promised date. |
| Late | Both dates are present and the delivery arrived after the promised date. |
| Needs Review | The promised date, actual date, or both are missing. |

The workbook uses `IF` and `OR` to classify deliveries, `IFS` and `AND`
to identify missing dates, `COUNTIF` to summarize statuses, and `FILTER`
to populate the follow-up list. `IFERROR` displays a message when the
on-time rate cannot be calculated because there are no assessable deliveries.

## Results

| Metric | Result |
|---|---:|
| Total deliveries | 750 |
| On time | 450 |
| Late | 255 |
| Needs review | 45 |
| Assessable deliveries | 705 |
| On-time rate | 63.83% |
| Unaccounted deliveries | 0 |

The on-time rate is **450 ÷ 705**. Of the 45 records held for review,
27 are missing only the actual date, 15 are missing only the promised
date, and 3 are missing both. The follow-up list shows which information
the team needs to verify for each record.

## Verify the results

1. Confirm that `DLV-0002` is **On Time** because both dates are the same.
2. Confirm that `DLV-0004` is **Late** because it arrived one day after
   the promised date.
3. On **Follow-Up**, confirm that `DLV-0200` shows **Both dates missing**
   and that the list contains 45 records.
4. On **Performance Summary**, confirm that the on-time rate is **63.83%**
   and the unaccounted delivery count is **0**.
