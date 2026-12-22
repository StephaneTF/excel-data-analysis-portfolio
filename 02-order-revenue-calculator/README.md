# Order Revenue Calculator

## Business objective

Help a stationery shop calculate the amount due on each sales line
after applying a shared discount rate and a sample tax rate.

## Dataset and workbook

The workbook uses five fictional sales lines across three orders.

- **Order Calculator** lists the sales lines and calculates the gross
  amount, discount, subtotal, sample tax, and final amount due.
- **Inputs** contains the editable discount rate and sample tax rate.
  The starting values are 10% and 13%, respectively.

## Excel methods

Relative references let the formulas use the values on each sales line.
Absolute references point every row to the same rate cells on the Inputs
sheet. The `ROUND` function rounds discounts and sample tax to cents.
Sample tax is calculated on the discounted subtotal.

## Reproduce the verification

Open `order_revenue_calculator.xlsx` in Microsoft Excel.

1. With the original rates, verify that `Order Calculator!I2` shows
   **$19.83** for three notebooks at $6.50 each.
2. Change the discount rate in `Inputs!B2` from 10% to 20%.
   Verify that `Order Calculator!I2` shows **$17.63**.
3. Restore the discount rate to 10% and verify that the amount due
   returns to **$19.83**.
