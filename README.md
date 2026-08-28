# medical-data-history-sql

# 🩺 Medical Data History Analysis (SQL)

## Overview
A SQL project analyzing a hospital database — patients, doctors, and admissions —
using 35+ queries to extract demographic, operational, and clinical insights. Built
as a Capstone Project during my Data Analytics Internship at DataMites Institute.

## Business Problem
Hospitals sit on large volumes of patient and admissions data that, without structured
querying, stays underused. This project demonstrates how SQL can surface insights that
support patient care quality, staffing, and administrative decisions.

## Database Structure
- `patients` — demographic and health details (name, gender, allergies, birth date,
  height, weight, province, city)
- `doctors` — attending physician details and specialty
- `admissions` — admission/discharge dates, diagnosis, attending doctor
- `province_names` — province lookup table

## Key Queries & What They Solve
- **Repeat-diagnosis detection** — patients admitted multiple times for the same
  diagnosis (using `GROUP BY` + `HAVING`)
- **Multi-table joins** — patients diagnosed with a specific condition, matched to the
  attending doctor's specialty and name (3-table join: patients → admissions → doctors)
- **BMI / obesity flagging** — calculated obesity status from weight and height using a
  `CASE` statement and the standard BMI formula
- **Formatted reporting** — full name formatting (`UPPER`/`LOWER`/`CONCAT`) for
  patient-facing display standards
- **Business-logic generation** — temporary password logic combining patient ID, last
  name length, and birth year
- **Aggregated reporting** — city-wise patient counts, province-wise height totals,
  allergy popularity ranking, and gender counts in a single row

## Tools & Techniques
SQL (MySQL) · Joins (INNER JOIN) · Subqueries · Aggregate Functions (`COUNT`, `SUM`,
`MAX`, `MIN`) · `CASE` Statements · String Functions (`CONCAT`, `UPPER`, `LOWER`,
`LENGTH`) · Date Functions (`YEAR`, `DAY`) · `GROUP BY` / `HAVING` · `UNION`

## How to View
Open `Medical_Data_History.sql` in any SQL editor (MySQL Workbench, DBeaver, etc.) or
review directly on GitHub — each query is commented with its business question.
