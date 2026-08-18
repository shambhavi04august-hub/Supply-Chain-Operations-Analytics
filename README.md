### 📌 Repository Name

`Supply-Chain-Operations-Analytics`

### 📝 Repository Description

`Comprehensive supply chain analytics project using Excel, SQL, and Power BI to analyze 57K+ orders, delivery performance, supplier efficiency, warehouse operations, inventory risk, and shipping costs.`

### 📖 Complete `README.md`

````markdown
# 📊 Supply Chain Operations Analytics

## 📌 Repository Name

**`Supply-Chain-Operations-Analytics`**

## 📝 Repository Description

**Comprehensive supply chain analytics project using Excel, SQL, and Power BI to analyze 57K+ orders, delivery performance, supplier efficiency, warehouse operations, inventory risk, and shipping costs.**

---

# 🚀 Project Overview

This project is a **Comprehensive Supply Chain Operations Analytics** project focused on analyzing logistics and supply chain operations using **Microsoft Excel, MySQL, and Microsoft Power BI**.

The project analyzes a large supply chain logistics dataset containing **57,000+ orders, 3 million units, multiple warehouses and suppliers, and 5 product categories**.

The analysis focuses on:

- 📦 Order tracking
- 🚚 Delivery performance
- 🏭 Supplier analysis
- 🏢 Warehouse efficiency
- 📊 Inventory management
- 💰 Shipping cost optimization
- 📈 Operational performance
- ⚠️ Inventory and stockout risk

---

# 🎯 Project Objectives

The main objectives of this project are to:

- Analyze order volume and demand trends
- Evaluate delivery performance across warehouses
- Compare supplier performance
- Identify efficient shipping modes
- Analyze warehouse efficiency
- Identify inventory and stockout risks
- Analyze shipping costs
- Evaluate product category performance
- Build interactive Power BI dashboards
- Perform SQL-based operational analysis
- Generate business recommendations from supply chain data

---

# 🛠️ Tools & Technologies

## Microsoft Excel

Used for:

- Data cleaning
- Data formatting
- PivotTables
- Conditional formatting
- Statistical functions
- Charts
- Preliminary analysis
- Dashboard development

## MySQL

Used for:

- Database management
- Query execution
- Order trend analysis
- Delivery performance analysis
- Supplier analysis
- Warehouse analysis
- Inventory risk analysis
- Shipping cost analysis

## Microsoft Power BI

Used for:

- Interactive dashboards
- KPI tracking
- Data visualization
- Trend analysis
- Comparative analysis
- Supply chain performance monitoring

---

# 📊 Dataset Overview

The project uses a **Supply Chain Logistics Operations Dataset** containing information related to:

- Orders
- Suppliers
- Warehouses
- Shipping
- Inventory
- Deliveries
- Costs
- Products

### Dataset Size

| Metric | Value |
|---|---:|
| 📦 Orders | 57,000+ |
| 📊 Quantity | 3 Million Units |
| 🏭 Warehouses | Multiple |
| 🤝 Suppliers | Multiple |
| 🛍️ Product Categories | 5 |

---

# 🔑 Key Features

The dataset contains different types of information:

- 🔢 Numeric Data
- 🏷️ Categorical Data
- 📅 Date Fields
- 💰 Cost Metrics
- 📦 Inventory Variables

---

# 🧹 Data Preparation

The raw supply chain logistics dataset was prepared before analysis.

### Data Preparation Process

1. Collected the raw supply chain logistics dataset.
2. Organized columns related to orders, suppliers, warehouses, inventory, and costs.
3. Performed data cleaning to remove errors and duplicates.
4. Converted date fields into standardized formats.
5. Created calculated fields such as delivery lead time and cost per unit.
6. Standardized category, supplier, and warehouse names.
7. Validated numeric fields such as quantity, stock level, and cost.
8. Structured the data into a tabular format.
9. Imported the cleaned dataset into SQL.
10. Connected the final dataset to Power BI.
11. Built PivotTables and charts in Excel.
12. Prepared the final dataset for business intelligence and decision-making.

---

# 🧽 Data Cleaning

The following data-cleaning activities were performed:

- Imported raw data into Excel / SQL.
- Checked dataset structure and data types.
- Removed duplicate records using `order_id`.
- Identified and handled missing/null values.
- Corrected negative values in the total cost column.
- Standardized `order_date`, `ship_date`, and `delivery_date`.
- Fixed inconsistent supplier, warehouse, and category names.
- Removed extra spaces and formatting errors.
- Validated quantity, stock level, and cost fields.
- Checked logical date relationships.
- Renamed columns for readability.
- Exported the final cleaned dataset for Excel, SQL, and Power BI analysis.

---

# ❓ Key Business Questions

## SQL Analysis

The SQL analysis addresses:

- Is order volume increasing or fluctuating over time?
- How long does it take to deliver orders across warehouses?
- Which shipping mode is the most cost-effective?
- Which suppliers are slower or inefficient?
- Which products are at risk of stockout?
- Which warehouse handles operations most efficiently?

## Power BI Dashboard Analysis

The dashboard focuses on:

- What is the overall operational performance?
- Where are delivery delays occurring?
- Where is the business overspending?
- Are we overstocking or understocking inventory?
- Which suppliers should be optimized or replaced?

## Excel Analysis

Excel analysis focuses on:

- Where is time being spent in the order-to-delivery process?
- Which orders are expensive to fulfill?
- Which items need urgent replenishment?
- Which product categories drive the most operations and cost?

---

# 💻 SQL Analysis

## 1. Order Volume Trend

```sql
SELECT 
    DATE_FORMAT(order_date, '%Y-%m') AS order_month,
    COUNT(order_id) AS total_orders,
    SUM(quantity) AS total_quantity
FROM operations_supply_chain_logistics
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
ORDER BY order_month;
````

### Insight

Shows monthly demand trends and helps identify:

* Seasonality
* Growth patterns
* Order-volume fluctuations

---

## 2. Delivery Lead Time

```sql
SELECT 
    warehouse,
    ROUND(
        AVG(DATEDIFF(delivery_date, order_date)),
        2
    ) AS avg_delivery_time_days
FROM operations_supply_chain_logistics
GROUP BY warehouse
ORDER BY avg_delivery_time_days DESC;
```

### Insight

A higher delivery time indicates a slower warehouse and can help identify logistics inefficiencies.

---

## 3. Shipping Mode Cost Efficiency

```sql
SELECT 
    shipping_mode,
    ROUND(
        SUM(shipping_cost) / SUM(quantity),
        2
    ) AS cost_per_unit
FROM operations_supply_chain_logistics
GROUP BY shipping_mode
ORDER BY cost_per_unit ASC;
```

### Insight

A lower cost per unit indicates a more cost-efficient shipping mode.

This analysis supports shipping cost optimization.

---

## 4. Supplier Performance

```sql
SELECT 
    supplier,
    ROUND(
        AVG(DATEDIFF(delivery_date, order_date)),
        2
    ) AS avg_delivery_time_days
FROM operations_supply_chain_logistics
GROUP BY supplier
ORDER BY avg_delivery_time_days DESC;
```

### Insight

Higher delivery time can indicate weaker supplier performance and may support supplier evaluation and negotiation.

---

## 5. Inventory Risk Analysis

```sql
SELECT 
    order_id,
    product_name,
    warehouse,
    stock_level,
    reorder_point
FROM operations_supply_chain_logistics
WHERE stock_level < reorder_point
ORDER BY stock_level ASC;
```

### Insight

Identifies products where stock levels are below reorder points and therefore highlights potential stockout risk.

---

## 6. Warehouse Performance

```sql
SELECT 
    warehouse,
    COUNT(order_id) AS total_orders,
    ROUND(
        AVG(DATEDIFF(delivery_date, order_date)),
        2
    ) AS avg_delivery_time_days,
    SUM(shipping_cost) AS total_cost
FROM operations_supply_chain_logistics
GROUP BY warehouse
ORDER BY total_orders DESC;
```

### Insight

Combines:

* Order volume
* Delivery efficiency
* Cost

A strong-performing warehouse should demonstrate high order handling capacity, competitive delivery time, and controlled costs.

---

# 📊 Excel Analysis

## Core Techniques

* PivotTables
* Conditional Formatting
* Charts
* Dashboards
* Statistical Functions
* Data Cleaning

## Areas Analyzed

* Warehouse performance
* Product category performance
* Cost analysis
* Stock distribution

Excel was used for preliminary analysis and visualization before the final Power BI reporting stage.

---

# 📈 Power BI Analysis

Power BI was used to create interactive visualizations and monitor supply chain KPIs.

## Dashboard Focus Areas

* 📦 Order volume
* 🚚 Delivery performance
* 🏭 Warehouse performance
* 🤝 Supplier performance
* 💰 Shipping costs
* 📊 Product categories
* 📦 Inventory levels
* ⚠️ Reorder risk

---

# 📌 Key Findings

## Overall Performance Snapshot

| KPI                      |           Value |
| ------------------------ | --------------: |
| 💰 Total Cost            |      ₹7 Billion |
| 📦 Total Quantity        | 3 Million Units |
| 📋 Total Orders          |             57K |
| 🚚 Average Delivery Time |       7.92 Days |

The results indicate a **high-volume supply chain with moderate delivery timelines**.

---

# 🏢 Warehouse Performance

**WH-Ahmedabad** demonstrated strong performance, while **WH-Mumbai** showed strong order-handling capacity.

Key observations include:

* Competitive delivery time
* Stable supplier coordination
* Consistent operational contribution
* Strong order-handling capability

Warehouse performance should be evaluated using a combination of:

**Volume + Delivery Time + Cost**

---

# 🤝 Supplier Performance

Supplier delivery times are relatively close to one another, although some suppliers show slightly longer turnaround times.

### Recommendation

Suppliers with slower average delivery times should be reviewed for:

* Route efficiency
* Fulfillment consistency
* Delivery reliability
* Operational performance

---

# 🚚 Shipping Cost Analysis

Shipping costs are nearly balanced across the three major modes.

| Shipping Mode | Cost |  Share |
| ------------- | ---: | -----: |
| 🚚 Road       | ₹20M | 33.82% |
| 🚆 Rail       | ₹19M | 33.15% |
| ✈️ Air        | ₹19M | 33.03% |

### Key Insight

Road has the highest share of shipping costs, while the overall distribution indicates diversified logistics usage.

---

# 📦 Inventory & Reorder Risk

The analysis indicates that reorder points are generally below available stock levels, suggesting currently healthy inventory levels.

However, high-movement categories such as:

* 👕 Clothing
* 📱 Electronics

require closer monitoring.

---

# 🔍 Strategic Recommendations

Based on the analysis:

### 1. 💰 Cost Control

Prioritize cost control in:

* Clothing
* Furniture

### 2. 🚚 Optimize Road Transport

Review and optimize road transportation contracts because road transport carries the highest share of shipping costs.

### 3. 🏢 Warehouse Benchmarking

Benchmark warehouse practices using high-performing locations such as Mumbai.

### 4. 🤝 Supplier Scorecards

Develop supplier scorecards based on:

* Delivery consistency
* Lead time
* Reliability
* Fulfillment performance

### 5. 📦 Predictive Inventory Alerts

Introduce predictive alerts for fast-moving categories such as:

* Electronics
* Clothing

This can help prevent stockouts and improve replenishment planning.

---

# 🎯 Business Impact

The project demonstrates how supply chain analytics can support:

* Cost reduction
* Delivery optimization
* Supplier evaluation
* Warehouse performance improvement
* Inventory planning
* Shipping mode optimization
* Operational decision-making

---

# 🧠 Key Takeaways

The project demonstrates that:

* High-volume logistics operations require continuous performance monitoring.
* Delivery lead time is an important warehouse efficiency indicator.
* Shipping cost analysis can support transportation decisions.
* Supplier performance should be monitored using measurable KPIs.
* Inventory levels should be monitored against reorder points.
* Excel, SQL, and Power BI provide complementary capabilities for supply chain analytics.

---

# 🔮 Future Recommendations

Future improvements could include:

* Predictive demand forecasting
* Automated inventory alerts
* Supplier performance scorecards
* Real-time shipment tracking
* Route optimization
* Advanced Power BI dashboards
* Machine-learning-based stockout prediction
* Automated supply chain KPI reporting

---

# 🎓 Skills Demonstrated

## Supply Chain Skills

* Supply Chain Analytics
* Logistics Operations
* Inventory Management
* Warehouse Management
* Supplier Analysis
* Transportation Management
* Shipping Cost Optimization
* Delivery Performance Analysis

## Technical Skills

* Microsoft Excel
* Advanced Excel Analysis
* MySQL
* SQL Queries
* Power BI
* Data Cleaning
* Data Visualization
* KPI Development
* Dashboard Development

## Analytical Skills

* Trend Analysis
* Cost Analysis
* Performance Analysis
* Inventory Risk Analysis
* Supplier Benchmarking
* Business Intelligence
* Data-driven Decision Making

---

# 📂 Repository Structure

```text
Supply-Chain-Operations-Analytics/
│
├── README.md
│
├── Dataset/
│   └── operations_supply_chain_logistics.csv
│
├── Excel/
│   └── Supply_Chain_Analysis.xlsx
│
├── SQL/
│   └── Supply_Chain_Analysis.sql
│
└── PowerBI/
    └── Supply_Chain_Dashboard.pbix
```

---

# 👩‍💻 Project Team

### Team Members

* Nikhil Bhogal
* **Shambhavi Tripathi**
* Sahu Gaumit
* Shruti Sharma
* Divyarajsinh Sodha
* V Hemasri

The project presentation identifies the work as an **Operations Project / Comprehensive Data Analysis Overview**.

---

# 👩‍💻 Author

**Shambhavi Tripathi**

MBA – Logistics & Supply Chain Management
Parul University, Vadodara

---

# 📫 Contact

📧 **Email:** [shambhavi04august@gmail.com](mailto:shambhavi04august@gmail.com)

📞 **Phone:** +91 6393307393

📍 **Location:** Vadodara, Gujarat, India

---

# ⭐ Project

This project demonstrates the application of **Excel, SQL, and Power BI** to analyze real-world-style supply chain operations and convert large datasets into actionable business insights.

⭐ **If you find this project useful, consider starring the repository!**

````

**Recommended GitHub files:**

```text
Supply-Chain-Operations-Analytics/
├── README.md
├── Dataset/
├── Excel/
├── SQL/
└── PowerBI/
````

The presentation specifically identifies **Excel, Power BI, and MySQL** as the core platforms and covers order tracking, delivery performance, supplier analysis, warehouse efficiency, inventory management, and shipping-cost optimization. 
