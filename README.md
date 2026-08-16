# SQL + Power BI — Sales Analytics Dashboard

A Power BI dashboard connected to a SQL database, built to track sales performance, customer behavior, and profitability. It goes beyond a static report — Power BI is connected live to SQL, so the visuals update as the underlying data changes.

## Why I built this

I wanted a project that covered the full analyst workflow — cleaning messy raw data, modeling relationships between real tables, and turning that into a dashboard a business user could actually act on. This project handles that end to end: SQL for cleaning and transformation, Power BI for modeling and visuals, DAX for the KPIs.

## What I did

- Cleaned and transformed raw sales data using SQL
- Connected Power BI directly to the SQL database for live, dynamic updates
- Modeled relationships between the Customers, Orders, and Products tables
- Built an interactive dashboard around the KPIs that matter most for sales performance

## Dashboard highlights

- **Sales by region** — the West region leads in total sales
- **Monthly sales trend** — steady growth with a mid-year peak
- **Top 10 customers** — identified with SQL window functions, ranked by revenue
- **Profit margin by category** — Electronics contributes the highest profit share

## Key insights

- The West region contributed 35% of total sales
- Repeat customers generated over 60% of revenue
- Profit margins improved 8% year-over-year

## Tools & skills used

- **SQL** — data extraction, cleaning, and transformation
- **Power BI** — interactive dashboard creation
- **DAX** — KPIs, measures, and calculated fields
- **Data modeling** — relationships between Customers, Orders, and Products
- **Business intelligence** — translating raw data into actionable insights

## Project structure


├── data/        # Raw and processed sales datasets
├── sql/         # SQL scripts for data cleaning & queries
├── powerbi/     # Power BI (.pbix) dashboard file
├── visuals/     # Screenshots and visuals
└── README.md    # Project documentation

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a9f04139-34cd-43bd-a228-c15232692812" />


Data Modeling – Relationships between key business tables

Business Intelligence (BI) – Translating data into actionable insights
