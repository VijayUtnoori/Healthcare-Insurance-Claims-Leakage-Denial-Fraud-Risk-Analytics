# Healthcare Insurance Claims Leakage, Denial & Fraud Risk Analytics

> **Project Status:** Currently under active development. Raw data ingestion, SQL Medallion modeling in Databricks, and interactive Power BI dashboard design are in progress. Final insights, `.pbix` file, and SQL scripts will be updated shortly.

---

## 1. Business Problem Statement

Healthcare insurers and revenue-cycle teams lose significant revenue to claim denials, underpayments, billing anomalies, and fraudulent provider practices.

> *"How can a healthcare insurer reduce financial leakage by identifying the root causes of claim denials, underpayments, billing delays, and high-risk (potentially fraudulent) provider claims across specialties, regions, and policy types?"*

---

## 2. Planned Architecture & Tech Stack

This project uses a **SQL-based Medallion Architecture** in Databricks paired with a **Star Schema** in Power BI:

- **Microsoft Excel:** Initial data profiling, schema inspection, and data quality checks.
- **Databricks (SQL):** Building **Bronze** (raw Delta tables), **Silver** (cleaned, deduplicated, standardized claims), and **Gold** (analytics-ready fact & dimension tables) layers exclusively with SQL.
- **Power BI (Power Query & DAX):** Interactive two-page executive dashboard covering:
  - **Page 1:** Claims Overview, Denial Rates & Financial Leakage
  - **Page 2:** High-Risk Provider & Fraud Investigation


---

## 3. Contact

**Vijay Utnoori**  
Data Analyst | SQL • Power BI • Databricks • Excel • Python  
- **Location:** Hyderabad, Telangana, India  
- **LinkedIn:** [linkedin.com/in/vijay-utnoori](https://www.linkedin.com/in/vijay-utnoori/)  
- **GitHub:** [github.com/VijayUtnoori](https://github.com/VijayUtnoori)  
- **Email:** vijayutnoori2007@gmail.com
