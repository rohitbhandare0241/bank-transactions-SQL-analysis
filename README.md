# Bank Transactions & Account Holders - SQL Analysis
An end-to-end MySQL project that turns raw core-banking extracts into
decision-ready insights on customers, money movement and operational risk.
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)
![Domain](https://img.shields.io/badge/Domain-Banking-green)
## Business problem
A mid-sized Indian retail bank holds account and transaction data in raw
form. Leadership wants to know (1) who the customers are, (2) how money
moves across channels, branches and categories, and (3) where the
operational and compliance risks are.
## Dataset
| Table | Rows | Description |
|-------|------|-------------|
| account_holders   | ~1,500  | Customer profile, segment, branch, KYC status |
| bank_transactions | ~12,000 | Credits/debits Jan 2024 - Dec 2025 with channel, status, amount |
Relationship: bank_transactions.account_id -> account_holders.account_id
## Project structure
```
data/   CSV extracts
sql/    01 schema | 02 import | 03 EDA | 04 business insights
docs/   Problem statement and insight report (PDF)
```
## How to run
1. Install MySQL Server and MySQL Workbench 8.0.
2. Run `sql/01_database_and_tables.sql` to create the database and tables.
3. Import the CSVs using the steps in `sql/02_data_import_guide.sql`.
4. Run `sql/03_exploratory_data_analysis.sql` to validate row counts.
5. Run `sql/04_business_insights_queries.sql` to reproduce the analysis.
## SQL skills demonstrated
JOIN / LEFT JOIN, GROUP BY, HAVING, CASE WHEN, subqueries, date functions,
ALTER TABLE + UPDATE (derived columns), and a reusable VIEW for BI tools.

## Key findings- 1,500 accounts, 12,207 transactions worth over Rs. 28 crore.- Retail 69.8%, Premium 21.6%, Corporate 8.6% of customers.- 111 accounts have KYC Pending; 109 of them already transact
  successfully - a compliance risk.- UPI is the top channel (3,727 successful transactions).- Cheque Deposit has the highest failure rate (5.18%).- 634 transactions above Rs. 1,00,000 are candidates for manual review.

  ## Dashboard:
<img width="1377" height="776" alt="Screenshot 2026-12-20 223430" src="https://github.com/user-attachments/assets/6522a28a-1cc2-4e07-af3a-5b88a3f428b1" />


## Tools
MySQL 8.0, MySQL Workbench 8.0, Power BI
## Credits
- Problem statement, datasets and insight report: Rohit Bhandare
- SQL analysis and extensions (age bands, monthly trends): Rohit Bhandare
## Author
**Rohit Bhandare** - Data Analyst | Power BI, SQL
