# 📊 Power BI Sales Analysis Dashboard

## 📌 Project Overview

The **Power BI Sales Analysis Dashboard** is a data analytics project developed using Microsoft Power BI. It helps businesses analyze sales performance, understand product trends, compare city-wise sales, and monitor important business KPIs.

## 🎯 Project Objectives

- Analyze total sales and order performance.
- Compare sales across different cities.
- Identify top-performing products.
- Analyze salesperson performance.
- Explore customer and order information.
- Present business insights through interactive visualizations.

## 🛠️ Technologies Used

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX

## 📂 Dataset Information

The project uses an Excel dataset containing 20 sales records.

| Column | Description |
|---|---|
| OrderID | Unique order identification |
| OrderDate | Date of order |
| CustomerName | Customer name |
| City | Customer city |
| Product | Product name |
| Quantity | Number of units sold |
| UnitPrice | Price per unit |
| Salesperson | Name of salesperson |

## 📈 Dashboard Features

1. **KPI Cards** – Display total sales, total orders, total quantity, and total customers.
2. **Slicers** – Filter sales information interactively.
3. **Charts** – Visualize city-wise, product-wise, and monthly sales.
4. **Table** – Display detailed order information.
5. **Matrix** – Compare sales across cities and products.
6. **Filters** – Filter report visuals and pages.
7. **Drill Down** – Explore data from summary to detail.
8. **Drill Through** – Open detailed information on another report page.
9. **Conditional Formatting** – Highlight sales values using colours.
10. **Bookmarks and Buttons** – Navigate between saved report views.

## 🧮 DAX Measures

### Total Sales
```dax
Total Sales =
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitPrice]
)
```

### Total Orders
```dax
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

### Total Quantity
```dax
Total Quantity =
SUM(Sales[Quantity])
```

### Total Customers
```dax
Total Customers =
DISTINCTCOUNT(Sales[CustomerName])
```

## 💡 Business Insights

The dashboard can help management:

- Identify cities generating higher sales.
- Compare product sales performance.
- Monitor monthly sales trends.
- Evaluate salesperson performance.
- Understand customer and order activity.

## 📁 Project Files

```text
power-bi-sales-analysis-dashboard/
│
├── Dataset/
│   └── power_bi_sales_practice.xlsx
│
├── Dashboard/
│   └── Sales_Analysis_Dashboard.pbix
│
├── Screenshots/
│   └── dashboard.png
│
└── README.md
```

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Open the `.pbix` file using Power BI Desktop.
3. Explore the dashboard visuals.
4. Use slicers and filters to analyze sales.
5. Explore detailed data using Drill Down and Drill Through.

## 👨‍💻 Author

Data Analyst Portfolio Project

## 📊 Power BI Sales Analysis Dashboard

Sales Analysis Dashboard using Power BI, Excel, Power Query and DAX.

🔗 [View Project on GitHub](https://github.com/taranagorana30/power-bi-sales-analysis-dashboard)

## 📝 Conclusion

This project demonstrates practical skills in data analysis, Power BI dashboard development, data visualization, Power Query, and DAX. It is designed as a beginner-level business intelligence project.
