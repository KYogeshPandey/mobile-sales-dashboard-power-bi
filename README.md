# 📱 Mobile Sales Dashboard – Power BI

An interactive **Power BI dashboard** built to analyze mobile sales performance across brands, models, cities, time periods, payment methods, and customer ratings. The project converts raw transactional sales data into a clear and interactive business intelligence report for monitoring KPIs and identifying sales trends.

## 📊 Dashboard Preview

![Mobile Sales Dashboard](screenshots/dashboard.png)

## 🎯 Project Objective

The objective of this project is to build an interactive sales analytics dashboard that helps answer key business questions such as:

- What is the overall sales performance?
- Which brands and mobile models generate the highest revenue?
- Which cities contribute the most to sales?
- How does sales performance change across months and weekdays?
- Which payment methods are most commonly used?
- How are customer ratings distributed?
- How can business users dynamically analyze sales by brand, model, city, month, day, and year?

## 📌 Dataset Overview

The source dataset is stored in Microsoft Excel and contains **3,835 transaction records** with **14 original fields**.

| Metric | Value |
|---|---:|
| Transactions | 3,835 |
| Total Units Sold | 19,150 |
| Total Sales | ₹769.20M |
| Average Price per Unit | ₹40,114 |
| Brands | 5 |
| Mobile Models | 15 |
| Cities in Transaction Data | 19 |
| Date Range | 09 Oct 2021 – 08 Oct 2024 |

### Main Dataset Fields

- Transaction ID
- Day
- Month
- Year
- Day Name
- Brand
- Units Sold
- Price Per Unit
- Customer Name
- Customer Age
- City
- Payment Method
- Customer Ratings
- Mobile Model

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and visualization
- **DAX** – KPI measures and calculated fields
- **Microsoft Excel** – Source dataset
- **Data Modeling** – Structuring fields and calculations for analysis
- **Data Visualization** – Charts, maps, cards, slicers, tables, and KPI reporting

## 🔧 Work Performed

- Imported the mobile sales dataset from Excel into Power BI.
- Reviewed and prepared the transactional dataset for analysis.
- Created a proper **Date field** using Day, Month, and Year.
- Derived consistent weekday information for day-wise sales analysis.
- Created DAX measures for **Total Sales, Total Quantity, Transactions, and Average Price**.
- Built KPI cards to provide a quick overview of business performance.
- Created month-wise quantity analysis to understand sales volume trends.
- Developed geographic sales analysis using an interactive map.
- Compared sales performance across different brands and mobile models.
- Analyzed customer payment preferences using transaction counts.
- Visualized customer rating distribution from 1-star to 5-star ratings.
- Added interactive slicers for **Mobile Model, Payment Method, Brand, City, Day Name, and Year**.
- Added month-level controls for quick filtering.
- Designed an interactive dashboard that allows users to analyze multiple business dimensions from a single report.

## 🧮 Core DAX Calculations

### Total Sales

```DAX
Total_sales =
SUMX(
    Mobile_salesdata,
    Mobile_salesdata[Units Sold] *
    Mobile_salesdata[Price Per Unit]
)
```

### Total Quantity

```DAX
Total Quantity =
SUM(Mobile_salesdata[Units Sold])
```

### Transactions

```DAX
Transactions =
DISTINCTCOUNT(Mobile_salesdata[Transaction ID])
```

### Average Price

```DAX
Average_price =
AVERAGE(Mobile_salesdata[Price Per Unit])
```

### Date

```DAX
Date =
DATE(
    Mobile_salesdata[Year],
    Mobile_salesdata[Month],
    Mobile_salesdata[Day]
)
```

### Day Name

```DAX
Day Name =
FORMAT(Mobile_salesdata[Date], "dddd")
```

## 📈 Dashboard Components

### KPI Cards

The dashboard highlights four important business metrics:

- **Total Sales:** ₹769M
- **Total Quantity:** 19K units
- **Transactions:** 4K
- **Average Price:** ₹40K

### 🗺️ Sales by City

An interactive geographic map compares sales across Indian cities and helps identify high-performing markets.

### 📅 Total Quantity by Month

A monthly trend chart analyzes unit sales across all 12 months and helps identify high- and low-volume periods.

### 💳 Transactions by Payment Method

A donut chart compares customer payment preferences across:

- UPI
- Debit Card
- Credit Card
- Cash

### 📱 Sales by Mobile Model

A horizontal bar chart identifies the highest-revenue mobile models.

### 🏷️ Brand Performance

A detailed table compares brands using:

- Total Quantity
- Units Sold
- Average Price
- Total Sales

### ⭐ Customer Ratings

A rating visualization shows the distribution of customer feedback between **1 and 5 stars**.

### 📆 Sales by Day Name

A weekday trend chart compares revenue generated on different days of the week.

## 🔍 Key Business Insights

### 1. Apple generated the highest brand revenue

**Apple** generated approximately **₹161.62M** in total sales with **3,932 units sold**, making it the highest-revenue brand in the dataset.

Samsung followed very closely with approximately **₹160.04M** in sales.

### 2. iPhone SE was the highest-revenue mobile model

The top three mobile models by sales were:

| Mobile Model | Total Sales |
|---|---:|
| iPhone SE | ₹59.57M |
| OnePlus Nord | ₹57.89M |
| Galaxy Note 20 | ₹56.01M |

### 3. Delhi was the strongest sales market

**Delhi** generated approximately **₹203.88M** in sales, making it the highest-performing city.

**Mumbai** ranked second with approximately **₹127.19M**.

### 4. UPI was the most-used payment method

UPI accounted for **1,011 transactions**, representing approximately **26.36%** of all transactions.

The overall payment distribution was relatively balanced across:

- UPI
- Debit Card
- Credit Card
- Cash

### 5. Customer ratings were strongly positive

**1,488 transactions (38.8%)** received a **5-star rating**.

Another **843 transactions (22.0%)** received a **4-star rating**.

Together, approximately **60.8% of transactions received either a 4-star or 5-star rating**.

### 6. July recorded the highest unit volume

**July recorded 1,700 units sold**, making it the highest-volume month.

**February recorded 1,451 units**, making it the lowest-volume month.

### 7. Saturday generated the highest weekday sales

Saturday generated approximately **₹114.62M** in sales, making it the strongest weekday by revenue.

Wednesday generated approximately **₹104.91M**, the lowest among the seven weekdays.

### 8. 2022 recorded the highest annual sales

| Year | Total Sales |
|---|---:|
| 2021* | ₹58.82M |
| 2022 | ₹261.99M |
| 2023 | ₹253.31M |
| 2024* | ₹195.09M |

\*2021 and 2024 represent partial years based on the available dataset date range.

## 🎛️ Interactive Filters

Users can dynamically analyze the report using filters for:

- Month
- Mobile Model
- Payment Method
- Brand
- City
- Day Name
- Year

These filters allow users to perform multiple levels of analysis without requiring separate dashboard pages.

## 📂 Repository Structure

```text
mobile-sales-dashboard-power-bi/
│
├── Mobile_Sales Dashboard.pbix
├── README.md
│
├── data/
│   └── Day - 30 - Mobile Sales Data.xlsx
│
└── screenshots/
    └── dashboard.png
```

## 🚀 How to Use This Project

1. Clone or download the repository.
2. Install **Microsoft Power BI Desktop**.
3. Open:

```text
Mobile_Sales Dashboard.pbix
```

4. If Power BI asks for the dataset location, connect it to:

```text
data/Day - 30 - Mobile Sales Data.xlsx
```

5. Refresh the report.
6. Use the dashboard slicers to interact with the data.

## 💡 Skills Demonstrated

`Power BI` • `DAX` • `Data Analysis` • `Data Visualization` • `Data Modeling` • `KPI Reporting` • `Business Intelligence` • `Microsoft Excel` • `Interactive Dashboards` • `Sales Analysis`

## 📎 Project Highlights

- Built an end-to-end **Power BI Sales Analytics Dashboard**.
- Analyzed **₹769M+ in sales** across **3,835 transactions**.
- Analyzed **19,150 mobile units sold** across multiple years.
- Created reusable business KPI measures using **DAX**.
- Added multi-dimensional filtering for deeper analysis.
- Combined **geographic, time-series, product, payment, customer-rating, and brand analysis** in a single report.
- Converted raw transactional data into meaningful and actionable business insights.
- Designed the dashboard to support quick business performance monitoring and interactive exploration.

---

⭐ If you found this project useful, feel free to star the repository.