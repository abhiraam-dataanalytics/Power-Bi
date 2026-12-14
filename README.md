# Power-Bi

# 🛒 ShopNest: Sales & Delivery Performance Dashboard


An end-to-end **Power BI** analysis of ShopNest, an online retail store. The report covers sales performance, delivery delays, customer payment behaviour, product ratings, regional sales and revenue trends over time.

---

## 📌 Table of Contents
- [Project Overview]
- [Business Questions]
- [Tools & Skills]
- [Dashboard Insights]
- [Key Takeaways]
- [Recommendations]
- [How to Use This Project]
- [Repository Structure]
- [Author]

---

## 📖 Project Overview

ShopNest wants to understand what drives its sales and where its delivery process falls short. This project builds an interactive Power BI report that answers eight business questions, covering product performance, logistics, payments, customers and time trends.

**Report highlights**
- Top-performing product categories and states
- Delivery performance: early vs delayed orders, by category and by month
- A **drill-through page** for detailed late and on-time delivery analysis
- Customer payment preferences
- Quarterly seasonality and yearly revenue growth

---

## ❓ Business Questions

| # | Question |
|---|----------|
| 1 | What are the top 10 product categories by total sales? |
| 2 | How many delayed orders are there in each product category? |
| 3 | How do delayed orders compare with early orders each month? |
| 4 | Which payment methods do customers use most? |
| 5 | Which are the top 10 highest and bottom 10 lowest rated products? |
| 6 | Which states have the highest and lowest sales? |
| 7 | Are there quarterly seasonal patterns in sales? |
| 8 | What is the total revenue, and how does it change year over year? |



## 🛠 Tools & Skills

- **Power BI Desktop**: report building and visualisation
- **Power Query**: data cleaning and transformation
- **DAX**: calculated measures and columns
- **Data modelling**: relationships between tables
- **Drill-through**: detailed delivery analysis
- **Visualisation**: bar, column, line, map and donut charts

---

## 📊 Dashboard Insights

### 1. Top 10 Product Categories by Sales
[Top 10 categories]<img width="911" height="503" alt="image" src="https://github.com/user-attachments/assets/3c940de2-f9ac-45e4-ac94-0aa7d5259153" />




Health & Beauty has the highest sales, followed by Watches & Gifts and Bed Bath Table. These categories are the main contributors to the store's sales.

---

### 2. Delayed Orders by Product Category
[Delayed orders by category]<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/398e97cf-fc3e-426d-93df-7595fd504e56" />


Bed Bath Table has the highest number of delayed orders, while Party Supplies has the lowest. This shows which categories have the most delivery problems.

---

### 3. Early vs Delayed Orders by Month (with Drill-through)
![Early vs delayed monthly]<img width="940" height="530" alt="image" src="https://github.com/user-attachments/assets/df0fecdf-f406-4de1-8ddb-d3b84ae7b37e" />


- Most orders were delivered **before** the estimated date.
- **88,649** orders arrived early and **7,827** were delayed.
- **March 2018** had the most delays, with **1,496** delayed orders.
- The drill-through page lets you open the details of individual orders.

---

### 4. Payment Methods
![Payment methods]<img width="761" height="442" alt="image" src="https://github.com/user-attachments/assets/2167979c-22d1-4bad-8068-18498380d4de" />


- **Credit card** is the most used method, with **76,505** orders.
- **Boleto** is second, with **19,784** orders.
- **Debit card** was used for **1,528** orders.
- Customers clearly prefer paying by credit card.

---

### 5. Top 10 & Bottom 10 Rated Products
![Product ratings]

**[EDIT]** Write 2 to 3 lines on which products are rated highest and lowest.

---

### 6. Sales by State
![Sales by state]<img width="940" height="625" alt="image" src="https://github.com/user-attachments/assets/0805a091-2049-47c6-b725-9b2731801b71" />


- **São Paulo (SP)** generates the highest sales by a large margin.
- **Rio de Janeiro (RJ)** and **Minas Gerais (MG)** follow.
- **Roraima (RR)** has the lowest sales.
- The business has a much stronger customer base in some states than in others.

---

### 7. Quarterly Sales Trend
![Quarterly sales trend]<img width="940" height="460" alt="image" src="https://github.com/user-attachments/assets/d12372fc-d367-42f2-aa24-b6e2a999402d" />


- Sales were very low in 2016, at only ₹49,785.92.
- Sales rose significantly in 2017 and kept growing in 2018.
- The peak was **Q2 2018**, at **₹2,858,289.74**.
- **Q1 2018** was second, at **₹2,777,422.51**.

---

### 8. Yearly Revenue
![Yearly revenue]<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/816c810a-d45f-48c2-9656-848c732698c7" />


| Year | Revenue |
|------|---------|
| 2016 | ₹49,785.92 |
| 2017 | ₹6,155,806.98 |
| 2018 | ₹7,386,050.80 |

Revenue grew strongly each year, from a very low base in 2016.

---

## 🔑 Key Takeaways

- **Sales are concentrated** in a few categories (Health & Beauty, Watches & Gifts, Bed Bath Table) and one state (São Paulo).
- **Bed Bath Table** is a top seller but also has the most delayed orders, so demand is putting pressure on delivery.
- **About 92% of orders arrive early** (88,649 of 96,476), but delays peaked sharply in **March 2018**.
- **Credit card** dominates payments, followed by boleto.
- **Revenue has grown every year**, with the highest quarterly sales in Q2 2018.

---

## 💡 Recommendations

1. Review logistics for **Bed Bath Table**, which combines high sales with high delays.
2. Investigate what caused the **March 2018** delay spike and plan capacity for similar peaks.
3. Focus marketing on **low-sales states** to reduce dependence on São Paulo.
4. Keep credit card and boleto checkout smooth, since they cover most orders.

---
