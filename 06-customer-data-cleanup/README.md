# Customer Data Cleanup

## Business objective

Prepare a 500-row fictional customer export for CRM import. Preserve
the source data and give the customer operations team a list of records
that need follow-up.

## Cleaning workflow

1. Preserve the source in **Raw Export** and work on a copy in **Cleaning Work**.
2. Remove exact duplicate copies across all six source fields.
3. Clean customer names with `TRIM` and `CLEAN`, standardize customer
   types with `LOWER`, and convert order counts to numbers with `VALUE`.
4. Flag missing required emails and repeated IDs. Retain both records
   when the same ID has conflicting emails.
5. Use `FILTER` to populate **Ready for Import** and **Exceptions**.

## Results

| Outcome | Rows |
|---|---:|
| Source export | 500 |
| Exact duplicate copies removed | 15 |
| Ready for import | 460 |
| Held for review | 25 |
| Unaccounted source rows | 0 |

The 25 exception rows include 15 missing emails and 10 rows across
5 customer IDs with conflicting email addresses.

## Verify the workbook

Open `customer_data_cleanup.xlsx` in Microsoft Excel. Check that
**Quality Summary** shows zero unaccounted rows. On **Exceptions**,
verify that `C0021` appears twice with different emails and that
`C0031` is flagged for a missing email.
