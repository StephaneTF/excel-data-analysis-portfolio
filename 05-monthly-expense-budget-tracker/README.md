# Monthly Expense and Budget Tracker

## Business objective

Help a small business record expenses consistently, flag individual
transactions for review, and compare monthly spending against category budgets.

## Workbook

[Download the Excel workbook](./monthly_expense_budget_tracker.xlsx).

- **Budget Settings** stores the approved categories, monthly budgets,
  and per-expense review limits.
- **Expense Log** contains 32 fictional December 2026 transactions across
  four categories. Data validation provides category dropdowns and checks
  that amounts entered directly are positive numbers.
- **Monthly Review** compares actual spending with the budget by category
  and highlights negative budget balances.

## Excel methods

`XLOOKUP` retrieves the review limit for each expense category. `SUMIF`
totals spending by category. Conditional formatting flags expenses that
exceed their review limit and categories that exceed their monthly budget.

## Findings

| Category | Monthly budget | Actual spending | Budget remaining |
|---|---:|---:|---:|
| Office Supplies | $500.00 | $486.00 | $14.00 |
| Travel | $800.00 | $855.00 | -$55.00 |
| Software | $350.00 | $348.00 | $2.00 |
| Marketing | $600.00 | $775.00 | -$175.00 |
| **Total** | **$2,250.00** | **$2,464.00** | **-$214.00** |

Marketing had the largest budget overrun at $175. Travel exceeded its
monthly budget by $55, although none of its individual expenses exceeded
the $250 review limit.

## Reproduce the checks

1. On **Expense Log**, verify that the $220 Marketing expense is
   highlighted and the $200 Marketing expense is exactly at its limit.
2. On **Monthly Review**, verify that Travel and Marketing are highlighted
   and the overall budget remaining is -$214.00.
