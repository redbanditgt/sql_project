# 📊 Data Analyst Job Market Analysis (SQL)

## 1. Introduction
This project explores the 2023 data analyst job market using SQL to uncover **top-paying roles**, **most in-demand skills**, and **high-ROI skills** where strong market demand meets high compensation.

🔍 **SQL Queries:** Check out the full query files here: [`/project_sql/`](/project_sql/)

---

## 2. Background
Navigating the data analytics job market requires knowing which technical skills actually drive hiring and compensation rather than guessing. This project uses a real-world 2023 job postings dataset from Luke Barousse's *SQL for Data Analytics* course—structured as a star schema (`job_postings_fact`, `company_dim`, `skills_dim`, and `skills_job_dim`) covering job titles, salaries, locations, and required skills.

### Core Business Questions
1. What are the top-paying remote Data Analyst jobs?
2. What skills are required for these top-paying jobs?
3. What skills are most in demand for Data Analysts overall?
4. Which skills are associated with the highest average salaries?
5. What are the most optimal skills to learn (high demand + high salary)?

---

## 3. Tools Used
* **SQL:** Core language used for querying, joining, and aggregating relational job market data.
* **PostgreSQL:** Relational database management system (RDBMS) used to store and manage the dataset.
* **Visual Studio Code & pgAdmin:** Used for database setup, schema indexing, and executing SQL scripts.
* **Git & GitHub:** Version control and portfolio documentation.

---

## 4. The Analysis
Each query was designed to isolate a specific dimension of the Data Analyst job market.

### 1. Top-Paying Data Analyst Jobs
Filtered remote (`Anywhere`) Data Analyst postings with non-null annual salaries to identify the highest-paying roles.

```sql
SELECT
    job_id,
    job_title,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_location = 'Anywhere' AND
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10;
```

**Key Findings:**
* **Wide Salary Range:** Top 10 remote Data Analyst roles span from **$184,000 to $650,000**, showing substantial upside at senior and principal levels.
* **Diverse Employers:** High-paying roles are not limited to Big Tech—companies across media, finance, and telecom (e.g., SmartAsset, Meta, AT&T) offer competitive compensation.
* **Role Specialization:** Titles range from *Data Analyst* to *Principal Data Analyst* and *Director of Analytics*, showing clear career progression paths.

---

### 2. Skills Required for Top-Paying Jobs
Joined the top 10 highest-paying remote jobs (via a CTE) with `skills_job_dim` and `skills_dim` to pinpoint the exact technical stack employers pay a premium for.

```sql
WITH top_paying_jobs AS (
    SELECT
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst' AND
        job_location = 'Anywhere' AND
        salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)
SELECT
    top_paying_jobs.*,
    skills
FROM top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY
    salary_year_avg DESC;
```

**Key Findings:**
* **Core Triad:** **SQL** (8 mentions), **Python** (7 mentions), and **Tableau** (6 mentions) dominate the highest-paying postings.
* **Supporting Stack:** Tools like **R**, **Snowflake**, **Pandas**, and **Excel** frequently appear alongside the core triad.

---

### 3. Most In-Demand Skills for Data Analysts
Aggregated skill counts across all remote Data Analyst postings to measure sheer market demand.

```sql
SELECT
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_work_from_home = TRUE
GROUP BY
    skills
ORDER BY
    demand_count DESC
LIMIT 5;
```

**Key Findings:**
* **SQL** and **Excel** remain the foundational baseline across the vast majority of listings.
* **Python**, **Tableau**, and **Power BI** round out the top 5, reinforcing the need for both programmatic analysis and BI visualization.

---

### 4. Top-Paying Skills Based on Salary
Calculated the average annual salary associated with each skill across Data Analyst roles.

```sql
SELECT
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    salary_year_avg IS NOT NULL AND
    job_work_from_home = TRUE
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 25;
```

**Key Findings:**
* **Engineering & Cloud Premium:** Big data, cloud, and DevOps-adjacent tools (e.g., **PySpark**, **Databricks**, **GCP**, **Elasticsearch**, **Bitbucket**) command the highest average salaries.
* **ML & Automation:** Exposure to Python libraries (**Pandas**, **NumPy**, **Scikit-learn**) pushes analysts into higher compensation bands compared to reporting-only roles.

---

### 5. Most Optimal Skills to Learn (High Demand + High Salary)
Combined demand volume (`COUNT`) and average compensation (`AVG`) with a minimum demand threshold (`HAVING COUNT > 10`) to filter out niche outliers and identify the highest-ROI skills.

```sql
SELECT
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    salary_year_avg IS NOT NULL AND
    job_work_from_home = TRUE
GROUP BY
    skills_dim.skill_id
HAVING
    COUNT(skills_job_dim.job_id) > 10
ORDER BY
    avg_salary DESC,
    demand_count DESC
LIMIT 25;
```

**Key Findings:**
* **Best High-Demand / High-Pay Balance:** **Python**, **Tableau**, **R**, **Snowflake**, and **SQL** offer the strongest combination of job volume and salary upside.
* **Cloud & BI Differentiation:** Adding cloud data warehouses (**Snowflake**, **BigQuery**, **Azure**, **AWS**) or **Looker** on top of SQL/Python is the clearest lever for moving above median analyst pay.

---

## 5. What I Learned
* **Relational Database Architecture:** Loaded and queried a multi-table star schema (`job_postings_fact` joined to dimension tables) using primary/foreign keys and indexes in PostgreSQL.
* **Complex Query Construction:** Built multi-table `INNER` and `LEFT` joins, Common Table Expressions (`WITH` clauses), and subqueries to structure readable, modular SQL.
* **Data Aggregation & Filtering:** Used `GROUP BY`, `HAVING`, `COUNT()`, `AVG()`, and `ROUND()` to separate statistically meaningful trends from low-volume salary outliers.
* **Analytical Translation:** Practiced converting open-ended business questions into structured, reproducible SQL queries and concise executive takeaways.

---

## 6. Conclusions
### Key Insights
1. **SQL is Non-Negotiable:** It ranks at the top for both overall market demand and presence in top-paying remote roles.
2. **Specialization Drives Pay:** Moving from standard reporting (Excel/SQL) to programmatic analysis and cloud ecosystems (Python, Snowflake, BigQuery, AWS/Azure) yields the biggest salary jump.
3. **Prioritize Optimal Skills:** For job seekers, focusing on the intersection of demand and compensation—**SQL + Python + a BI tool (Power BI/Tableau) + Cloud Data Warehousing**—provides the highest return on study time.

### Closing Thoughts
This project strengthened my practical SQL workflow from database setup in PostgreSQL to writing analytical queries for real-world decision-making. It also established a repeatable template for evaluating labor market trends directly from raw relational data.