# ☕ Coffee Sales Performance Dashboard (Excel)

![Excel](https://img.shields.io/badge/Excel-272D78?style=flat-square&logo=microsoftexcel&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Pivot_Tables-3386C7?style=flat-square)
![Dashboard](https://img.shields.io/badge/Interactive_Dashboard-2EC4B6?style=flat-square)

**9,971 transactions, $46,374 in revenue and $16,231 in profit across 5 US cities from 2021 to 2023. Sales were flat year on year, Chicago led with 24% of revenue, and Seattle trailed at 12%.**

An interactive Excel dashboard that turns raw coffee shop transactions into a view of revenue, profit, product mix, city performance and time-based trends.

---

## 📌 Business Questions

1. How are revenue and profit trending over the years and months?
2. Which product categories sell the most?
3. Which cities perform best and worst?
4. Which days of the week are busiest?
5. Where should the business focus to grow?

---

## 📈 Dashboard Preview

### Sales Dashboard
![Coffee Sales Dashboard](dashboard_overview.png)

### Pivot Table Analysis
![Pivot Analysis](pivot_analysis1.png)
![Pivot Analysis](pivot_analysis2.png)

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Transactions | 9,971 |
| Period | January 2021 to December 2023 |
| Cities | Austin, Chicago, Los Angeles, New York, Seattle |
| Product categories | 7 |
| Fields | Transaction ID, date, city, branch, shop, product, category, unit price, quantity, revenue, profit |

---

## 🧠 Approach

1. **Data preparation:** cleaned the raw transaction table and added Year, Month and Weekday fields.
2. **Pivot analysis:** built pivot tables for revenue, profit, quantity and transactions by year, month, weekday, city and category.
3. **Dashboard:** combined pivot charts and slicers into a single interactive view.

---

## 📊 Key Findings

### Headline KPIs

| Metric | Result |
|:--|--:|
| Revenue | **$46,374** |
| Profit | **$16,231** (35% margin) |
| Units sold | 14,117 |
| Average revenue per transaction | $4.65 |

### Revenue by year

| Year | Revenue |
|:--|--:|
| 2021 | $15,253 |
| 2022 | $15,747 |
| 2023 | $15,375 |

### Revenue by city

| City | Share of revenue |
|:--|--:|
| Chicago | **24.2%** |
| Los Angeles | 23.3% |
| New York | 22.5% |
| Austin | 18.0% |
| Seattle | **12.0%** |

### Other patterns

- **Sales are flat:** revenue moved by less than 3.5% between years, so there is no growth trend to build on.
- **January is the strongest month** ($4,544 across the three years) and **February the weakest** ($3,477).
- **Friday is the busiest day** with 1,498 transactions, and Monday the quietest with 1,390.
- **The product mix is evenly spread:** Desserts lead with 15.5% of revenue and Cold Drinks are lowest at 13.6%.

---

## 💡 Recommendations

1. **Investigate Seattle.** It earns half the revenue of Chicago, so check location, footfall and local competition.
2. **Use January momentum and lift February** with promotions or loyalty offers in the slowest month.
3. **Staff for Fridays** and test Monday offers to smooth demand across the week.
4. **Grow average order value.** At $4.65 per transaction, bundles such as coffee with a dessert are the clearest growth lever while volumes are flat.

---

## ⚠️ Data Notes

This is a practice dataset, and a few quirks are worth knowing:

- Product IDs do not map to a single category. For example, TEA001 appears under Snacks and Desserts.
- Some branch names (Capitol Hill, Central Park) appear under two different cities.
- Profit is a flat 35% of revenue on every line, so profit analysis mirrors revenue.

---

## 📂 Files

| File | Description |
|:--|:--|
| `Coffee_Sales_Dashboard.xlsx` | Data, pivot tables and interactive dashboard |
| `dashboard_overview.png` | Dashboard screenshot |
| `pivot_analysis1.png`, `pivot_analysis2.png` | Pivot table screenshots |
| `dataset_preview.png` | Sample of the raw data |

---

## 🛠️ Tools

- **Microsoft Excel:** pivot tables, pivot charts, calculated fields, slicers and dashboard design

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
