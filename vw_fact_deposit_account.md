%md  
# Gemineye - vw_fact_deposit_account Documentation  
**Version:** 1.1  
**Author:** Tom Sampson  
**Date:** 2025-02-24  

## Overview  
The `vw_fact_deposit_account` view provides details about deposit accounts, including key attributes, financial metrics, age calculations, and account status information. This view is sourced from multiple tables in the `gemineye.dw` and `gemineye_sandbox` schemas.

---

## Column Documentation  

| Column Name                    | Source Table                         | Source Column                  | Description |
|---------------------------------|--------------------------------------|--------------------------------|-------------|
| `DIMID_ACCOUNT_STATUS`         | `FACT_SHARE_ACCOUNT`                 | `DIMID_ACCOUNT_STATUS`         | Unique identifier for the account status. |
| `DIMID_ASSIGNED_TO_BRANCH`     | `FACT_SHARE_ACCOUNT`                 | `DIMID_ASSIGNED_TO_BRANCH`     | Branch assigned to the deposit account. |
| `DIMID_MEMBER`                 | `FACT_SHARE_ACCOUNT`                 | `DIMID_MEMBER`                 | Unique identifier for the member associated with the deposit account. |
| `DIMID_OPENED_BY_EMPLOYEE`     | `FACT_SHARE_ACCOUNT`                 | `DIMID_OPENED_BY_USER`         | Employee who opened the deposit account. |
| `DIMID_PRODUCT_TYPE`           | `FACT_SHARE_ACCOUNT`                 | `DIMID_PRODUCT_TYPE`           | Identifier for the product type of the deposit account. |
| `DIMID_DEPOSIT_ACCOUNT`        | `FACT_SHARE_ACCOUNT`                 | `DIMID_SHARE_ACCOUNT`          | Unique identifier for the deposit account. |
| `Last Activity Date`           | `FACT_SHARE_ACCOUNT`                 | `DIMID_ACTIVITY_DATE`          | The last recorded activity date for the deposit account. |
| `Charge Off Date`              | `FACT_SHARE_ACCOUNT`                 | `DIMID_CHARGEOFF_DATE`         | The date when the account was charged off. |
| `Last Paid Interest Date`      | `FACT_SHARE_ACCOUNT`                 | `DIMID_LAST_DIVIDEND_DATE`     | The date of the last interest payment. |
| `Maturity Date`                | `FACT_SHARE_ACCOUNT`                 | `DIMID_MATURITY_DATE`          | The maturity date for the deposit account. |
| `Original Deposit Date`        | `FACT_SHARE_ACCOUNT`                 | `DIMID_ORIGINAL_DEPOSIT_DATE`  | The date when the original deposit was made. |
| `Process Date`                 | `FACT_SHARE_ACCOUNT`                 | `DIMID_PROCESS_DATE`           | The process date for the deposit account records. |
| `Deposit Close Date`           | `FACT_SHARE_ACCOUNT`                 | `DIMID_SHARE_CLOSE_DATE`       | The date when the deposit account was closed. |
| `Open Date`                    | `FACT_SHARE_ACCOUNT`                 | `DIMID_SHARE_OPEN_DATE`        | The date when the deposit account was opened. |
| `Charge Off Amount`            | `FACT_SHARE_ACCOUNT`                 | `CHARGEOFF_AMOUNT`             | The amount charged off for the deposit account. |
| `Last Paid Interest Amount`    | `FACT_SHARE_ACCOUNT`                 | `LAST_DIVIDEND_AMOUNT`         | The last paid interest amount. |
| `Original Deposit Amount`      | `FACT_SHARE_ACCOUNT`                 | `ORIGINAL_DEPOSIT_AMOUNT`      | The amount of the original deposit. |
| `Balance`                      | `FACT_SHARE_ACCOUNT`                 | `SHARE_CURRENT_BALANCE`        | The current balance of the deposit account. |
| `Interest Rate`                | `FACT_SHARE_ACCOUNT`                 | `SHARE_DIV_RATE`               | The interest rate applied to the deposit account. |
| `Flag Balance Under 100K`      | Calculated Field                     | Derived from `SHARE_CURRENT_BALANCE` | Flag indicating whether the balance is under $100,000. |
| `Flag Balance 100-250K`        | Calculated Field                     | Derived from `SHARE_CURRENT_BALANCE` | Flag indicating whether the balance is between $100,000 and $250,000. |
| `Flag Balance Over 250K`       | Calculated Field                     | Derived from `SHARE_CURRENT_BALANCE` | Flag indicating whether the balance exceeds $250,000. |
| `Age at Process Date`          | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_PROCESS_DATE` | Age of the account holder at the process date. |
| `Age at Last Activity Date`    | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_ACTIVITY_DATE` | Age of the account holder at the last activity date. |
| `Age at Charge Off Date`       | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_CHARGEOFF_DATE` | Age of the account holder at the charge-off date. |
| `Age at Last Paid Interest Date` | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_LAST_DIVIDEND_DATE` | Age of the account holder at the last paid interest date. |
| `Age at Maturity Date`         | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_MATURITY_DATE` | Age of the account holder at the maturity date. |
| `Age at Original Deposit Date` | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_ORIGINAL_DEPOSIT_DATE` | Age of the account holder at the original deposit date. |
| `Age at Deposit Close Date`    | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_SHARE_CLOSE_DATE` | Age of the account holder at the deposit close date. |
| `Age at Open Date`             | `DIM_MEMBER` + `FACT_SHARE_ACCOUNT`  | `Birth Date`, `DIMID_SHARE_OPEN_DATE` | Age of the account holder at the open date. |

---

## Revision History  

| Version | Date         | Author       | Description |
|---------|-------------|--------------|-------------|
| 1.1     | 2025-02-24  | Tom Sampson  | Initial draft of `vw_fact_deposit_account` documentation, including column definitions, sources, aliases, and descriptions. |

---

## Notes  
- Date fields are converted using `TO_DATE` and handle default invalid values (`19000101`).  
- Age calculations are derived from `DIM_MEMBER.Birth Date` and respective date fields.  
- The view ensures only deposit accounts (`LOAN_OR_SHARE IN ('SHARE', 'DEPOSIT')`) are included.  
- Flag fields categorize balances into predefined ranges for easier reporting and analysis.  

---
