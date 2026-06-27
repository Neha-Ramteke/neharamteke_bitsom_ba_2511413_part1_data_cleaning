# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Student Details

**Student Name:** Neha Abhiman Ramteke  
**Student ID:** BITSoM_BA_2511413  
**Course:** Business Analytics with Gen & Agentic AI  
**Repository Name:** neharamteke_bitsom_ba_2511413_part1_data_cleaning  

---

## 1. Problem Summary

This project focuses on cleaning, validating and reporting retail order-level sales data exported from multiple internal systems.

The raw dataset contained common business data quality issues such as inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, calculation mismatches and order/payment status inconsistencies.

The objective was to preserve the raw dataset, create a cleaned and validated dataset, document all issues found, apply business rules and prepare Excel-based business summary reports.

---

## 2. Dataset Description

The dataset contains order-level retail sales records. It includes customer details, order details, product category, shipping information, payment status, order status, sales, cost, profit and discount information.

| Item | Description |
|---|---|
| Raw dataset | `data/raw_orders.xlsx` |
| Cleaned dataset | `data/cleaned_orders.xlsx` |
| Raw record count | 932 |
| Records after exact duplicate removal | 912 |
| Records removed as exact duplicates | 20 |

The original raw dataset was preserved without modification.

---

## 3. Tools Used

- Microsoft Excel
- Python
- Pandas
- OpenPyXL
- Matplotlib
- Google Colab
- GitHub

---

## 4. Required Folder Structure

```text
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```

---

## 5. Cleaning Steps Performed

### 5.1 Raw Data Preservation

The original dataset was kept unchanged in:

`data/raw_orders.xlsx`

All cleaning work was performed separately in:

`data/cleaned_orders.xlsx`

### 5.2 Text Cleaning

The following text fields were cleaned:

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

Text cleaning included removal of extra spaces, leading and trailing spaces, unwanted special characters, case inconsistencies and similar category naming inconsistencies.

### 5.3 Date Cleaning

The following date columns were standardized:

- order_date
- ship_date

Additional date-related columns were created:

- shipping_delay_days
- order_month
- order_year

Records where ship date was earlier than order date were flagged as invalid shipping records.

### 5.4 Duplicate Handling

Exact duplicate rows were identified and removed from the main cleaned dataset.

Duplicate order IDs were not silently deleted. They were retained and flagged for review, especially where conflicting business information was found.

### 5.5 Missing Value Handling

Missing region and ship mode values were filled as `Unknown` and flagged.

Missing discount was treated as 0 only when all other sales fields were valid.

---

## 6. Business Rules Applied

| Rule Area | Action Taken |
|---|---|
| Missing region | Filled as `Unknown` and flagged |
| Missing ship_mode | Filled as `Unknown` and flagged |
| Missing discount | Treated as 0 only if other sales fields were valid |
| Negative discount | Flagged as invalid |
| Discount above allowed range | Flagged as invalid |
| Cancelled orders | Excluded from final completed sales summary |
| Failed payments | Excluded from final completed sales summary |
| Refunded orders | Separately summarized |
| Ship date before order date | Flagged as invalid shipping record |
| Duplicate order IDs | Flagged for review, not silently deleted |

---

## 7. Calculated Columns Created

| Column Name | Purpose |
|---|---|
| cleaned_discount | Standardized discount value |
| calculated_sales | Sales recalculated using quantity, unit price and cleaned discount |
| calculated_profit | Profit recalculated using calculated sales and cost |
| profit_margin | Profit divided by sales |
| shipping_delay_days | Difference between ship date and order date |
| order_month | Month extracted from order date |
| order_year | Year extracted from order date |
| data_quality_flag | Classifies record as Clean, Warning or Invalid |

---

## 8. Summary of Data Quality Issues Found

| Issue | Count |
|---|---:|
| Exact duplicate rows removed | 20 |
| Missing region filled as Unknown | 25 |
| Missing ship mode filled as Unknown | 21 |
| Missing discount records | 18 |
| Missing discount treated as zero | 18 |
| Negative discount records | 15 |
| Discount above allowed range records | 15 |
| Ship date before order date | 21 |
| Duplicate order ID records flagged | 24 |
| Duplicate order ID conflict records flagged | 24 |
| Sales mismatch records | 34 |
| Profit mismatch records | 34 |

---

## 9. Final Data Quality Classification

| Data Quality Flag | Count |
|---|---:|
| Clean | 508 |
| Warning | 353 |
| Invalid | 51 |

Records marked as invalid were not used in the completed sales summary.

---

## 10. Pivot Reports Created

The file `outputs/pivot_summary.xlsx` contains the following pivot summaries:

1. Sales and profit by region
2. Sales and profit by category and sub-category
3. Order count by ship mode
4. Profit margin by customer segment
5. Refunded, cancelled and failed orders by region
6. Monthly sales trend

At least two pivot outputs include sorting/filtering for evaluator-friendly review.

---

## 11. Key Business Insights

1. The total completed sales after applying cleaning and business rules is **5,607,224.23**.
2. The total completed profit is **1,643,390.64**.
3. The overall profit margin is **29.31%**.
4. The top region by completed sales is **South**.
5. The top category and sub-category combination by sales is **Technology - Copiers**.
6. The customer segment with the highest profit margin is **Home Office**.
7. The region with the highest refunded, cancelled or failed order issues is **North**.

---

## 12. Output Files

| File | Purpose |
|---|---|
| `data/raw_orders.xlsx` | Original raw dataset |
| `data/cleaned_orders.xlsx` | Cleaned and validated dataset |
| `outputs/data_quality_report.xlsx` | Data quality summary report |
| `outputs/pivot_summary.xlsx` | Business pivot summary report |
| `outputs/cleaning_log.md` | Detailed cleaning documentation |
| `README.md` | Project explanation |

---

## 13. Screenshots Included

| Screenshot | Description |
|---|---|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns |
| `screenshots/pivot_summary_1.png` | Sales and profit by region |
| `screenshots/pivot_summary_2.png` | Monthly sales trend |

---

## 14. Assumptions

1. Discount above 50% was considered above the allowed range.
2. Missing discount was treated as zero only when quantity, unit price, sales, cost and profit were valid.
3. Cancelled orders and failed payments were excluded from final completed sales reporting.
4. Refunded payments were retained but separately summarized.
5. Conflicting duplicate order IDs require business review and were therefore flagged, not deleted.
6. Original reported sales and profit values were not overwritten; calculated fields were created separately.

---

## 15. Limitations

1. Some duplicate order IDs require confirmation from the original business system.
2. The dataset does not include reasons for refunds, cancellations or failed payments.
3. Sales and profit mismatches were flagged but not manually corrected.
4. The cleaning process was based only on available fields in the dataset.
5. Additional business validation may be required before using the data for financial reporting.

---

## 16. Final Submission Checklist

- Repository name follows required naming rule.
- Required folder structure is followed.
- Raw file is preserved.
- Cleaned dataset is present.
- Data quality report is complete.
- Pivot summary report is complete.
- Cleaning log is complete.
- Required screenshots are included.
- README is complete.
- Repository should be public or evaluator-accessible.
