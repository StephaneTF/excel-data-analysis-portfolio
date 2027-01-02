# Product Catalog Reconciliation

## Business objective

Compare recorded order prices with catalog prices and give the
operations team a list of order lines that need review.

## Workbook

[View the Excel workbook](./product_catalog_reconciliation.xlsx)

- **Product Catalog** contains 12 fictional products and their reference prices.
- **Order Lines** contains 1,500 fictional order lines and their reconciliation results.
- **Exceptions** lists the order lines that need follow-up.
- **Reconciliation Summary** reports the outcomes and checks that every line is accounted for.

## Reconciliation rules

`COUNTIF` checks how many catalog rows match each Product ID.
`XLOOKUP` retrieves the catalog name and price only when there is
one match. The workbook calculates the unit price difference as
**order price minus catalog price**. A negative amount means the
recorded price was below the catalog price.

## Results

| Outcome | Order lines |
|---|---:|
| Price matches | 1,350 |
| Price differences to review | 120 |
| Product IDs not found | 30 |
| Lines with duplicate catalog IDs | 0 |
| **Total exceptions** | **150** |
| **Unaccounted order lines** | **0** |

## Reproduce the checks

1. Find `LINE-0050`. Its Product ID `P999` is missing from the
   catalog, so its catalog price and price difference are blank.
2. On **Order Lines**, temporarily change `E11` for `LINE-0010`
   from $12.00 to $12.50. Verify that its status changes to
   **Price matches** and both exception counts drop to 149.
3. Restore $12.00. Verify that the line returns to **Exceptions**
   and both counts return to 150.
