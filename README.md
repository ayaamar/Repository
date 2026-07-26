# 🛒 E-Commerce Data Analytics Dashboard

An end-to-end data analytics project analyzing e-commerce sales performance, customer geographic distribution, and order fulfillment metrics. Built with **PostgreSQL** for database management and **Power BI Desktop** for interactive visualization and business intelligence modeling.

---

## 📌 Project Overview

This project simulates a real-world e-commerce analytics environment. By connecting Power BI directly to a PostgreSQL relational database (`ecommerce_analytics`), the goal is to track key performance indicators (KPIs), identify top-performing product categories, analyze revenue distribution across major cities, and filter performance dynamically by order status.

---

## 🛠 Tech Stack & Tools

* **Database Engine:** PostgreSQL
* **Data Modeling & Visualization:** Power BI Desktop
* **Query Language & Calculations:** SQL & DAX (Data Analysis Expressions)
* **Architecture:** Relational Schema (`public.customers` 🔗 `public.sales`)

---

## 🗄 Database Schema & Structure

### 1. `public.customers`
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `customer_id` | Primary Key | Unique customer identification number |
| `name` | Text | Full customer name |
| `city` | Text | Customer location / city |

### 2. `public.sales`
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `order_id` | Primary Key | Unique transaction/order identifier |
| `customer_id` | Foreign Key | Link to `public.customers` |
| `order_date` | Date | Date of purchase |
| `product_category` | Text | Classification of items sold |
| `quantity` | Integer | Units purchased |
| `price_per_unit` | Decimal | Unit price of item |
| `status` | Text | Order status (*e.g., Delivered, Shipped, Pending, Cancelled*) |

---

## 📐 Key DAX Measures & Calculations

```dax
Total Sales = SUMX(
    'public sales', 
    'public sales'[quantity] * 'public sales'[price_per_unit]
)
