<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=200&section=header&text=Sales%20%26%20Customer%20Intelligence&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Interactive%20Business%20Intelligence%20Dashboard%20%7C%20Microsoft%20Power%20BI&descSize=16&descAlignY=60" alt="Sales & Customer Intelligence Dashboard" width="100%"/>

### Transforming raw sales data into clear, actionable business insights

<br>

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-6C2BD9?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-9333EA?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-22C55E?style=for-the-badge)

<br>

[![Watch Demo](https://img.shields.io/badge/▶%20Watch%20Project%20Demo-6C2BD9?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1oJ_R6HLI4mc-ilw6pTxMsJYh8i7aehGD/view?usp=drive_link)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Dataset](#-dataset)
- [Report Architecture](#-report-architecture)
- [Dashboard Preview](#-dashboard-preview)
- [KPIs](#-key-performance-indicators)
- [Slicers & Visuals](#-interactive-slicers--visuals)
- [Data Preparation](#-data-preparation)
- [DAX Measures](#-dax-measures)
- [Design System](#-design-system)
- [Business Questions Answered](#-business-questions-answered)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Future Enhancements](#-future-enhancements)
- [Skills Demonstrated](#-skills-demonstrated)
- [Author](#-author)

---

## 📌 Overview

**Sales & Customer Intelligence Dashboard** is an interactive Business Intelligence report built with **Microsoft Power BI Desktop**. It turns sales and customer data into visual insights so users can quickly understand business performance and explore key metrics.

The report gives a complete view of:

- Overall sales performance and total profit
- Average discount and total quantity sold
- Product category performance
- Regional profitability
- Customer and order-level details

It uses a professional three-page layout with a dedicated Home Page for navigation:

| Page | Purpose |
| :--- | :--- |
| 🏠 **Home Page** | Landing page with navigation to the report sections |
| 📊 **Sales Dashboard** | KPIs, category analysis and regional profit |
| 📋 **Order Details** | Detailed order-level data exploration |

---

## 🎯 Objectives

- Analyze overall sales and profit performance
- Compare sales and profit across product categories
- Compare profit contribution across regions
- Monitor key business KPIs in one view
- Provide dynamic filtering with interactive slicers
- Enable order-level and customer-level exploration
- Deliver a polished, portfolio-ready multi-page report

---

## 🌟 Key Features

| Feature | Implementation |
| :--- | :--- |
| **Report Pages** | Home, Sales Dashboard, Order Details |
| **KPI Cards** | Total Sales, Total Profit, Average Discount, Total Quantity |
| **Filters** | Category and Region slicers |
| **Charts** | Profit by Region, Revenue by Category |
| **Data Table** | Detailed order information |
| **Navigation** | Interactive buttons between pages |
| **Theme** | Royal Purple on Deep Navy |

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Microsoft Power BI Desktop** | Report and dashboard development |
| **Power Query** | Data inspection and transformation |
| **DAX** | Measures and business calculations |
| **Excel / CSV** | Source dataset |
| **GitHub** | Documentation and version control |

---

## 📂 Dataset

The project uses the **Superstore Sales Dataset**, a structured retail dataset covering orders, customers, products, discounts, profits and regions.

| Attribute | Details |
| :--- | :--- |
| **Name** | Superstore Sales Dataset |
| **Format** | CSV / Excel |
| **Domain** | Retail Sales & Business Intelligence |
| **Analysis** | Sales, Profit, Product and Regional Analysis |

<details>
<summary><b>View main data categories</b></summary>

<br>

| Category | Fields |
| :--- | :--- |
| **Order** | Order ID, Order Date, Ship Date, Ship Mode |
| **Customer** | Customer ID, Customer Name, Segment |
| **Product** | Product ID, Product Name, Category, Sub-Category |
| **Sales** | Sales, Quantity, Discount, Profit |
| **Geography** | Country, State, City, Region |

</details>

---

## 🏗️ Report Architecture

The report separates high-level performance from transaction-level detail, which keeps it easy to read and navigate.

```mermaid
flowchart LR
    A([🏠 Home Page]) --> B([📊 Sales Dashboard])
    A --> C([📋 Order Details])
    B --> A
    C --> A
    style A fill:#6C2BD9,stroke:#C084FC,color:#fff
    style B fill:#9333EA,stroke:#C084FC,color:#fff
    style C fill:#9333EA,stroke:#C084FC,color:#fff
```

---

## 🖼️ Dashboard Preview

### 🏠 Home Page

Entry point of the report with project branding and two navigation buttons: **Sales Dashboard** and **Order Details**.

<div align="center">
  <img src="https://github.com/user-attachments/assets/9dd7f0df-8817-4dc2-abe2-26bc0e067fd7" alt="Power BI Home Page" width="100%"/>
</div>

<br>

### 📊 Sales Dashboard

The main analytical page with four KPI cards, category and regional charts, and interactive slicers.

<div align="center">
  <img src="https://github.com/user-attachments/assets/cb88c5a2-5931-450a-9004-fbe53d0d7f4b" alt="Sales Dashboard" width="100%"/>
</div>

<br>

### 📋 Order Details

A structured view of individual transactions.

<div align="center">
  <img src="https://github.com/user-attachments/assets/a83f0457-a4ce-4d7a-98ac-6617438e7cff" alt="Order Details Page" width="100%"/>
</div>

<br>

| Column | Description |
| :--- | :--- |
| Order Number | Unique order reference |
| Year / Quarter / Month / Day | Order date breakdown |
| Category / Subcategory | Product classification |
| Customer Name | Customer identification |
| Sales | Sales amount |
| Profit | Profit generated |
| Quantity | Units sold |

---

## 📈 Key Performance Indicators

| KPI | What it shows | Business purpose |
| :--- | :--- | :--- |
| 💰 **Total Sales** | Overall revenue from transactions | Monitor revenue performance |
| 📈 **Total Profit** | Total profit from sales activity | Evaluate profitability |
| 🏷️ **Average Discount** | Average discount across transactions | Understand discount distribution |
| 📦 **Total Quantity** | Total units sold | Track sales volume |

---

## 🎛️ Interactive Slicers & Visuals

### Slicers

<table>
  <tr>
    <td align="center" width="50%">
      <b>Category Slicer</b><br>
      <sub>Furniture · Office Supplies · Technology</sub><br><br>
      <img src="https://github.com/user-attachments/assets/18668d5f-1eba-46b9-9deb-b192f3a56012" alt="Category Slicer" width="90%"/>
    </td>
    <td align="center" width="50%">
      <b>Region Slicer</b><br>
      <sub>Compare performance across regions</sub><br><br>
      <img src="https://github.com/user-attachments/assets/b8dedb45-1edf-4a1c-8918-3ff2dae9f321" alt="Region Slicer" width="90%"/>
    </td>
  </tr>
</table>

### Charts

<table>
  <tr>
    <td align="center" width="50%">
      <b>Profit by Region</b><br>
      <sub>Compare regional profitability</sub><br><br>
      <img src="https://github.com/user-attachments/assets/640dd4f3-9ce2-4bbe-a11d-274d02feaada" alt="Profit by Region Bar Chart" width="95%"/>
    </td>
    <td align="center" width="50%">
      <b>Revenue by Product Category</b><br>
      <sub>Compare category contribution</sub><br><br>
      <img src="https://github.com/user-attachments/assets/628b5903-d5f6-4ef8-89b9-2175e2e82b7c" alt="Revenue by Category Bar Chart" width="95%"/>
    </td>
  </tr>
</table>

---

## 🧹 Data Preparation

Power Query was used to inspect and prepare the dataset before building the report.

1. Imported the Superstore dataset into Power BI
2. Opened the data in Power Query Editor
3. Reviewed columns and the overall table structure
4. Inspected and corrected column data types
5. Checked for missing or invalid values
6. Applied the required transformations
7. Loaded the clean data into the model

---

## 🧮 DAX Measures

Core measures used for the KPI cards:

```dax
Total Sales      = SUM ( Superstore[Sales] )
Total Profit     = SUM ( Superstore[Profit] )
Total Quantity   = SUM ( Superstore[Quantity] )
Average Discount = AVERAGE ( Superstore[Discount] )
```

---

## 🎨 Design System

A premium dark theme with purple and lavender highlights, designed for readability and consistency across all pages.

| Element | Colour | HEX |
| :--- | :---: | :--- |
| Deep Navy Background | ![#050B2C](https://img.shields.io/badge/%20%20%20-050B2C-050B2C?style=flat-square) | `#050B2C` |
| Dark Card Background | ![#0B0633](https://img.shields.io/badge/%20%20%20-0B0633-0B0633?style=flat-square) | `#0B0633` |
| Royal Purple | ![#6C2BD9](https://img.shields.io/badge/%20%20%20-6C2BD9-6C2BD9?style=flat-square) | `#6C2BD9` |
| Bright Purple | ![#9333EA](https://img.shields.io/badge/%20%20%20-9333EA-9333EA?style=flat-square) | `#9333EA` |
| Lavender | ![#C084FC](https://img.shields.io/badge/%20%20%20-C084FC-C084FC?style=flat-square) | `#C084FC` |
| Light Lavender | ![#D8B4FE](https://img.shields.io/badge/%20%20%20-D8B4FE-D8B4FE?style=flat-square) | `#D8B4FE` |
| White Text | ![#FFFFFF](https://img.shields.io/badge/%20%20%20-FFFFFF-FFFFFF?style=flat-square) | `#FFFFFF` |

**Principles:** consistent palette · clear KPI presentation · proper spacing and alignment · readable typography · simple navigation.

---

## 💡 Business Questions Answered

| Business Question | Dashboard Component |
| :--- | :--- |
| What is the overall sales performance? | Total Sales KPI |
| How much profit does the business generate? | Total Profit KPI |
| Which category generates more revenue? | Revenue by Category |
| How does profitability differ by region? | Profit by Region |
| What is the average discount? | Average Discount KPI |
| How many products are sold? | Total Quantity KPI |
| Which customers placed orders? | Order Details page |
| How can individual categories be explored? | Category Slicer |

---

## 📁 Repository Structure

```text
Sales-Customer-Intelligence-Dashboard/
│
├── README.md
├── LICENSE
│
├── Dataset/
│   └── Superstore.csv
│
└── PowerBI/
    └── Sales_Customer_Intelligence.pbix
```

---

## 🚀 Getting Started

**Requirement:** [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows)

```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/Sales-Customer-Intelligence-Dashboard.git

# 2. Open the project folder
cd Sales-Customer-Intelligence-Dashboard
```

3. Open `PowerBI/Sales_Customer_Intelligence.pbix` in Power BI Desktop
4. Start on the **Home Page** and use the buttons to navigate
5. Explore the KPI cards, charts and the **Category** and **Region** slicers
6. Open **Order Details** for transaction-level data

---

## 🔮 Future Enhancements

- [ ] Advanced DAX and time-intelligence measures
- [ ] Monthly and yearly sales trends
- [ ] Customer segmentation analysis
- [ ] Drill-through and tooltip pages
- [ ] Publish to Power BI Service

---

## 🎓 Skills Demonstrated

| Area | Skills |
| :--- | :--- |
| **Power BI** | Data import, Power Query, KPI cards, charts, slicers, multi-page design, page navigation |
| **Business Intelligence** | Sales and profitability analysis, category and regional comparison |
| **Professional** | Dashboard design, data storytelling, documentation, GitHub portfolio |

---

## 👤 Author

<div align="center">

**Your Name**

[![GitHub](https://img.shields.io/badge/GitHub-YOUR--USERNAME-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR-USERNAME)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-PROFILE)

<br>

⭐ If you found this project useful, please consider giving it a star.

<br>

*Turning data into insights. Turning insights into better decisions.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=100&section=footer" alt="" width="100%"/>

</div>
