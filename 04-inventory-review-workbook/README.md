# Inventory Review Workbook

## Business objective

Help a stationery shop manager identify products below their reorder
levels, prioritize the largest shortfalls, and see which suppliers to contact.

## Workbook and method

`inventory_review.xlsx` contains six fictional product records on the
**Inventory** worksheet. The Excel Table `InventoryTable` uses a structured
reference formula to subtract each product's reorder level from its current stock.

A negative stock gap means the product is below its reorder level.
The workbook opens with only negative stock gaps visible. The gaps
are sorted from smallest to largest, so the product furthest below
its reorder level appears first.

## Findings

Three of six products are below their reorder levels.

| Priority | Product | Supplier | Units below reorder level |
|---|---|---|---:|
| 1 | Highlighter Set | Ottawa Office Supply | 10 |
| 2 | Notebook | Capital Paper Co. | 7 |
| 3 | Desk Planner | Capital Paper Co. | 3 |

Review Highlighter Set first because it has zero units in stock.
Capital Paper Co. supplies the other two products, which need a combined
10 units to reach their reorder levels.

## Reproduce the review

1. Open `inventory_review.xlsx` in Microsoft Excel.
2. In **Stock vs Reorder Level**, apply **Number Filters → Less Than**
   with a value of `0`, then sort **Smallest to Largest**.
3. With that filter active, select **Capital Paper Co.** in the
   **Supplier** column. Verify that Notebook and Desk Planner appear.
4. Clear only the **Supplier** filter. Verify that Highlighter Set
   reappears at the top of the shortage list.
