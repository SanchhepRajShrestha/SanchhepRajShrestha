<!-- Header -->
<div align="center">

```sql
SELECT * FROM developers WHERE passion = 'Databases' AND skills IN ('SQL', 'Python');
```

# Hi, I'm Sanchhep Raj Shrestha 👋
### Database Enthusiast  · SQL Craftsman · Python Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourprofile)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:you@email.com)
[![GitHub followers](https://img.shields.io/github/followers/yourusername?style=flat&label=Followers&color=6e40c9)](https://github.com/yourusername)

</div>

---

## 🗄️ About Me

I'm a **database enthusiast** who believes that well-structured data is the backbone of every great application. I spend my days designing efficient schemas, writing optimized queries, and building Python-powered data pipelines that turn raw data into actionable insight.

- 🔭 Currently working on **high-performance query optimization & ETL pipelines**
- 💡 Passionate about **database design**, **data modeling**, and **analytical engineering**
- 🎯 Goal: Make data faster, cleaner, and more reliable at every layer
- 📍 Based in **Butwal, Nepal**

---

## 🛠️ Tech Stack

### 🗃️ Databases & Query Languages
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Microsoft SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

### 🐍 Python Ecosystem
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## Certifications & Learning

| Status | Certification / Course |
|---|---|
| ✅ Completed | Basic AI Data Training |
| ✅ Completed | SQL for EDA and Cleaning |
| ✅ Completed | SQL for Data Analysis - Mode Analytics |
| 🔄 In Progress | PostgreSQL: Up and Running (O'Reilly) |
| 🎯 Planned | Oracle Database SQL Certified Associate |
| 🎯 Planned | AWS Certified Database - Specialty |

---

<!-- comment
## 🚀 Featured Projects

### 🔍 [QueryForge](https://github.com/yourusername/queryforge)
> A Python-powered SQL query analyzer and optimizer that parses execution plans and suggests index improvements.

`Python` `PostgreSQL` `SQLAlchemy` `Click CLI`  
⭐ Reduces query execution time by up to **60%** on complex joins · 200+ GitHub stars

---

### 📦 [PyETL Pipeline](https://github.com/yourusername/pyetl-pipeline)
> Production-ready ETL framework built with Python and Apache Airflow for batch data ingestion across multiple sources.

`Python` `Airflow` `Pandas` `PostgreSQL` `Docker`  
⚙️ Processes **5M+ records/day** with automated error recovery and alerting

---

### 📈 [SQL Analytics Toolkit](https://github.com/yourusername/sql-analytics-toolkit)
> A curated library of advanced SQL patterns — window functions, CTEs, recursive queries, and statistical aggregations.

`SQL` `PostgreSQL` `MySQL` `Jupyter Notebooks`  
📚 Reference library with **50+ real-world query examples** and documented explanations

---

### 🧹 [DataSanitizer](https://github.com/yourusername/datasanitizer)
> Lightweight Python library for automated data quality checks, deduplication, and schema validation against a database.

`Python` `Pandas` `SQLite` `pytest`  
✅ Plug-and-play data cleaning with customizable rule engines

---

## 💡 SQL Snippet of the Week

```sql
-- 🏆 Ranking customers by revenue with running totals
WITH customer_revenue AS (
    SELECT
        customer_id,
        customer_name,
        SUM(order_total)                                         AS total_revenue,
        RANK() OVER (ORDER BY SUM(order_total) DESC)            AS revenue_rank,
        SUM(SUM(order_total)) OVER (
            ORDER BY SUM(order_total) DESC
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        )                                                        AS running_total
    FROM orders
    WHERE order_date >= CURRENT_DATE - INTERVAL '1 year'
    GROUP BY customer_id, customer_name
)
SELECT *,
       ROUND(running_total / MAX(running_total) OVER () * 100, 2) AS cumulative_pct
FROM customer_revenue
ORDER BY revenue_rank;
```

---

Comment end
-->


## 🤝 Let's Connect

I'm always open to discussing **database architecture**, **query performance**, **data modeling**, or collaborating on open-source data tooling.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanchhep-shrestha-b7052237b/)
[![Email](https://img.shields.io/badge/Send_an_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:you@email.com)

</div>

---

<div align="center">

*"The database doesn't lie. The query just hasn't told the whole truth yet."*

</div>
