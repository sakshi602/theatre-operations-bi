# Online Sales Performance Dashboard
### Power BI · DAX · Data Modelling · ETL · Interactive BI

> **Business problem:** Raw online sales data across multiple tables offered no visibility into performance trends, top products, or regional patterns. This project transforms that data into a fully interactive Power BI dashboard — enabling drill-down analysis, custom filtering, and real-time KPI tracking for business stakeholders.

---

## Dashboard preview

> *Screenshot of dashboard here — drag your .pbix screenshot into this section*

---

## Results at a glance

| Metric | Detail |
|---|---|
| Dashboard type | Interactive, multi-visual sales performance report |
| Data sources | Multiple joined tables (orders, products, regions, customers) |
| Key features | Drill-down, slicers, cross-filtering, dynamic DAX measures |
| Visuals used | Bar, Pie, Donut, Clustered Bar, Line, Scatter, Area, Map |
| Business value | Instant visibility into revenue, orders, and sales trends — replacing manual reporting |

---

## Project architecture

```
Raw online sales data (multiple CSV/Excel tables)
        ↓
  ETL within Power BI Desktop — clean, transform, load
        ↓
  Data modelling — table relationships, star schema
        ↓
  DAX measures — KPIs, calculated columns, dynamic metrics
        ↓
  Interactive dashboard — drill-down, slicers, cross-filtering
```

---

## What was built

### Data preparation & modelling
- Imported and cleaned raw sales data using Power BI's built-in ETL (Power Query)
- Built relationships across multiple tables — orders, products, customers, regions
- Designed a star schema to optimise query performance and visual responsiveness

### DAX measures & calculations
- Total Revenue, Total Orders, Average Order Value
- Month-on-Month growth, Year-on-Year comparison
- Category-level and region-level contribution metrics
- Dynamic measures responding to slicer selections

### Interactive dashboard features
- **Drill-down analysis** — click from country → region → city level
- **Custom slicers** — filter by date range, product category, region, payment method
- **Cross-filtering** — selecting one visual automatically filters all others
- **Dynamic titles** — chart headings update based on active slicer selections

### Visualisations used

| Chart type | Business use |
|---|---|
| Bar & Clustered Bar | Category and sub-category revenue comparison |
| Line & Area Chart | Sales trend over time |
| Pie & Donut Chart | Revenue share by category or region |
| Scatter Chart | Quantity vs. profit margin analysis |
| Map Visualisation | Geographic sales distribution |
| Slicers & Filters | User-controlled interactive filtering |

---

## Key insights delivered

- Identified **top 3 revenue-generating product categories** driving 60%+ of total sales
- Revealed **seasonal sales peaks** — enabling better stock and campaign planning
- Highlighted **underperforming regions** with high order volume but low average order value
- Showed **payment method preferences** by customer segment

---

## Tech stack

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development, ETL, data modelling |
| DAX | Calculated measures, KPIs, dynamic metrics |
| Power Query (M) | Data transformation and loading |
| Excel / CSV | Source data |

---

## How to use this repo

1. Download `Online_Sales_Dashboard.pbix`
2. Open in **Power BI Desktop** (free download from Microsoft)
3. Explore the dashboard — use slicers to filter by date, category, or region
4. Click any visual to cross-filter the entire report

---

## Skills demonstrated

`Power BI` `DAX` `Data Modelling` `ETL` `Data Storytelling` `KPI Design` `Business Intelligence` `Interactive Dashboards` `SQL` `Data Visualisation`

---

*Independent project — part of Data Analytics portfolio (2024)*
