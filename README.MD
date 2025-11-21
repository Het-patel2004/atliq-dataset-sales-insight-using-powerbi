**AtliQ Sales Insights Dashboard using Power BI**

---

### **Brief One Line Summary**

A data-driven Sales Performance Dashboard that enables business stakeholders to analyze revenue, profitability, and market contribution trends across multiple regions and products.

---

### **Overview**

This project focuses on analyzing AtliQ’s sales data to uncover business insights related to revenue, profit margins, customer performance, and market contribution. Power BI is used to build interactive dashboards that help management monitor KPIs and make informed decisions.

The dashboards provide:

* Revenue trends over time
* Sales quantity analysis
* Top performing customers & products
* Profit margin insights
* Market contribution performance

---

### **Problem Statement**

AtliQ faced challenges in understanding sales trends, profitability, and customer/product performance due to the lack of a centralized and interactive reporting system. Management required visually rich dashboards that provide actionable insights quickly.

---

### **Dataset**

The dataset used is a MySQL database containing sales transactional data.

**Tables (inferred from dashboard visuals):**

| Table Name         | Description                                                      |
| ------------------ | ---------------------------------------------------------------- |
| sales_transactions | Core sales transactions including quantity, revenue & timestamps |
| sales_customers    | Customer details & store type                                    |
| sales_products     | Product information                                              |
| sales_markets      | Market / Region information                                      |
| sales_date         | Date dimension table                                             |
| BaseMeasures       | Calculated fields like revenue, profit margin %                  |

**Important fields:**

* `revenue`
* `sales_qty`
* `profit_margin %`
* `market`
* `customer_name`
* `product_name`
* `date (year/month)`

---

### **Tools and Technologies**

| Tool / Technology        | Purpose                                    |
| ------------------------ | ------------------------------------------ |
| **Power BI**             | Dashboard development & data visualization |
| **MySQL**                | Database & sales data storage              |
| **MySQL ODBC Connector** | Bridge connection between MySQL & Power BI |
| **Power Query**          | Data transformation & modeling             |

---

### **Methods**

✔ Import data from MySQL using ODBC
✔ Data cleaning and transformation in Power Query
✔ Created relationships between dimension & fact tables
✔ Created DAX measures for:

* Revenue
* Revenue Contribution %
* Profit Margin %
* Profit Margin Contribution %
  ✔ Designed 3 interactive dashboards:
  1️⃣ Key Insights Dashboard
  2️⃣ Profit Analysis Dashboard
  3️⃣ Performance Insights Dashboard

✔ Added slicers for year selection and drill-down capabilities

---

### **Key Insights**

📍 Total Revenue: ₹985M
📍 Total Sales Quantity: 2M
📍 Total Profit Margin: ₹24.7M (approx.)
📌 Delhi NCR holds the highest revenue contribution (~52.8%)
📌 Top customer: Electricalsara Stores
📌 Profit margins declined in 2020 due to market performance
📉 Some markets show negative contribution (e.g., Bengaluru in Profit Analysis)

---

### **Dashboard / Model / Output**

The project contains **3 dashboard pages**:

| Page                     | Focus Area                                                               |
| ------------------------ | ------------------------------------------------------------------------ |
| **Key Insights**         | Overall revenue, sales quantity, trending analysis                       |
| **Profit Analysis**      | Profit margin percentage and contributions by market and customers       |
| **Performance Insights** | Market-wise performance with YOY comparison and customer product details |

---

### **How to Run this Project**

1. Install **MySQL Server**
2. Import the provided SQL file into MySQL Workbench
3. Install **MySQL ODBC Connector 8.x**
4. Configure DSN (Data Source Name):

   * Go to **ODBC Data Sources**
   * Add MySQL ODBC DSN
5. Open the **Power BI (.pbix) file**
6. Go to **Home → Transform Data → Data Source Settings**
7. Configure connection credentials
8. Refresh the dashboard

---

### **Results & Conclusion**

The dashboard successfully:
✔ Identifies most profitable customers & products
✔ Highlights poorly performing regions
✔ Improves clarity in revenue & profit trends
✔ Helps business leaders take better sales decisions

---

### **Future Work**

🔹 Forecasting Revenue and Profit using ML
🔹 Adding Salesperson performance analysis
🔹 Real-time database auto refresh
🔹 Inventory & supply chain metrics

---

### **Author & Contact**

**Your Name**
📧 Email: hetp9374@gmail.com

---

