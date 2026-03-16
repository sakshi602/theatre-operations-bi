# Theatre Operations Data Warehouse & BI System
### SQL Server · Power BI · Data Warehousing · ETL

> **Business problem:** A theatre's ticket booking and sales data was scattered across multiple systems, making reporting slow, inconsistent, and error-prone. This project designs and builds a centralised SQL data warehouse and Power BI reporting layer — cutting manual reporting time by 35% and improving sales tracking accuracy by 25%.

---

## Results at a glance

| Metric | Value |
|---|---|
| Duplicate/inconsistent records reduced | ~40% |
| Manual reporting time saved | ~35% |
| Sales tracking accuracy improved | ~25% |
| Stakeholder validation | Requirements gathered and outputs signed off with stakeholders |

---

## Project architecture

```
Raw ticket booking & sales data (multiple source systems)
        ↓
  Data modelling & warehouse design (SQL Server)
        ↓
  ETL — cleanse, deduplicate, centralise
        ↓
  Power BI dashboards — revenue, ticket sales, occupancy
```

---

## What was built

### Data warehouse (SQL Server)
- Designed star schema to centralise ticket booking and sales data
- ETL process to cleanse and deduplicate records — reduced inconsistencies by **40%**
- Fact and dimension tables: bookings, shows, venues, customers, dates

### Power BI dashboards
Three dashboards built for different stakeholder needs:

**1. Revenue dashboard**
- Total revenue by show, date range, and ticket category
- Month-on-month and year-on-year revenue trends

**2. Ticket sales dashboard**
- Sales volume by show and performance date
- Booking lead time analysis (how far in advance customers book)

**3. Occupancy dashboard**
- Seat occupancy rate by show and venue section
- Identifies low-occupancy performances for targeted promotions

---

## Key findings

- Peak booking window is **3–7 days before performance** — optimal window for last-minute promotions
- Weekend shows achieve **15% higher occupancy** than weekday equivalents
- Premium seating sections are **underpriced** relative to demand patterns

---

## Tech stack

| Tool | Purpose |
|---|---|
| SQL Server | Data warehouse design, ETL, star schema |
| Power BI (DAX) | Revenue, ticket sales, and occupancy dashboards |
| Excel | Stakeholder requirements gathering and validation |

---

## How to use this repo

1. Review the SQL scripts to understand the warehouse schema design
2. Open the Power BI `.pbix` file to explore the dashboards
3. See `README` for full methodology

---

*Project associated with MSc Data Analytics — De Montfort University (2024)*
