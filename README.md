# Customer Churn Data Audit

## Overview
A data quality audit and descriptive statistical analysis of a sample customer churn dataset (`15` rows, `11` columns) performed in Microsoft Excel across `Raw_Data`, `Audit_Summary`, and `Cleaned_Data` sheets.

## Data Integrity & Validation
- **Missing Values:** `0` missing values across all records (`COUNTA` check confirmed all 15 rows present).
- **Duplicate Records:** `0` duplicate `CustomerID` entries (`15` unique customer IDs verified).
- **Total Charges Check:** Verified `TotalCharges` against `MonthlyCharges * TenureMonths` across all rows with no mismatches.

## Key Audit Metrics
- **Total Customers:** 15
- **Churned (Yes):** 7
- **Retained (No):** 8
- **Overall Churn Rate:** 46.7%

## Descriptive Statistics
| Metric | Average | Min | Max |
| :--- | :---: | :---: | :---: |
| Age | 39.6 | 23 | 60 |
| TenureMonths | 18.5 | 2 | 48 |
| MonthlyCharges | 82.66 | 49.99 | 149.99 |
| SupportTickets | 2.5 | 0 | 6 |

## Churn by Contract Type
| Contract Type | Total Customers | Churned (Yes) | Churn Rate |
| :--- | :---: | :---: | :---: |
| Month-to-Month | 7 | 7 | 100.0% |
| One Year | 4 | 0 | 0.0% |
| Two Year | 4 | 0 | 0.0% |

## Key Finding
All churned customers (`7` out of `7`, `100%`) are on **Month-to-Month** contracts, whereas **One Year** and **Two Year** contract customers show `0%` churn in this sample.
