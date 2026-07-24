# 🛒 E-Commerce Sales Dashboard

An interactive Excel dashboard analyzing e-commerce sales performance — orders, revenue, customer behavior, delivery times, and channel-wise trends — built for a fictional brand, **VIVA CALIF**.

![Dashboard Preview](assets/dashboard-preview.png)

## 📊 Overview

This dashboard consolidates raw sales data into a single interactive view, using PivotTables, PivotCharts, and slicers to let users filter and explore key metrics on the fly.

### Key Metrics Tracked
- **Orders:** 2,400
- **Quantity Sold:** 11,997 units
- **Total Revenue:** $649.0K
- **Average Rating:** 4.0 / 5
- **Average Days to Deliver:** 2.3

### Insights Covered
- 📈 **Sales trend** over a 13-week period
- 📱 **Channel performance** — how customers prefer to buy (App, Instagram, Partner App, Target.com, Website) broken down by order mode
- 🧢 **Top-selling products** by category (T-Shirts, Sneakers, Hoodies, etc.)
- 🚻 **Sales by gender**
- 🗺️ **Geographic sales distribution** across California counties
- ⭐ **Customer ratings** by month
- 🚚 **Delivery time distribution**

### Interactive Filters (Slicers)
- Order Mode (App, Partner App, Target.com, Website)
- Gender

## 🛠️ Tools & Techniques
- Microsoft Excel
- PivotTables & PivotCharts
- Slicers for interactive filtering
- Data visualization (line charts, bar charts, heat-map tables, geographic map chart)

## 📁 Repository Structure
```
ecommerce-sales-dashboard/
├── Sales_Dashboard.xlsx      # Full Excel workbook (Data, Pivots, Dashboard, KPIs)
├── assets/
│   └── dashboard-preview.png # Dashboard screenshot
└── README.md
```

The workbook contains the following sheets:
| Sheet | Purpose |
|---|---|
| `Data` | Raw transactional sales data |
| `Pivots` | Pivot table calculations powering the dashboard |
| `Sheet1`, `Sheet2`, `Sheet4`, `Sheet5` | Supporting calculations/staging |
| `Questions & KPIs` | Business questions and KPI definitions driving the analysis |
| `Dashboard` | Final interactive dashboard view |

## 🚀 How to Use
1. Download `Sales_Dashboard.xlsx`
2. Open in Microsoft Excel (2016+ recommended for full PivotChart/slicer support)
3. Go to the **Dashboard** sheet
4. Use the **Order Mode** and **Gender** slicers to filter the view interactively

## 📌 About
This project demonstrates end-to-end sales data analysis in Excel — from raw data to a polished, decision-ready dashboard.

---
*Feel free to fork this repo or reach out with feedback!*
