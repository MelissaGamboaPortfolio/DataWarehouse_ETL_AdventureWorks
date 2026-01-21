\# Sales Orders Data Warehouse, ETL \& Analytics Project



\## 📌 Project Overview

This project focuses on the design and implementation of an end-to-end \*\*Business Intelligence solution\*\*, centered on a \*\*SalesOrders fact table\*\* and multiple \*\*dimension tables\*\* implemented with different \*\*Slowly Changing Dimension (SCD) strategies\*\*.



The solution covers the full BI lifecycle, including:

\- Data extraction from an OLTP system

\- ETL processing and data warehousing

\- Analytical modeling

\- Data visualization using \*\*Tableau\*\*



The resulting Data Warehouse is designed to support analytical queries, dashboards, and data-driven decision-making.



---



\## 🎯 Project Goals

\- Design a \*\*star schema\*\* with a central `SalesOrders` fact table.

\- Implement dimension tables using appropriate \*\*SCD techniques\*\*.

\- Build a robust \*\*ETL pipeline\*\* for staging, dimensions, and facts.

\- Enable \*\*business-oriented analytics and visualization\*\*.

\- Support historical and trend analysis through a dimensional model.



---



\## 🏗️ Architecture Overview

The architecture follows a classic BI and analytics pattern:



1\. \*\*Source System\*\*

&nbsp;  - Relational OLTP database (AdventureWorks schema).



2\. \*\*Staging Layer\*\*

&nbsp;  - Raw data extracted from source tables.

&nbsp;  - Initial validation and minimal transformations.



3\. \*\*Data Warehouse Layer\*\*

&nbsp;  - Star schema with conformed dimensions.

&nbsp;  - Central `SalesOrders` fact table.



4\. \*\*ETL Orchestration\*\*

&nbsp;  - SSIS packages manage data extraction, transformation, and loading.



5\. \*\*Analytics \& Visualization\*\*

&nbsp;  - Tableau connects directly to the Data Warehouse.

&nbsp;  - Dashboards provide insights into sales performance and trends.



---



\## 🧱 Data Model



\### 🟦 Fact Table

\*\*SalesOrders\*\*

\- Stores transactional sales metrics.

\- Designed for aggregation and analytical workloads.

\- Linked to all dimension tables using surrogate keys.



\### 🟨 Dimension Tables

\- \*\*Customer\*\* \*(SCD Type 2)\* – Tracks historical customer attribute changes.

\- \*\*Product\*\* \*(SCD Type 2)\* – Preserves product history over time.

\- \*\*Employee\*\* \*(SCD Type 1 / 2)\* – Supports both overwriting and historical tracking.

\- \*\*Store\*\* \*(SCD Type 1)\* – Maintains current store attributes.

\- \*\*Date\*\* \*(Type 0)\* – Static calendar dimension.



This design enables accurate historical reporting and trend analysis.



---



\## 🔄 ETL Process

The ETL layer is implemented using \*\*SQL Server Integration Services (SSIS)\*\* and includes:



\- Extraction of data from OLTP source tables

\- Data cleansing and transformation

\- Loading data into staging tables

\- Dimension loading with SCD logic

\- Fact table population with validated relationships



The ETL workflow emphasizes modularity, maintainability, and data quality.



---



\## 📊 Data Visualization with Tableau

To support business analysis, the Data Warehouse is consumed by \*\*Tableau\*\*, where interactive dashboards are built to explore and analyze sales data.



Typical visualizations include:

\- Sales trends over time

\- Performance by product, customer, and territory

\- Comparative analysis across stores and employees

\- Historical analysis enabled by SCD-based dimensions



Tableau dashboards are designed to provide \*\*actionable insights\*\* and support data-driven decision-making.



