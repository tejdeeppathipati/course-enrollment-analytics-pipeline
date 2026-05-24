# Course Enrollment & Department Analytics Pipeline

Python, SQL, PostgreSQL, and Power BI project for turning raw academic enrollment records into analytics-ready reporting tables and dashboard extracts.

## What This Project Shows

- Designed a normalized relational model for departments, instructors, courses, terms, section capacity, student enrollments, and grades.
- Built a Python ETL workflow that cleans raw CSV files, validates referential integrity, standardizes academic terms and grades, and loads PostgreSQL tables.
- Wrote SQL reporting queries for enrollment trends, course capacity utilization, pass rates, and department-level performance.
- Prepared Power BI-ready views and CSV extracts for dashboarding across academic terms.

## Repository Structure

```text
course-enrollment-analytics-pipeline/
  data/raw/                 Source CSV files
  data/processed/           Local ETL outputs and Power BI CSV extracts
  docs/                     Data dictionary and dashboard specification
  scripts/                  Command-line entry points
  sql/schema.sql            PostgreSQL schema and analytics views
  sql/reports/              Reusable SQL report queries
  src/course_analytics/     Python ETL package
  tests/                    Data quality unit tests
```

## Quick Start

Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the ETL locally without PostgreSQL:

```bash
python scripts/run_pipeline.py --source-dir data/raw --output-dir data/processed
```

This writes cleaned CSV files to `data/processed/tables/`.

Optional: start PostgreSQL with Docker and load the warehouse:

```bash
docker compose up -d
cp .env.example .env
python scripts/run_pipeline.py --source-dir data/raw --load-postgres
```

Generate Power BI-ready CSV extracts:

```bash
python scripts/export_powerbi_views.py --tables-dir data/processed/tables --output-dir data/processed/powerbi
```

Run tests:

```bash
pytest
```

## PostgreSQL Reporting

After loading PostgreSQL, run any query under `sql/reports/`:

```bash
psql "$DATABASE_URL" -f sql/reports/department_performance.sql
```

The schema also creates analytics views:

- `analytics.v_enrollment_trends`
- `analytics.v_capacity_utilization`
- `analytics.v_pass_rates`
- `analytics.v_department_performance`

These are intended as Power BI sources through the PostgreSQL connector.

## Dashboard Pages

The Power BI dashboard design is documented in [docs/powerbi_dashboard_spec.md](docs/powerbi_dashboard_spec.md). Recommended pages:

1. Enrollment Overview
2. Capacity & Demand
3. Pass Rate Analysis
4. Department Performance

## Resume Alignment

This project directly supports the resume description:

> Designed a relational database and ETL workflow to clean, validate, and load course enrollment, grade, and department records for analytics-ready SQL querying.

> Built SQL reports and Power BI dashboards to analyze enrollment trends, course capacity, pass rates, and department-level performance across academic terms.
