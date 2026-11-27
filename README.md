# 🏦 Banking Data Analysis | SQL & Power BI

\<p align="center">
&#x20; \<strong>Turning Banking Data into Business Insights\</strong>
&#x20; \<br/>
&#x20; An End-to-End Data Analytics Project using PostgreSQL and Power BI
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/SQL-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/SQL-PostgreSQL-336791?style=for-the-badge\&logo=postgresql\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Visualization-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black](https://img.shields.io/badge/Visualization-Power%20BI-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/Database-Relational-blue?style=for-the-badge](https://img.shields.io/badge/Database-Relational-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Project-Data%20Analytics-success?style=for-the-badge](https://img.shields.io/badge/Project-Data%20Analytics-success?style=for-the-badge)" />
\</p>

---

## 📌 Project Overview

This project focuses on analyzing banking operations, customer behavior, financial transactions, loan portfolios, card usage, customer support, and branch performance using **PostgreSQL and Microsoft Power BI**.

The objective is to transform raw relational banking data into meaningful business insights through structured database design, data quality validation, advanced SQL analysis, KPI development, and interactive dashboards.

The project follows an end-to-end data analytics workflow, starting with database creation and data validation, progressing through multiple business-focused SQL analyses, and concluding with interactive Power BI dashboards.

## 🎯 Project Objectives

- Design a structured relational database consisting of interconnected banking tables.
- Establish primary key and foreign key relationships to maintain data integrity.
- Perform comprehensive data quality checks to identify duplicates, missing values, invalid records, and logical inconsistencies.
- Analyze banking transactions, customer demographics, loan portfolios, card usage, and customer support operations.
- Evaluate branch-level performance and compare banking operations across branches.
- Develop meaningful business KPIs and metrics.
- Build interactive Power BI dashboards to communicate findings effectively.

---

## 🛠️ Tech Stack

| Technology         | Purpose                                                                       |
| ------------------ | ----------------------------------------------------------------------------- |
| PostgreSQL         | Database creation, data validation, and SQL analysis                          |
| SQL                | Data exploration, aggregation, joins, CTEs, subqueries, and business analysis |
| Microsoft Power BI | Interactive dashboard development and visualization                           |
| DAX                | KPI calculations and analytical measures                                      |
| Power Query        | Data preparation and transformation                                           |
| Git & GitHub       | Version control and project documentation                                     |

---

## 📂 Project Structure

```text
banking-data-analysis/
│
├── data/
│   ├── branches.csv
│   ├── customers.csv
│   ├── employees.csv
│   ├── accounts.csv
│   ├── loans.csv
│   ├── cards.csv
│   ├── support_tickets.csv
│   ├── transactions.csv
│   ├── loan_payments.csv
│   └── card_transactions.csv
│
├── schema/
│   └── Database schema files
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_data_validation.sql
│   ├── 03_transaction_analysis.sql
│   ├── 04_customer_analysis.sql
│   ├── 05_loan_analysis.sql
│   ├── 06_card_analysis.sql
│   ├── 07_customer_support_analysis.sql
│   ├── 08_branch_analysis.sql
│   └── 09_overall_banking_analysis.sql
│
├── powerbi/
│   └── Banking_data_analysis.pbix
│
├── dashboard_images/
│   └── Power BI dashboard screenshots
│
└── README.md
```

---

# 🗄️ Database Design & SQL Analysis

The database consists of **10 interconnected tables**, designed using primary key and foreign key constraints to maintain relational integrity.

### Database Tables

| Table               | Description                                     |
| ------------------- | ----------------------------------------------- |
| `branches`          | Banking branch information                      |
| `customers`         | Customer demographics and financial information |
| `employees`         | Employee details and branch assignments         |
| `accounts`          | Customer bank accounts and account balances     |
| `loans`             | Loan details, amounts, and status               |
| `cards`             | Customer debit and credit card information      |
| `support_tickets`   | Customer complaints and support records         |
| `transactions`      | Banking transaction records                     |
| `loan_payments`     | Loan repayment information                      |
| `card_transactions` | Card transaction records and fraud indicators   |

The tables were created in a carefully planned sequence, considering the dependencies between tables and their primary and foreign key relationships.

Additionally, useful database indexes were created to improve query performance and support efficient data retrieval.

## 📑 SQL Analysis Workflow

The SQL analysis is divided into nine scripts, each focusing on a specific stage of the project.

### 01. Database Creation — `01_create_tables.sql`

- Created all 10 relational database tables.
- Defined appropriate data types for each column.
- Established primary key constraints.
- Established foreign key relationships between related tables.
- Maintained referential integrity while creating the database.
- Created useful indexes to improve query performance.

### 02. Data Validation — `02_data_validation.sql`

Performed comprehensive data quality checks before beginning the business analysis.

Key validations included:

- Duplicate record identification.
- NULL value detection.
- Invalid foreign key identification.
- Invalid categorical and numerical values.
- Logical inconsistencies across related columns.
- Date-related validation.
- Constraint and referential integrity checks.

The objective was to ensure that the database was reliable and suitable for further analysis.

### 03. Transaction Analysis — `03_transaction_analysis.sql`

Analyzed banking transaction performance and customer transaction behavior.

**Key analysis areas:**

- Overall transaction performance.
- Transaction type analysis.
- Transaction channel analysis.
- Merchant category analysis.
- Transaction purpose analysis.
- Monthly and yearly transaction trends.
- Customer-level transaction analysis.
- Account-level transaction analysis.

### 04. Customer Analysis — `04_customer_analysis.sql`

Explored customer demographics, financial characteristics, and banking relationships.

**Key analysis areas:**

- Overall customer overview.
- Gender-wise customer distribution.
- Occupation-wise customer distribution.
- Age group analysis.
- Customer income and credit score analysis.
- Customer acquisition trends.
- Account type distribution.
- Customers with multiple accounts.
- Top 10 customers by total account balance.
- Customers without bank accounts.
- Customer-level financial analysis.

### 05. Loan Analysis — `05_loan_analysis.sql`

Evaluated the bank's loan portfolio and repayment performance.

**Key analysis areas:**

- Overall loan portfolio analysis.
- Loan type analysis.
- Loan status analysis.
- Loan disbursement trends.
- Loan payment analysis.
- Loan repayment performance.

### 06. Card Analysis — `06_card_analysis.sql`

Analyzed card portfolios, card usage patterns, transaction activities, and potential fraud risks.

**Key analysis areas:**

- Overall card portfolio analysis.
- Card type analysis.
- Card status analysis.
- Expired card identification.
- Card issuance trends.
- Overall card transaction analysis.
- Merchant category analysis.
- Card transaction trends.
- Fraud transaction analysis.
- Fraud distribution by merchant category.
- Card-level transaction analysis.

### 07. Customer Support Analysis — `07_customer_support_analysis.sql`

Evaluated customer support operations and service performance.

**Key analysis areas:**

- Overall customer support performance.
- Issue type analysis.
- Ticket status analysis.
- Ticket resolution time analysis.
- Customer satisfaction analysis.
- Customer satisfaction by issue type.

### 08. Branch Analysis — `08_branch_analysis.sql`

Compared banking operations and financial performance across different branches.

**Key analysis areas:**

- Overall branch performance.
- Employee distribution by branch.
- Customer distribution by branch.
- Account and deposit analysis by branch.
- Account type distribution across branches.
- Transaction performance by branch.
- Transaction channel analysis.
- Loan portfolio performance by branch.
- Loan repayment performance by branch.
- Branch-wise monthly transaction performance.

### 09. Overall Banking Analysis — `09_overall_banking_analysis.sql`

Combined the major analytical areas to develop a comprehensive view of banking operations.

**Key analysis areas:**

- Overall banking KPIs.
- Customer and account overview.
- Transaction performance overview.
- Loan portfolio and repayment performance.
- Card usage and fraud risk analysis.
- Customer support performance.
- Branch performance comparison.

---

# 📊 Power BI Dashboards

After completing the SQL analysis, the workflow moved to Microsoft Power BI to transform analytical results into interactive dashboards.

The dashboards provide a visual overview of banking operations and allow users to explore important metrics, trends, customer segments, and performance indicators.

### Dashboard Areas

| Dashboard                | Focus                                                       |
| ------------------------ | ----------------------------------------------------------- |
| Executive Overview       | Overall banking KPIs and business performance               |
| Customer Analysis        | Customer demographics, income, credit, and account behavior |
| Branch Analysis          | Branch performance and operational comparison               |
| Transaction Analysis     | Transaction volume, value, channels, and trends             |
| Card & Card Transactions | Card portfolio, usage, and fraud analysis                   |
| Loans & Loan Payments    | Loan portfolio and repayment performance                    |
| Customer Support         | Support tickets, resolution, and satisfaction               |

### 📸 Dashboard Previews

Explore the dashboard screenshots in the [`dashboard_images`](dashboard_images/) directory.

**Interactive Power BI Report:** [`Banking_data_analysis.pbix`](powerbi/Banking_data_analysis.pbix)

To explore the interactive report, download the PBIX file and open it using Microsoft Power BI Desktop.

---

## 🔍 Key Business Areas Covered

This project explores seven major areas of banking analytics:

| Business Area         | Analytical Focus                                           |
| --------------------- | ---------------------------------------------------------- |
| Customer Analytics    | Demographics, income, credit scores, and account ownership |
| Transaction Analytics | Transaction volume, value, channels, and trends            |
| Loan Analytics        | Loan distribution, disbursement, and repayment             |
| Card Analytics        | Card portfolio, transaction behavior, and fraud            |
| Customer Support      | Ticket management, resolution time, and satisfaction       |
| Branch Analytics      | Branch-wise operational and financial performance          |
| Banking Performance   | Overall KPIs and cross-functional performance              |

---

## 🚀 How to Explore the Project

### 1. Clone the Repository

```bash
git clone https://github.com/ashutoshkashyap04/banking-data-analysis.git

cd banking-data-analysis
```

### 2. Set Up PostgreSQL

- Install PostgreSQL and open pgAdmin or your preferred SQL client.
- Create a new database.
- Import the provided CSV datasets into their respective tables.

### 3. Execute SQL Scripts

Execute the SQL scripts in the following order:

```text
01_create_tables.sql
02_data_validation.sql
03_transaction_analysis.sql
04_customer_analysis.sql
05_loan_analysis.sql
06_card_analysis.sql
07_customer_support_analysis.sql
08_branch_analysis.sql
09_overall_banking_analysis.sql
```

The scripts cover database creation, data validation, and business-focused analysis.

### 4. Open Power BI Dashboard

- Install Microsoft Power BI Desktop.
- Download `Banking_data_analysis.pbix` from the `powerbi/` directory.
- Open the file using Power BI Desktop.
- If required, update the data source settings to match your local database connection.
- Refresh the data and explore the interactive dashboards.

---

## 💡 Skills Demonstrated

This project demonstrates practical experience in:

**SQL & Database Management**

- Relational database design
- Primary and foreign key constraints
- Indexing and query optimization
- Data validation and integrity checks
- Complex SQL queries and joins
- Aggregations, subqueries, and CTEs
- Business-oriented SQL analysis

**Business & Financial Analytics**

- Banking operations analysis
- Customer segmentation
- Financial transaction analysis
- Loan portfolio analysis
- Credit and fraud risk analysis
- Customer support performance
- Branch performance evaluation
- KPI development

**Business Intelligence & Visualization**

- Power BI dashboard development
- Data modeling
- DAX measures
- Interactive reporting
- Data visualization
- Business performance monitoring

---

## 👨‍💻 Author

**Ashutosh Kashyap**

AI & Cyber Security Student&#x20;

- 🎓 Institute: IIT Patna
- 💻 GitHub: [@ashutoshkashyap04](https://github.com/ashutoshkashyap04)
- 🔗 Project Repository: [Banking Data Analysis](https://github.com/ashutoshkashyap04/banking-data-analysis)

---

\<p align="center">
&#x20; \<strong>⭐ If you find this project useful, consider giving the repository a star!\</strong>
&#x20; \<br/>\<br/>
&#x20; \<i>Exploring data. Discovering patterns. Driving better business decisions.\</i>
\</p>
