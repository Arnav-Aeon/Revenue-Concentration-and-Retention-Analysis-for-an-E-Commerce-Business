# Revenue Concentration and Retention Analysis for an E-Commerce Business

##  Project Overview
This project analyzes transaction-level e-commerce data to understand **where revenue comes from** and **what drives sustainable business growth**.  
The focus is on identifying the role of **repeat customers**, **product (SKU) concentration**, and **guest vs registered users** in overall revenue generation.

The analysis is framed from a **business decision-making perspective**, not just exploratory data analysis.

---

##  Business Question
> **Where does revenue come from, and what should the business focus on to grow sustainably?**

---

##  Dataset
- Transaction-level e-commerce dataset (~500k rows)
- Key fields include:
  - `InvoiceNo` – Order identifier
  - `StockCode` – Product SKU
  - `CustomerID`
  - `InvoiceDate`
  - `Quantity`
  - `UnitPrice`
  - `Country`

Returns and adjustments are represented through negative quantities and specific invoice patterns.

---

##  Key Analyses Performed

### 1. Customer Retention Analysis
- Identified first purchase timestamp per customer
- Classified orders as **first-time or repeat**
- Conducted **monthly repeat customer rate** analysis
- Found that repeat customers contribute the **majority of total revenue**

### 2. Revenue Concentration (Pareto Analysis)
- Calculated SKU-level revenue
- Performed Pareto analysis to identify **core products**
- Found that **~20% of SKUs generate ~80% of total revenue**

### 3. Product-Level Repeat Behavior
- Compared repeat order rates between:
  - Top 20% revenue-driving SKUs
  - Bottom 80% long-tail SKUs
- Observed similar repeat rates, but **top SKUs dominate repeat volume due to scale**

### 4. Guest vs Registered Users
- Analyzed revenue and behavior differences
- Found guest users contribute short-term revenue, while **long-term value is driven by identified customers**

---

##  Key Findings
- The business is **retention-driven**, with repeat customers accounting for ~85% of revenue.
- Monthly repeat customer rates increase over time and stabilize at a high level.
- Revenue is **highly concentrated**, following a strong Pareto pattern.
- Top SKUs are critical not because of much higher repeat rates, but because of their **volume and consistency**.
- Guest checkout supports revenue, but conversion to registered users is key for long-term growth.

---

##  Business Recommendations
- Prioritize **customer retention** over pure acquisition.
- Protect and scale **core revenue-driving SKUs**.
- Rationalize or bundle low-impact long-tail products.
- Use post-purchase flows to **convert guest users into registered customers**.


