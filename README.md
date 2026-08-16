#SQL + PowerBI Sales Analytics Dashboard📊

I built this to pratice the full workflow of a sales analytics project not just making charts, but actually cleaning the data first and connecting power BI to a live SQL database instead of a static CSV.

#What this is 

A power BI dashboard that pulls straight from SQL, so it stays up to date as the underlying data changes. Covers sales by region, monthly trends, top customers, and a few core KPIs like profit margin and repeat purchase rate.

#Process

i started with raw sales data and cleaned it up in SQL handled duplicates, fixed formatting issues, that kind of thing. Then i modelded the relationships between the customers, orders, and products tables so everything joins properly.From there I connected Power BI directly to the database and built out the visuals and DAX measures on top of that.

Used SQL window functions to rank customers by revenue for the Top 10 list, which was probably the most useful thing I learned doing this — I hadn't used RANK/ROW_NUMBER for something like that before.

#What the dashboard shows

• Sales by region — West is out ahead of East, South, and Central
• Monthly trend — sales climb steadily with a bump around May through August
• Top 10 customers by revenue, ranked with SQL
• Repeat purchase rate sits at 62%
• Profit margin around 45%

#Tools

SQL for the data work, Power BI for the dashboard, DAX for the measures.

#Structure

├── data/        # raw and cleaned sales data
├── sql/         # cleaning + analysis scripts
├── powerbi/     # the .pbix file
├── visuals/     # screenshots
└── README.md

#Running it
Clone the repository, run the SQL scripts against your own database to rebuild the cleaned tables, then open the .pbix in Power BI Desktop and point it at your connection.

Still cleaning up a few things on the dashboard side (a couple of the KPI cards need fixing), but the SQL and modeling parts are solid. Open to feedback if you spot anything off.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a9f04139-34cd-43bd-a228-c15232692812" />

#Data Modeling – Relationships between key business tables

#Business Intelligence (BI) – Translating data into actionable insights
