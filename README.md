# Financial Transaction Monitoring and Reconciliation Dashboard using Excel

## Project Overview

This project focuses on monitoring financial transactions, identifying discrepancies between internal transaction records and bank statements, and tracking daily operational performance using Microsoft Excel.

The main objective is to simplify the reconciliation process, identify transaction mismatches, monitor SLA compliance, and generate meaningful reports through an interactive Excel dashboard.

**Tools & Technologies:** Microsoft Excel, Excel Formulas, INDEX, MATCH, IF, IFERROR, COUNTIF, Conditional Formatting, Excel Tables, Dashboard Reporting.

## Business Problem

Financial institutions process thousands of transactions every day. During transaction processing, several issues can occur, such as:

- Missing transactions in bank statements.
- Incorrect transaction amounts.
- Duplicate transaction records.
- Delayed transaction processing.
- SLA breaches.

Manually identifying these issues can be time-consuming and may lead to operational errors.

This project provides an Excel-based solution to monitor transactions, identify discrepancies, and track operational performance.

## Project Objectives

- Monitor daily financial transactions.
- Compare internal transaction records with bank statements.
- Identify missing and mismatched transactions.
- Detect SLA breaches and delayed transactions.
- Generate daily operational reports.
- Build a dashboard to monitor important business KPIs.

## Dataset Description

The project uses synthetic financial transaction data for demonstration purposes.

### 1. Transactions
Contains internal financial transaction records.

Important columns:
- Transaction_ID
- Date
- Description
- Department
- Channel
- Amount_INR
- Processing_Hours
- SLA_Hours
- Operational_Status

### 2. Bank Statement
Contains simulated bank-side transaction records.

Important columns:
- Transaction_ID
- Bank_Date
- Bank_Description
- Bank_Amount_INR

## Project Workflow

### Step 1: Data Preparation
- Organized transaction records into structured Excel tables.
- Reviewed transaction details and bank statement records.
- Prepared data for reconciliation and reporting.

### Step 2: Transaction Reconciliation
Compared internal transaction records with bank statement records.

Used:
- INDEX and MATCH to identify corresponding transactions.
- IFERROR to handle missing transaction records.
- IF to classify transaction statuses.
- Conditional Formatting to highlight discrepancies.

Reconciliation categories:
- Matched
- Missing in Bank
- Amount Mismatch

### Step 3: SLA Monitoring

Monitored transaction processing time against the defined SLA threshold.

- Identified transactions processed within the SLA.
- Highlighted transactions exceeding the SLA.
- Suggested follow-up actions for delayed transactions.

### Step 4: Dashboard Development

Created an Excel dashboard to monitor important operational KPIs.

Dashboard metrics:
- Total Transactions
- Matched Transactions
- Missing Transactions
- Amount Mismatches
- SLA Breaches
- Bank-only Transactions

Used charts to visualize reconciliation performance and SLA monitoring results.

## Excel Functions Used

| Function | Purpose |
|---|---|
| INDEX | Retrieves a value from a specific position |
| MATCH | Finds the position of a matching transaction ID |
| IF | Applies conditional logic |
| IFERROR | Handles missing values and formula errors |
| COUNTIF | Counts transactions based on conditions |
| COUNTA | Counts non-empty transaction records |
| Conditional Formatting | Highlights exceptions and SLA breaches |

## Key Outcomes

- Automated transaction matching using Excel formulas.
- Identified missing and amount-mismatched transactions.
- Monitored transaction processing against SLA thresholds.
- Developed KPI-based operational reporting.
- Improved visibility into transaction exceptions and daily performance.

## Business Relevance

This project demonstrates how Excel can support financial operations, transaction reconciliation, exception monitoring, SLA tracking, and daily reporting processes in financial institutions.

These activities are relevant to financial operations and asset servicing environments.

## Future Enhancements

- Integrate Power Query for automated data importing and cleaning.
- Use Pivot Tables for dynamic reporting.
- Add additional duplicate transaction detection.
- Develop more advanced financial performance dashboards.
- Automate monthly reconciliation reports.

## Important Note

This project uses entirely synthetic data created for educational and portfolio purposes. It is not affiliated with Northern Trust and does not contain any confidential financial or customer information.

## Author

Suraj More

**Skills:** Microsoft Excel | SQL | Python | Power BI | Data Analytics | Data Visualization
