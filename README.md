# Banking Transaction Monitoring, Fraud Detection & Data Warehouse

[![Database](https://img.shields.io/badge/Database-MySQL%208.0-blue.svg)](https://www.mysql.com/)
[![SQL](https://img.shields.io/badge/SQL-Stored%20Procedures%20%26%20Triggers-orange.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Fintech%20%26%20Digital%20Banking-green.svg)]()

An enterprise-grade relational database architecture designed for real-time transaction monitoring, behavioral analytics, and fraud detection in retail banking.

---

## 📌 Project Architecture & Highlights

1. **Relational Database & Data Mart Architecture (MySQL 8.0):**
   - Normalized core banking schema: `customers`, `accounts`, `credit_cards`, `merchants`, `transactions`, and `customer_addresses`.
   - Optimized indexing strategy on composite keys `(customer_id, trans_date)` and `(merchant_id, trans_date)`.
   - Scalable transaction data mart with multi-period rollups (`customer_behavior_daily`, `weekly`, `monthly`).

2. **Automated Fraud Detection Engine:**
   - **Distance Check:** Stored procedure (`detect_transactions`) flagging a transaction when the merchant is more than 1,000 km from the customer's home ZIP code, measured with MySQL's `ST_Distance_Sphere`.
   - **Automated Risk Flagging & Blocking:** Stored procedures (`detect_transactions`, `auto_block_transactions`) that automatically flag high-risk anomalies and transition investigation statuses (`pending` $\rightarrow$ `under review` $\rightarrow$ `closed - fraud confirmed`).
   - **Time-Feature Extraction:** Stored procedure (`autoinsert_transaction_time_features`), called when a transaction is added through `add_transaction_with_check`, recording day of week, hour of day, night-time and weekend indicators in `transaction_time_features`.

---

## 📂 Repository Structure

```text
bank-fraud-detection-dwh/
├── sql/
│   ├── schema_and_stored_procedures.sql  # Complete DDL, Views, Stored Procedures, Triggers & Functions
│   └── sample_data.sql                   # Lightweight seed dataset for testing and demonstration
├── .gitignore                            # Excludes massive database dumps (>100MB) and binary files
└── README.md
```

---

## 🚀 Quickstart Guide

### 1. Initialize the Database
Open MySQL Workbench or your MySQL 8.0 CLI terminal:

```sql
-- 1. Create database and load schema + stored procedures
SOURCE sql/schema_and_stored_procedures.sql;

-- 2. Load seed sample data
SOURCE sql/sample_data.sql;
```

### 2. Test Fraud Detection Procedures
```sql
USE `transactions`;

-- Inspect suspicious customer transactions
SELECT * FROM suspicious_transactions_by_customer LIMIT 10;

-- Trigger automated fraud detection routine for a transaction
CALL detect_transactions(1001);
```

---

## 👤 Author
- **Linh Chi** (Hanoi University of Science and Technology - HUST)
- Email: [thlchi071005@gmail.com](mailto:thlchi071005@gmail.com)
