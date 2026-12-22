# Retail Superstore Sales Analysis (Power BI)

An interactive Power BI report analysing sales and profit for a retail superstore across regions, cities, brands, stores and time, covering 2022 to 2025.

## Objective
- Which regions, cities and brands drive sales and profit?
- How do sales change across years, quarters and months?
- Which products sell the most?

## Dataset
5,000 orders, 500 customers, 200 products and 5 categories (Grocery, Beauty, Electronics, Clothing, Home), dated January 2022 to December 2025.

## Data preparation and model
The source Excel sheet was split in **Power Query** into a star schema: a `Fact Sales` table with `Dim Customer`, `Dim Product`, `Dim Store` and `Dim Calendar`.

![Data model](images/data_model.png)

## Dashboards

### 1. Overview
![Overview dashboard](images/overview.png)

- KPI cards: customers, orders, products, sales and profit
- Sales by region and profit by city
- Brand A sales by store and brand share of sales
- Order value tiers
- Slicers: year, category, brand, city and store

### 2. Time Series
![Time Series dashboard](images/time_series.png)

- Current year vs previous year sales
- Quarter-to-date sales compared with the previous quarter
- Year-to-date profit by month and region
- Top 10 products by sales
- KPI cards and slicers

## DAX concepts used
The report also has practice pages demonstrating:

| Concept | Functions |
|---|---|
| Aggregators and iterators | `SUM`, `AVERAGE`, `SUMX`, `AVERAGEX`, `MAXX`, `MINX` |
| Context transition and filtering | `CALCULATE` |
| Filter manipulation | `ALL`, `ALLEXCEPT`, `REMOVEFILTERS`, `DIVIDE` |
| Time intelligence | `TOTALYTD`, `TOTALQTD`, `TOTALMTD`, `DATESYTD`, `PREVIOUSYEAR`, `PREVIOUSQUARTER`, `PREVIOUSMONTH` |
| Calculated columns | `IF`, `SWITCH`, `AND` |

## Key insights
- Total sales were about **49.6 million**, with **11.2 million** profit (22.6% margin).
- The **South** region contributed about 41% of sales; it includes two of the five cities (Bangalore and Chennai).
- **Brand D** was the top brand, at about 26% of sales.
- Yearly sales stayed stable, between 12.3 and 12.6 million.

*Note: sales and profit include orders flagged as returns (999 of 5,000).*

## How to open
1. Download `Retail_store.pbix`.
2. Open it in Power BI Desktop.

## Author
**Gowri M Ranjit** · [GitHub](https://github.com/gowriranjit)
