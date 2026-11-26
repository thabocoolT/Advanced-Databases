<div align="center">

# Driver Earnings, Platform Commission & Payout Optimization

**CMPG321 — Advanced Databases | Data Alchemists — Group 36**

A PostgreSQL research project exploring ride-hailing driver earnings, platform commission, and estimated earnings after fuel across South Africa.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-4479A1)
![Research](https://img.shields.io/badge/Research-RQ1--RQ6-6C5CE7)

</div>

---

## Project Demo & Visuals

### Database Design

![Entity Relationship Diagram](03_ERD/ERD.png)

_Relational database design for the ride-hailing analysis._

### Research Analysis

Explore the SQL queries and analysis for each research question:

- [SQL Research Queries](02_SQL_Queries/)
- [Research Analysis](04_Analysis/)
- [Project Report](05_Report/)

> Research charts and visualisations can be added here once the final images are available.

---

## At a Glance

| Item               | Details                                                      |
| ------------------ | ------------------------------------------------------------ |
| Database           | PostgreSQL                                                   |
| Project Focus      | Driver earnings and platform commission                      |
| Dataset Coverage   | Seven South African cities                                   |
| Research Questions | RQ1–RQ6                                                      |
| Main Techniques    | Joins, aggregations, CTEs, calculated measures, SQL analysis |

---

## Project Overview

Ride-hailing drivers' recorded payouts can vary with platform commission, ride category, trip distance and duration, surge pricing, and operating location.

This project organises the available data in a relational database and uses SQL queries to compare these measures.

The goal is to produce clear, traceable findings from the dataset. Results describe patterns in the available data and should not be treated as proof that any single factor causes a particular outcome.

### Cities Covered

Johannesburg · Pretoria · Vanderbijlpark · Cape Town · Durban · Gqeberha · Potchefstroom

---

## Research Questions

| ID      | Focus                         | Analysis                                                                                                                 |
| ------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **RQ1** | Platform Differences          | Completed-trip counts, average fares, platform commissions, and driver payouts by platform affiliation.                  |
| **RQ2** | Commission and Fare Retention | How commission rates relate to the share of fare retained by drivers, using total-fare and commissionable-fare measures. |
| **RQ3** | Ride Category                 | Average and median payouts, payout-to-fare measures, distance, and duration across ride categories.                      |
| **RQ4** | Trip Conditions               | Payout patterns across peak/off-peak periods, surge-pricing bands, and trip-distance groups.                             |
| **RQ5** | City and Ride Category        | Comparisons of driver payouts and trip measures for city-and-category combinations.                                      |
| **RQ6** | Estimated Net Hourly Earnings | Estimated earnings after fuel using trip data, vehicle-consumption assumptions, and monthly fuel-price assumptions.      |

See the relevant SQL file for each question's filters, definitions, and calculations.

---

## Database Design

The database contains seven core tables:

| Table                 | Purpose                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| `sa_drivers`          | Driver details, platform affiliation, commission rate, rating, and operating city.                      |
| `sa_riders`           | Rider and account information.                                                                          |
| `vehicles`            | Vehicle details linked to drivers.                                                                      |
| `pricing_surge_zones` | Operating zones and fare-rate information.                                                              |
| `trip_headers`        | Trip information, including driver, zone, status, timing, and ride category.                            |
| `trip_fare_breakdown` | Fare components and trip measures such as commission, payout, distance, duration, and surge multiplier. |
| `trip_reviews`        | Trip review information.                                                                                |

The ERD and schema scripts define the actual keys, constraints, and relationships.

- [ERD Image](03_ERD/ERD.png)
- [ERD PDF](03_ERD/ERD.pdf)
- [Database Table Definitions](01_Databases/02_create_tables.sql)

---

## Repository Structure

```text
.
├── 01_Databases/       # Database setup, schema, backup, validation and indexes
├── 02_SQL_Queries/     # RQ1–RQ6 and additional SQL queries
├── 03_ERD/             # Entity-relationship diagram files
├── 04_Analysis/        # Research-question analysis materials
├── 05_Report/          # Project report
├── 06_Presentation/    # Presentation materials
├── 07_Dataset/         # Source CSV files
└── README.md           # Project overview and setup guide
```

---

## Important Notes

- Findings are based on the available dataset and the SQL definitions used in this project.
- Commission, fare, and driver payout are treated as separate measures.
- RQ6 estimates earnings after fuel only; it does not represent complete driver profit.
- Results are descriptive and do not establish causation.
