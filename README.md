# SQL_Covid19-Data-Exploration
# COVID-19 Data Exploration with SQL

## Overview
This project explores global COVID-19 data using SQL to analyze infection trends, death rates, and vaccination progress across countries and continents. The analysis demonstrates practical SQL skills commonly used in data analytics and business intelligence workflows.

The project focuses on transforming raw pandemic data into meaningful insights through queries, aggregations, joins, window functions, CTEs, temporary tables, and views.

---

## Objectives
- Analyze global COVID-19 cases and deaths
- Compare infection rates across countries
- Examine vaccination progress over time
- Practice advanced SQL querying techniques
- Prepare analytical datasets for visualization tools

---

## Dataset
The project uses two datasets:

### 1. CovidDeaths
Contains:
- Total cases
- New cases
- Total deaths
- Population
- Country and continent information

### 2. CovidVaccinations
Contains:
- Daily vaccination counts
- Vaccination trends by country and date

---

## SQL Skills Demonstrated
- Joins
- Common Table Expressions (CTEs)
- Temporary Tables
- Window Functions
- Aggregate Functions
- Data Type Conversion
- Views Creation
- Filtering and Sorting
- Analytical Queries

---

## Key Analyses

### Total Cases vs Total Deaths
Calculated death percentages to evaluate the likelihood of death after contracting COVID-19.

### Infection Rate by Population
Compared total cases against population size to determine infection percentages across countries.

### Highest Infection Rates
Identified countries with the highest proportion of infected population.

### Highest Death Counts
Analyzed countries and continents with the highest COVID-19 death counts.

### Global Statistics
Computed worldwide totals for:
- Cases
- Deaths
- Global death percentage

### Vaccination Progress
Used window functions to calculate rolling vaccination totals and percentage of population vaccinated over time.

---

## Example SQL Features Used

### Window Function
```sql
SUM(CONVERT(int,vac.new_vaccinations))
OVER (
    PARTITION BY dea.Location
    ORDER BY dea.location, dea.Date
) AS RollingPeopleVaccinated

## Common Table Expression (CTE)

```sql
WITH PopvsVac AS (
    ...
)
SELECT *
FROM PopvsVac
```

---

## View Creation

```sql
CREATE VIEW PercentPopulationVaccinated AS
SELECT ...
```

---

## Project Structure

```text
SQL_Covid19-Data-Exploration/
│
├── Covid19_Data_Exploration.sql
├── README.md
└── datasets/
```

---

## Tools & Technologies

- SQL
- PostgreSQL / SQL Server
- GitHub

---

## Learning Outcomes

Through this project, I strengthened my ability to:

- Write complex analytical SQL queries
- Work with large real-world datasets
- Use SQL for exploratory data analysis
- Organize reusable SQL workflows
- Prepare datasets for dashboard visualization

---

## Future Improvements

- Build interactive dashboards using Tableau or Power BI
- Add time-series trend visualizations
- Include automated data cleaning scripts
- Expand analysis with regional comparisons

---

## Author

Quynh Anh Nguyen (Grace)

GitHub: https://github.com/Grace-VN
