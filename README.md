# 📊 Sales Dashboard — Power BI

A comprehensive, single-page **Sales Performance Dashboard** built in Power BI, designed to give stakeholders a 360° view of mobile sales operations — from revenue KPIs to customer behavior patterns.

---

## 🖼️ Dashboard Overview

This dashboard consolidates key sales metrics into a single, interactive report page. It is built for business users, sales managers, and analysts who need quick, data-driven insights without digging through raw data.

---

## ✨ Features

- **KPI Cards** — Instant snapshot of Total Sales, Total Quantity, Total Transactions, and Average Price
- **Geographic Map** — Sales distribution visualized by City
- **Line Chart** — Trend analysis of Total Quantity over time
- **Clustered Column Chart** — Sales breakdown by Mobile Model
- **Pie Chart** — Transaction share by Payment Method
- **Clustered Bar Chart** — Customer Ratings distribution
- **Area Chart** — Daily sales trend by Day Name
- **Summary Table** — Brand-level view of Total Sales and Total Quantity
- **Slicer** — Interactive filter for dynamic report exploration
- **Custom Images & Branding** — Polished layout with branded visuals

---

## 📐 Tech Stack

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Report building & visualization |
| **Power Query** | Data transformation & ETL |
| **DAX** | Calculated measures (Total Sales, Total Quantity, Total Transactions, Average Price) |
| **Built-in Map Visual** | Geographic analysis |

---

## 📁 File Structure

```
Sales_Dashboard.pbix       # Main Power BI report file
README.md                  # Project documentation
```

---

## 📊 Key Metrics & Visuals

### KPI Cards
| Metric | Description |
|--------|-------------|
| Total Sales | Sum of all revenue generated |
| Total Quantity | Total units sold |
| Total Transactions | Count of individual transactions |
| Average Price | Mean selling price per unit |

### Visual Breakdown

| Visual Type | Dimensions Used |
|-------------|----------------|
| Map | City → Total Sales |
| Column Chart | Mobile Model → Total Sales |
| Pie Chart | Payment Method → Total Transactions |
| Bar Chart | Customer Ratings |
| Area Chart | Day Name → Total Sales |
| Line Chart | Total Quantity (trend) |
| Table | Brand → Total Sales, Total Quantity |

---

## 🚀 How to Use

1. **Clone or download** this repository
2. Open `Sales_Dashboard.pbix` in **Power BI Desktop** (version 2024 or later recommended)
3. If prompted, update the **data source path** to point to your local data file
4. Refresh the data and explore the report
5. Use the **slicer** on the dashboard to filter views dynamically

---

## 🔄 Data Refresh

- The report uses a local data model embedded within the `.pbix` file
- To connect to live/updated data: go to **Home → Transform Data → Data Source Settings** and update accordingly
- For scheduled refresh, publish to **Power BI Service** and configure a gateway if needed

---

## 💡 Insights This Dashboard Answers

- Which **cities** generate the most sales?
- Which **mobile models** are top sellers?
- What **payment methods** do customers prefer?
- How do sales fluctuate **day by day**?
- Which **brands** lead in quantity and revenue?
- What is the **customer satisfaction** distribution?

---

## 🛠️ DAX Measures Used

```dax
Total Sales = SUM(Sales[Sales Amount])

Total Quantity = SUM(Sales[Quantity])

Total Transactions = COUNTROWS(Sales)

Average Price = AVERAGE(Sales[Price])
```

> *Note: Measure names are based on the fields identified in the report. Adjust as per your actual data model.*

---

## 📌 Author

**Mohd Aftab Khan**
- 🔗 [LinkedIn](https://linkedin.com/in/mohd-aftab-khan-8509b5158)
- 💻 [GitHub](https://github.com/ALMANSHIDAFTAB)

---

## 📄 License

This project is for portfolio and educational purposes. Feel free to fork and adapt with credit.
