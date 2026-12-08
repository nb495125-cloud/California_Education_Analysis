# California Educational Attainment and Personal Income Analysis

## Project overview

This project explores the relationship between age, educational attainment, personal income, gender, and population in California from 2008 through 2014. It loads the historical census-style data into MySQL and derives the education distribution of three age bands, then applies those distributions to a population-projection table to estimate future education demand.

The project answers two analytical questions:

1. What share of each age band has each educational attainment?
2. How many people in projected future age bands might have each educational attainment?

The repository is intentionally small and SQL-focused. It demonstrates data ingestion, table creation, derived-table analysis, aggregation, joins, and projection logic in MySQL.

## Repository structure

```text
04.California Education/
|-- 01.California Education Create Tables Load Data.sql
|-- 02.California Education Data Analysis.sql
|-- README.md
|-- INTERVIEW_GUIDE.md
`-- datasets/
    |-- cleaned_CA_Educational_Attainment___Personal_Income_2008-2014.csv
    `-- original/
        |-- CA_Educational_Attainment___Personal_Income_2008-2014.csv
        `-- source.txt
```

- `01.California Education Create Tables Load Data.sql` creates `ca_edu` and loads the cleaned CSV.
- `02.California Education Data Analysis.sql` calculates historical education coefficients and creates a `demographics` table.
- `cleaned...csv` is the analysis-ready historical dataset.
- `original...csv` is the source-form dataset.
- `source.txt` contains source URLs for the original data.

## Dataset summary

The cleaned CSV contains 1,060 data rows, with a header and six fields:

| Field | SQL column | Type in SQL | Description |
|---|---|---|---|
| Year | `date_year` | `TEXT` | Observation year: 2008 to 2014 |
| Age | `age` | `TEXT` | California age band |
| Gender | `gender` | `VARCHAR(6)` | Male or Female |
| Educational Attainment | `edu_attainment` | `TEXT` | Highest education category |
| Personal Income | `income` | `TEXT` | Income category |
| Population Count | `population` | `INT` | Number of people represented by the record |

Dataset dimensions:

- 7 years: 2008 through 2014
- 3 age bands: `00 to 17`, `18 to 64`, `65 to 80+`
- 2 genders: Male and Female
- 5 education categories
- 8 personal-income categories
- 190,366,967 people across all rows

The five education categories are:

- Children under 15
- No high school diploma
- High school or equivalent
- Some college, less than 4-yr degree
- Bachelor's degree or higher

The historical age-band population totals are approximately:

| Age band | Historical population represented |
|---|---:|
| 00 to 17 | 9,787,619 |
| 18 to 64 | 151,806,895 |
| 65 to 80+ | 28,772,453 |

The two datasets have the same 1,060 rows and 1,061 lines including the header. The original CSV has 34 blank population values; the cleaned CSV represents those values as `0`. The cleaned file is 34 bytes larger in this environment and contains no remaining blank population values.

## Analytical methodology

### 1. Calculate education coefficients

For each age band, the project calculates:

```text
education coefficient =
    population in age band and education category
    / total population in age band
```

The coefficient represents the estimated proportion of people in that age band in each education category.

The SQL aggregation is:

```sql
SELECT
    ca_edu.age,
    ca_edu.edu_attainment,
    SUM(ca_edu.population) / total_pop_by_age.total_population AS coefficient
FROM ca_edu
JOIN (
    SELECT age, SUM(population) AS total_population
    FROM ca_edu
    GROUP BY age
) AS total_pop_by_age
  ON ca_edu.age = total_pop_by_age.age
GROUP BY ca_edu.age, ca_edu.edu_attainment;
```

The derived `demographics` table stores one row per age/education combination:

```sql
CREATE TABLE demographics AS
SELECT
    ca_edu.age,
    ca_edu.edu_attainment,
    SUM(ca_edu.population) / total_pop_by_age.total_population AS coefficient
FROM ca_edu
JOIN (
    SELECT age, SUM(population) AS total_population
    FROM ca_edu
    GROUP BY age
) AS total_pop_by_age
  ON ca_edu.age = total_pop_by_age.age
GROUP BY ca_edu.age, ca_edu.edu_attainment;
```

MySQL integer division can affect exact values if both operands are integers. Cast one value to a decimal type or multiply by `1.0` before division when exact coefficient precision is required:

```sql
SUM(ca_edu.population) * 1.0 / total_pop_by_age.total_population
```

Coefficients calculated across all rows in this repository are approximately:

| Age band | Education | Coefficient |
|---|---|---:|
| 00 to 17 | Bachelor's degree or higher | 0.001499 |
| 00 to 17 | Children under 15 | 0.000000 |
| 00 to 17 | High school or equivalent | 0.011737 |
| 00 to 17 | No high school diploma | 0.977411 |
| 00 to 17 | Some college, less than 4-yr degree | 0.009353 |
| 18 to 64 | Bachelor's degree or higher | 0.303232 |
| 18 to 64 | High school or equivalent | 0.234361 |
| 18 to 64 | No high school diploma | 0.167010 |
| 18 to 64 | Some college, less than 4-yr degree | 0.295397 |
| 65 to 80+ | Bachelor's degree or higher | 0.297863 |
| 65 to 80+ | High school or equivalent | 0.251992 |
| 65 to 80+ | No high school diploma | 0.199813 |
| 65 to 80+ | Some college, less than 4-yr degree | 0.250332 |

These proportions are pooled across 2008-2014. They should not be interpreted as a year-specific demographic distribution unless the SQL is restricted to a particular year.

### 2. Estimate projected education demand

The second query expects an external table named `pop_proj` containing at least:

- `date_year`
- `age`
- `population`

It aggregates projected population by year and age, joins it to the appropriate education distribution, and estimates demand:

```sql
SELECT
    temp_pop.date_year AS 'Year',
    demographics.edu_attainment AS 'Education',
    ROUND(SUM(temp_pop.total_pop * demographics.coefficient)) AS 'Demand'
FROM (
    SELECT date_year, age, SUM(population) AS total_pop
    FROM pop_proj
    GROUP BY age, date_year
) AS temp_pop
JOIN demographics
  ON demographics.age = CASE
        WHEN temp_pop.age < 18 THEN '00 to 17'
        WHEN temp_pop.age < 64 THEN '65 to 80+'
        ELSE '18 to 64'
      END
GROUP BY 1, 2;
```

The CASE expression is currently incorrect as an age-band mapping:

```sql
WHEN temp_pop.age < 64 THEN '65 to 80+'
ELSE '18 to 64'
```

For numeric ages, the likely intended mapping is:

```sql
CASE
    WHEN temp_pop.age < 18 THEN '00 to 17'
    WHEN temp_pop.age < 65 THEN '18 to 64'
    ELSE '65 to 80+'
END
```

This version should only be used if `pop_proj.age` is numeric. If it contains strings such as `18 to 64`, the query should normalize or join by an exact string key instead. The repository does not include `pop_proj`, so the projection query cannot be executed without adding that table or supplying the missing projection source.

## Data quality and assumptions

1. The original 34 blank population values are written as `0` in the cleaned CSV.
2. `population` is currently used as an integer count. Blank or invalid values should be validated before loading.
3. Income and gender are loaded but are not used in the current education-coefficient calculations.
4. Coefficients ignore time-year changes and pool all seven historical years.
5. `Children under 15` is an education category and contributes `0` to all age totals except the youngest band; the final distribution can still be used if it is included consistently.
6. The projection assumes historical education proportions remain constant in future years.
7. The age-band mapping and `pop_proj` schema are not fully defined in this repository.
8. The SQL's `cofficient` misspelling is an alias only and does not affect the result, but the `demographics` query uses the correctly spelled `coefficient` alias.

## Setup

### Requirements

- MySQL Server
- MySQL command-line client
- Local-infile support enabled at both client and server levels
- A database named `ca_population`
- The `pop_proj` table only for the projection portion

### Steps

1. Create the database:

```sql
CREATE DATABASE ca_population;
USE ca_population;
```

2. Start the MySQL client with local file loading enabled:

```shell
mysql --local_infile=1 -u root -p
```

3. Update the `LOAD DATA LOCAL INFILE` path in the first SQL file. Use a path available on the machine running MySQL:

```sql
LOAD DATA LOCAL INFILE 'C:\\Users\\User\\cleaned_CA_Educational_Attainment___Personal_Income_2008-2014.csv'
INTO TABLE ca_edu
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;
```

On MySQL installations that run the server in a restricted environment, loading a local client file may require server configuration such as:

```sql
SET GLOBAL local_infile = 1;
```

4. Run `01.California Education Create Tables Load Data.sql`.
5. Run `02.California Education Data Analysis.sql`.
6. Verify the load:

```sql
SELECT COUNT(*) AS loaded_rows FROM ca_edu;
SELECT COUNT(*) AS demographics_rows FROM demographics;
SELECT * FROM demographics ORDER BY age, edu_attainment;
```

## Validation queries

Check that education coefficients sum to 1.0 for each age band:

```sql
SELECT age,
       ROUND(SUM(coefficient), 6) AS coefficient_total
FROM demographics
GROUP BY age;
```

Check the historical population by year:

```sql
SELECT date_year,
       SUM(population) AS population_count
FROM ca_edu
GROUP BY date_year
ORDER BY date_year;
```

Check the education distribution for a specific age band:

```sql
SELECT edu_attainment,
       coefficient
FROM demographics
WHERE age = '18 to 64'
ORDER BY edu_attainment;
```

Check that no load data is missing unexpectedly:

```sql
SELECT
    COUNT(*) AS rows_loaded,
    SUM(population IS NULL) AS null_population,
    COUNT(DISTINCT date_year) AS distinct_years
FROM ca_edu;
```

## Known issues and recommended improvements

- Add a primary key or composite key after reviewing intended grain.
- Change `date_year` from `TEXT` to `DATE` and transform CSV dates consistently.
- Add foreign-key-style reference tables for age, gender, income, and education categories.
- Add constraints for population values that must be non-negative.
- Replace pooled coefficients with year-specific coefficients if trends are analytically important.
- Add a data dictionary and source provenance.
- Add the population-projection source and explicit `pop_proj` schema.
- Correct the projection CASE mapping and add unit test-style validation for every age band.
- Use decimal arithmetic in MySQL to avoid integer-division behavior.
- Filter or model uncertainty; raw historical proportions do not establish causality or guarantee future demand.
- Add `ORDER BY` and explicit decimal formatting to make report output reproducible.

## Interview and usage note

This project is well-suited to a data/SQL interview conversation because it includes ingestion, grouping, derived tables, self-contained subqueries, joins, and a practical policy-style use case. See [INTERVIEW_GUIDE.md](INTERVIEW_GUIDE.md) for project explanation, SQL discussion, likely questions, and sample answers.
