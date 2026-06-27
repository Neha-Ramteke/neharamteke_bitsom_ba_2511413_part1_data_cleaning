# Cleaning Log - Part 1: Business Data Cleaning, Validation & Excel Reporting

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Repository:** neharamteke_bitsom_ba_2511413_part1_data_cleaning  
**Generated On:** 27-06-2026 19:24

---

## 1. Dataset Overview

The dataset contains order-level retail sales data exported from multiple internal systems.  
The raw data was preserved without modification in:

`data/raw_orders.xlsx`

All cleaning and validation work was performed separately in:

`data/cleaned_orders.xlsx`

| Metric | Count |
|---|---:|
| Raw records received | 932 |
| Records after exact duplicate removal | 912 |
| Records removed as exact duplicates | 20 |
| Clean records | 508 |
| Warning records | 353 |
| Invalid records | 51 |
| Records included in completed sales summary | 569 |

---

## 2. Issues Found

The following data quality issues were identified in the raw order dataset:

1. Inconsistent text formatting in customer, location, product, shipping, payment and order status fields.
2. Extra spaces, leading/trailing spaces and inconsistent case usage in text fields.
3. Missing values in important fields such as region, ship mode and discount.
4. Mixed date formats in order date and ship date fields.
5. Ship dates earlier than order dates.
6. Missing or invalid discount values.
7. Negative discounts.
8. Discounts above the allowed range.
9. Exact duplicate rows.
10. Duplicate order IDs with potentially conflicting business information.
11. Cancelled orders and failed payments that should not be used in completed sales summaries.
12. Refunded orders requiring separate business review.
13. Sales and profit calculation mismatches between reported and calculated values.

---

## 3. Cleaning Actions Performed

### Text Cleaning

The following text fields were cleaned and standardized:

- customer_name
- segment
- region
- state
- city
- category
- sub_category
- ship_mode
- payment_status
- order_status

Cleaning actions included:

- Removed leading and trailing spaces.
- Replaced multiple spaces with a single space.
- Removed unwanted special characters where applicable.
- Standardized text casing.
- Standardized similar category names into consistent naming.

---

## 4. Date Cleaning and Validation

The following date fields were cleaned and standardized:

- order_date
- ship_date

Actions performed:

- Converted mixed date formats into a consistent date format.
- Created `shipping_delay_days`.
- Created `order_month`.
- Created `order_year`.
- Flagged records where ship date was earlier than order date.
- Flagged missing or invalid date values.

| Date Issue | Count |
|---|---:|
| Missing or invalid order date | 0 |
| Missing or invalid ship date | 0 |
| Ship date before order date | 21 |

---

## 5. Duplicate Handling

Duplicate records were handled using the following logic:

1. Exact duplicate rows were identified by comparing all raw dataset columns.
2. Exact duplicate rows were removed from the main cleaned dataset.
3. Duplicate order IDs were not deleted silently.
4. Duplicate order IDs were flagged for review.
5. Duplicate order IDs with conflicting business information were separately flagged.

| Duplicate Check | Count |
|---|---:|
| Exact duplicate rows removed | 20 |
| Duplicate order ID records flagged | 24 |
| Duplicate order ID conflict records flagged | 24 |

---

## 6. Business Rules Applied

| Business Rule | Action Taken |
|---|---|
| Missing region | Filled as `Unknown` and flagged |
| Missing ship mode | Filled as `Unknown` and flagged |
| Missing discount | Treated as 0 only when all other sales fields were valid |
| Negative discount | Flagged as invalid |
| Discount above allowed range | Flagged as invalid |
| Cancelled orders | Excluded from final completed sales summary |
| Failed payments | Excluded from final completed sales summary |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged as invalid shipping record |
| Duplicate order IDs | Flagged for review, not silently deleted |

---

## 7. Discount Validation Summary

| Discount Issue | Count |
|---|---:|
| Missing discount | 18 |
| Missing discount treated as zero | 18 |
| Unresolved missing discount | 0 |
| Negative discount | 15 |
| Discount above allowed range | 15 |
| Invalid discount records | 30 |

---

## 8. Calculated Columns Created

The following calculated columns were created in `cleaned_orders.xlsx`:

- cleaned_discount
- calculated_sales
- calculated_profit
- profit_margin
- shipping_delay_days
- order_month
- order_year
- data_quality_flag

Additional audit and validation columns were also created to support review and reporting.

---

## 9. Sales and Profit Validation

Sales and profit were recalculated using the following logic:

`calculated_sales = quantity × unit_price × (1 - cleaned_discount)`

`calculated_profit = calculated_sales - cost`

`profit_margin = calculated_profit / calculated_sales`

| Calculation Issue | Count |
|---|---:|
| Sales mismatch records | 34 |
| Profit mismatch records | 34 |

---

## 10. Order and Payment Status Handling

| Status Issue | Count | Treatment |
|---|---:|---|
| Cancelled orders | 145 | Excluded from completed sales summary |
| Returned orders | 163 | Flagged for review |
| Failed payments | 69 | Excluded from completed sales summary |
| Refunded payments | 71 | Summarized separately |

---

## 11. Records Removed

Only exact duplicate rows were removed from the main cleaned dataset.

No conflicting duplicate order ID records were deleted silently.  
They were retained and flagged for review.

---

## 12. Records Flagged

Records were classified into three quality levels:

| Data Quality Flag | Meaning |
|---|---|
| Clean | Record passed key validation checks |
| Warning | Record has business review issue but may still be useful for audit |
| Invalid | Record has serious quality issue such as invalid discount or invalid shipping date |

Final count:

| Flag | Count |
|---|---:|
| Clean | 508 |
| Warning | 353 |
| Invalid | 51 |

---

## 13. Assumptions Made

1. Missing discount was treated as zero only when quantity, unit price, sales, cost and profit were valid.
2. Discounts above 50% were treated as above the allowed range.
3. Cancelled orders and failed payments were excluded from completed sales analysis.
4. Refunded payments were retained but separately summarized.
5. Duplicate order IDs with conflicting information require business review and were not automatically removed.
6. Reported sales and profit were not overwritten; calculated fields were created separately for validation.

---

## 14. Limitations

1. Some duplicate order IDs may require confirmation from the source system.
2. The business reason for refunded, returned or cancelled orders is not available in the dataset.
3. Discount validity was assessed using the given business rule and assumed allowed range.
4. Sales and profit mismatch records were flagged but not manually corrected.
5. Data cleaning was performed based on available dataset fields only.

---

## 15. Output Files Created

| File | Purpose |
|---|---|
| `data/raw_orders.xlsx` | Original raw dataset preserved without modification |
| `data/cleaned_orders.xlsx` | Cleaned, validated and analysis-ready dataset |
| `outputs/data_quality_report.xlsx` | Data quality summaries and issue documentation |
| `outputs/pivot_summary.xlsx` | Business pivot summaries |
| `outputs/cleaning_log.md` | Cleaning process documentation |
