<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=220&section=header&text=Sales%20%26%20Customer%20Intelligence&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Interactive%20Business%20Intelligence%20Dashboard%20%7C%20Microsoft%20Power%20BI&descSize=16&descAlignY=60" alt="Sales & Customer Intelligence Dashboard" width="100%"/>

# 💜 Sales & Customer Intelligence Dashboard

**A multi-page Power BI report that turns raw retail sales data into clear, interactive business insights.**

<br>

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-6C2BD9?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Prep-9333EA?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report%20Pages-3-C084FC?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-22C55E?style=for-the-badge)

<br>

[![Watch Demo](https://img.shields.io/badge/▶%20Watch%20Project%20Demo-6C2BD9?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1oJ_R6HLI4mc-ilw6pTxMsJYh8i7aehGD/view?usp=drive_link)

</div>

---

## ⚡ At a Glance

<table>
  <tr>
    <td align="center" width="25%"><h3>3</h3><sub>Report Pages</sub></td>
    <td align="center" width="25%"><h3>4</h3><sub>KPI Cards</sub></td>
    <td align="center" width="25%"><h3>2</h3><sub>Interactive Slicers</sub></td>
    <td align="center" width="25%"><h3>2</h3><sub>Bar Charts</sub></td>
  </tr>
</table>

> 💡 **In one sentence:** open the report, pick a **Category** or **Region**, and every KPI and chart updates instantly, so anyone can see how the business is performing without reading a single spreadsheet.

---

## 📑 Table of Contents

| # | Section | # | Section |
| :-: | :--- | :-: | :--- |
| 1 | [Project Overview](#-project-overview) | 9 | [Slicers: How Filtering Works](#-slicers-how-filtering-works) |
| 2 | [The Problem This Solves](#-the-problem-this-solves) | 10 | [Charts Explained](#-charts-explained) |
| 3 | [Objectives](#-objectives) | 11 | [Data Preparation](#-data-preparation-power-query) |
| 4 | [Tech Stack](#-tech-stack) | 12 | [DAX Measures Explained](#-dax-measures-explained) |
| 5 | [Dataset](#-dataset) | 13 | [Design System](#-design-system) |
| 6 | [Report Architecture](#-report-architecture) | 14 | [Business Questions Answered](#-business-questions-answered) |
| 7 | [Page-by-Page Tour](#-page-by-page-tour) | 15 | [How to Read This Dashboard](#-how-to-read-this-dashboard) |
| 8 | [KPIs Explained](#-kpis-explained) | 16 | [Getting Started](#-getting-started) |
|  |  | 17 | [FAQ](#-faq) · [Glossary](#-glossary) · [Roadmap](#-roadmap) · [Author](#-author) |

---

## 📌 Project Overview

**Sales & Customer Intelligence Dashboard** is an interactive Business Intelligence (BI) project built in **Microsoft Power BI Desktop** using the well-known **Superstore Sales Dataset**.

Businesses record thousands of orders, but numbers inside a table do not tell a story. This project converts that data into **KPIs, charts and filters** that answer practical questions such as:

- How much did we sell, and how much profit did we make?
- Which product category brings in the most revenue?
- Which region is the most (or least) profitable?
- Who bought what, and how much did each order earn?

The report has **three pages** connected by a Home Page with navigation buttons:

| Page | What it is | Who it helps |
| :--- | :--- | :--- |
| 🏠 **Home Page** | Landing page with branding and two navigation buttons | Every user, as the starting point |
| 📊 **Sales Dashboard** | KPIs, charts and slicers for the big picture | Managers who want a quick summary |
| 📋 **Order Details** | Row-by-row table of individual orders | Analysts who need transaction-level detail |

---

## 🧩 The Problem This Solves

| ❌ Without a dashboard | ✅ With this dashboard |
| :--- | :--- |
| Data is spread across rows and columns | Key numbers appear in four clear KPI cards |
| Comparing categories needs manual calculation | A bar chart shows the comparison instantly |
| Finding regional performance takes filtering and formulas | One click on the Region slicer does it |
| Hard to share findings with non-technical people | Clean visuals anyone can understand |

---

## 🎯 Objectives

1. Analyze overall **sales** and **profit** performance
2. Compare **product categories** by sales and profit
3. Compare **regions** by profit contribution
4. Monitor **average discount** and **total quantity sold**
5. Provide **interactive filtering** through slicers
6. Allow **order-level and customer-level** exploration
7. Build a **structured multi-page report** with professional navigation
8. Deliver a **portfolio-ready** BI project

---

## 🛠️ Tech Stack

| Technology | Role in this project |
| :--- | :--- |
| **Microsoft Power BI Desktop** | Building the report: visuals, KPI cards, slicers, navigation |
| **Power Query** | Importing the data and checking columns, data types and quality |
| **DAX** | Writing the measures behind each KPI card |
| **Excel / CSV** | Source format of the dataset |
| **GitHub** | Hosting files, screenshots and documentation |

<details>
<summary><b>🔍 New to these tools? Click for a simple explanation</b></summary>

<br>

- **Power BI** is Microsoft's tool for building interactive dashboards from data.
- **Power Query** is the "data cleaning room". You load raw data here and fix anything that is wrong before building visuals.
- **DAX** (Data Analysis Expressions) is the formula language of Power BI, similar to Excel formulas, but built for reports that filter themselves.

</details>

---

## 📂 Dataset

| Attribute | Details |
| :--- | :--- |
| **Name** | Superstore Sales Dataset |
| **Format** | CSV / Excel |
| **Type** | Structured, tabular data (one row per order line) |
| **Domain** | Retail sales |
| **Used for** | Sales, profit, product and regional analysis |

### What information does the data contain?

```mermaid
mindmap
  root((Superstore<br/>Data))
    Order
      Order ID
      Order Date
      Ship Date
      Ship Mode
    Customer
      Customer ID
      Customer Name
      Segment
    Product
      Product ID
      Product Name
      Category
      Sub-Category
    Sales
      Sales
      Quantity
      Discount
      Profit
    Geography
      Country
      State
      City
      Region
```

> 📝 Exact field availability depends on the Superstore file you load.

---

## 🏗️ Report Architecture

The report is split into a **summary layer** (Sales Dashboard) and a **detail layer** (Order Details), connected by a Home Page.

```mermaid
flowchart LR
    A([🏠 Home Page]) -->|Button| B([📊 Sales Dashboard])
    A -->|Button| C([📋 Order Details])
    B -->|Navigate back| A
    C -->|Navigate back| A
    style A fill:#6C2BD9,stroke:#C084FC,color:#fff
    style B fill:#9333EA,stroke:#C084FC,color:#fff
    style C fill:#9333EA,stroke:#C084FC,color:#fff
```

**Why this structure?** Summary and detail serve different needs. Keeping them on separate pages avoids clutter and lets users go from "big picture" to "exact order" in two clicks.

---

## 🖼️ Page-by-Page Tour

### 🏠 1. Home Page

The entry point of the report. It sets the look and feel and guides the user.

**What you will find:** project title and branding, a dark premium background, and two navigation buttons.

| Button | Takes you to |
| :--- | :--- |
| **Sales Dashboard** | The KPI and chart page |
| **Order Details** | The order-level table |

<div align="center">
  <img src="https://github.com/user-attachments/assets/9dd7f0df-8817-4dc2-abe2-26bc0e067fd7" alt="Power BI Home Page" width="100%"/>
</div>

<br>

### 📊 2. Sales Dashboard

The main analytical page, built to be understood in a few seconds.

**What you will find:** 4 KPI cards, charts for sales and profit, and Category and Region slicers.

<div align="center">
  <img src="https://github.com/user-attachments/assets/cb88c5a2-5931-450a-9004-fbe53d0d7f4b" alt="Sales Dashboard" width="100%"/>
</div>

**How this page helps:** understand overall revenue, compare category contribution, spot regional profit differences, and explore it all through filters.

<br>

### 📋 3. Order Details

Where the Sales Dashboard shows **summaries**, this page shows the **individual records** behind them.

<div align="center">
  <img src="https://github.com/user-attachments/assets/a83f0457-a4ce-4d7a-98ac-6617438e7cff" alt="Order Details Page" width="100%"/>
</div>

<br>

| Column | Meaning |
| :--- | :--- |
| **Order Number** | Unique reference for each order |
| **Year / Quarter / Month / Day** | When the order was placed |
| **Category / Subcategory** | What type of product was sold |
| **Customer Name** | Who bought it |
| **Sales** | Revenue from the order |
| **Profit** | What the business earned after costs |
| **Quantity** | Number of units sold |

**How this page helps:** review customer purchases, understand product-level sales, and check the profit of individual orders.

---

## 📈 KPIs Explained

A **KPI (Key Performance Indicator)** is a single number that tells you how the business is doing. The Sales Dashboard shows four.

| KPI | What it tells you | How to use it |
| :--- | :--- | :--- |
| 💰 **Total Sales** | All revenue generated from orders | Track overall business size and growth |
| 📈 **Total Profit** | Money left after costs | Judge whether sales are actually profitable |
| 🏷️ **Average Discount** | The typical discount given per transaction | Check how heavily discounts are used |
| 📦 **Total Quantity** | Total units sold | Understand sales volume |

> 💡 **Reading tip:** high sales do not always mean high profit. Always read **Total Sales** and **Total Profit** together.

---

## 🎛️ Slicers: How Filtering Works

A **slicer** is a clickable filter on the report. When you select a value, **every KPI and chart on the page updates to match**. This is called *cross-filtering*.

<table>
  <tr>
    <td align="center" width="50%">
      <b>Category Slicer</b><br>
      <sub>Furniture · Office Supplies · Technology</sub><br><br>
      <img src="https://github.com/user-attachments/assets/18668d5f-1eba-46b9-9deb-b192f3a56012" alt="Category Slicer" width="90%"/>
    </td>
    <td align="center" width="50%">
      <b>Region Slicer</b><br>
      <sub>Compare geographical regions</sub><br><br>
      <img src="https://github.com/user-attachments/assets/b8dedb45-1edf-4a1c-8918-3ff2dae9f321" alt="Region Slicer" width="90%"/>
    </td>
  </tr>
</table>

### Try it yourself

| If you click... | You will see... |
| :--- | :--- |
| **Technology** in the Category slicer | KPIs and charts show only Technology data |
| A **Region** in the Region slicer | Everything updates for that region only |
| Both together | Results for that category **in** that region |
| The same value again | The filter is removed |

```mermaid
flowchart LR
    S[🎛️ User selects<br/>a slicer value] --> F[Data is filtered]
    F --> K[📈 KPI cards update]
    F --> C[📊 Charts update]
    style S fill:#6C2BD9,stroke:#C084FC,color:#fff
    style F fill:#9333EA,stroke:#C084FC,color:#fff
    style K fill:#C084FC,stroke:#6C2BD9,color:#000
    style C fill:#C084FC,stroke:#6C2BD9,color:#000
```

---

## 📊 Charts Explained

<table>
  <tr>
    <td align="center" width="50%">
      <b>Profit by Region</b><br><br>
      <img src="https://github.com/user-attachments/assets/640dd4f3-9ce2-4bbe-a11d-274d02feaada" alt="Profit by Region Bar Chart" width="95%"/>
    </td>
    <td align="center" width="50%">
      <b>Revenue by Product Category</b><br><br>
      <img src="https://github.com/user-attachments/assets/628b5903-d5f6-4ef8-89b9-2175e2e82b7c" alt="Revenue by Category Bar Chart" width="95%"/>
    </td>
  </tr>
</table>

| Chart | Why a bar chart? | Question it answers |
| :--- | :--- | :--- |
| **Profit by Region** | Bar length makes regions easy to compare side by side | *Which region earns the most profit?* |
| **Revenue by Category** | Shows each category's contribution at a glance | *Which product category sells the most?* |

---

## 🧹 Data Preparation (Power Query)

Good dashboards start with **clean data**. Before building any visual, the dataset was loaded into Power Query and checked.

```mermaid
flowchart LR
    A[📥 Import<br/>Superstore data] --> B[🔍 Inspect<br/>columns & structure]
    B --> C[🔢 Verify<br/>data types]
    C --> D[🧼 Check missing<br/>or invalid values]
    D --> E[🔧 Apply<br/>transformations]
    E --> F[📤 Load into<br/>Power BI model]
    style A fill:#6C2BD9,stroke:#C084FC,color:#fff
    style B fill:#7C3AED,stroke:#C084FC,color:#fff
    style C fill:#9333EA,stroke:#C084FC,color:#fff
    style D fill:#A855F7,stroke:#C084FC,color:#fff
    style E fill:#C084FC,stroke:#6C2BD9,color:#000
    style F fill:#D8B4FE,stroke:#6C2BD9,color:#000
```

| Step | Why it matters |
| :--- | :--- |
| **Inspect columns** | Know exactly what data is available |
| **Verify data types** | Sales must be a number and dates must be dates, or calculations break |
| **Check missing values** | Gaps can cause wrong totals and averages |
| **Apply transformations** | Shapes the data to fit the report |

---

## 🧮 DAX Measures Explained

A **measure** is a calculation that Power BI recalculates every time a filter changes. That is why KPI cards respond to slicers.

```dax
Total Sales      = SUM ( Superstore[Sales] )
Total Profit     = SUM ( Superstore[Profit] )
Total Quantity   = SUM ( Superstore[Quantity] )
Average Discount = AVERAGE ( Superstore[Discount] )
```

| Measure | Reads as | Function |
| :--- | :--- | :--- |
| **Total Sales** | "Add up every value in the Sales column" | `SUM` adds all numbers in a column |
| **Total Profit** | "Add up every value in the Profit column" | `SUM` |
| **Total Quantity** | "Add up every unit sold" | `SUM` |
| **Average Discount** | "Find the typical discount" | `AVERAGE` returns the mean of a column |

<details>
<summary><b>🔍 How does a measure react to a slicer?</b></summary>

<br>

Suppose **Total Sales** is the sum of all sales. When a user selects *Technology*, Power BI first keeps only the Technology rows, then runs the same formula on them. The formula never changes. Only the rows it sees change. This is called **filter context**, and it is the core idea behind interactive dashboards.

</details>

> 📝 `Superstore` is the table name used in these examples. Use the actual table name from your Power BI model if it differs.

---

## 🎨 Design System

The report uses a **premium dark theme** with purple and lavender accents, chosen for readability and a consistent professional look.

| Element | Preview | HEX | Used for |
| :--- | :---: | :--- | :--- |
| Deep Navy | ![](https://img.shields.io/badge/%20%20%20%20-050B2C-050B2C?style=flat-square) | `#050B2C` | Page background |
| Dark Card | ![](https://img.shields.io/badge/%20%20%20%20-0B0633-0B0633?style=flat-square) | `#0B0633` | Card backgrounds |
| Royal Purple | ![](https://img.shields.io/badge/%20%20%20%20-6C2BD9-6C2BD9?style=flat-square) | `#6C2BD9` | Primary highlights |
| Bright Purple | ![](https://img.shields.io/badge/%20%20%20%20-9333EA-9333EA?style=flat-square) | `#9333EA` | Accents |
| Lavender | ![](https://img.shields.io/badge/%20%20%20%20-C084FC-C084FC?style=flat-square) | `#C084FC` | Secondary accents |
| Light Lavender | ![](https://img.shields.io/badge/%20%20%20%20-D8B4FE-D8B4FE?style=flat-square) | `#D8B4FE` | Soft highlights |
| White | ![](https://img.shields.io/badge/%20%20%20%20-FFFFFF-FFFFFF?style=flat-square) | `#FFFFFF` | Text |

**Design principles:** one consistent palette on every page · clear KPI presentation · generous spacing and alignment · readable typography · simple, predictable navigation.

---

## 💡 Business Questions Answered

| Business question | Where to find the answer |
| :--- | :--- |
| What is the overall sales performance? | **Total Sales** KPI |
| How much profit does the business make? | **Total Profit** KPI |
| Which category generates the most revenue? | **Revenue by Category** chart |
| How does profit differ by region? | **Profit by Region** chart |
| How much discount is being given? | **Average Discount** KPI |
| How many products are sold? | **Total Quantity** KPI |
| Which customers placed orders? | **Order Details** page |
| How does one category perform alone? | **Category Slicer** |

---

## 🧭 How to Read This Dashboard

A simple 5-step routine for first-time viewers:

1. **Start on the Home Page** and open the *Sales Dashboard*.
2. **Read the four KPI cards** to get the overall picture.
3. **Look at the bar charts** to see which categories and regions stand out.
4. **Click a slicer** (Category or Region) to zoom into one part of the business.
5. **Open Order Details** to inspect the individual orders behind the numbers.

---

## 📁 Repository Structure

```text
Sales-Customer-Intelligence-Dashboard/
│
├── README.md                              ← Project documentation
├── LICENSE
│
├── Dataset/
│   └── Superstore.csv                     ← Source data
│
└── PowerBI/
    └── Sales_Customer_Intelligence.pbix   ← Power BI report
```

---

## 🚀 Getting Started

**Requirement:** [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows)

```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/Sales-Customer-Intelligence-Dashboard.git

# 2. Move into the project folder
cd Sales-Customer-Intelligence-Dashboard
```

| Step | Action |
| :-: | :--- |
| 3 | Open `PowerBI/Sales_Customer_Intelligence.pbix` in Power BI Desktop |
| 4 | Start on the **Home Page** and use the buttons to navigate |
| 5 | Click the **Category** and **Region** slicers and watch the visuals update |
| 6 | Open **Order Details** for transaction-level data |

---

## ❓ FAQ

<details>
<summary><b>Do I need to know Power BI to use this report?</b></summary>

<br>

No. Open the file, click the buttons and slicers, and the report explains itself. Power BI Desktop is only needed to open the `.pbix` file.

</details>

<details>
<summary><b>Why are Total Sales and Total Profit different?</b></summary>

<br>

Sales is the money earned from selling. Profit is what remains after costs. A business can sell a lot and still earn little profit, for example when heavy discounts are given.

</details>

<details>
<summary><b>What happens when I select both a category and a region?</b></summary>

<br>

Power BI applies both filters together. You see the results for that category within that region.

</details>

<details>
<summary><b>Can I use my own dataset?</b></summary>

<br>

Yes, if it has similar columns (Sales, Profit, Quantity, Discount, Category, Region). Replace the data source in Power Query and check that the table name in the DAX measures matches.

</details>

---

## 📖 Glossary

| Term | Simple meaning |
| :--- | :--- |
| **BI (Business Intelligence)** | Turning data into insights that help decisions |
| **KPI** | A key number that shows how well something is going |
| **Slicer** | A filter on the report you can click |
| **Measure** | A calculation that updates when filters change |
| **DAX** | The formula language of Power BI |
| **Power Query** | Power BI's tool for cleaning and preparing data |
| **Cross-filtering** | Selecting one visual or slicer value updates the others |
| **Dashboard page** | One screen of visuals inside a Power BI report |

---

## 🔮 Roadmap

- [ ] Advanced DAX measures and time intelligence
- [ ] Monthly and yearly sales trend charts
- [ ] Customer segmentation analysis
- [ ] Drill-through and tooltip pages
- [ ] Publish to Power BI Service for online sharing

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
*Business Intelligence & Data Analytics*

[![GitHub](https://img.shields.io/badge/GitHub-YOUR--USERNAME-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR-USERNAME)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-PROFILE)

<br>

⭐ **If this project helped you, please give it a star!**

<br>

*Turning data into insights. Turning insights into better decisions.* 💜

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,18,24&height=110&section=footer" alt="" width="100%"/>

</div>
