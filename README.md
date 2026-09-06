# 📊 Superstore Business Intelligence & Sales Analysis

## Project Overview

This project analyses the Sample Superstore dataset using **Microsoft Power BI** to evaluate sales, profitability, products, customers, regions, and business performance over time.

The project was completed as part of my **Data Analytics Internship with AnalystLab Africa** and was developed across two stages.

**Week 2:** Business Intelligence overview, data preparation, KPI development, dashboard creation, business insights, and recommendations.

**Week 3:** Advanced business analysis, time intelligence, year-over-year growth analysis, product and customer profitability analysis, seasonality analysis, and a multi-page interactive dashboard.

The goal of the project is to transform raw business data into meaningful insights that support better business decision-making.

---

## 🎯 Business Objective

The objective of this analysis is to evaluate Superstore's sales and profitability performance and answer key business questions, including:

* Which products, categories, and sub-categories drive sales and profit?
* Which products or orders are contributing to losses?
* How are sales and profit changing over time?
* Are there seasonal patterns in business performance?
* Which regions, cities, and customer segments perform best?
* How does discounting affect profitability?
* Where are the major business risks and opportunities?

The analysis supports management decisions around **sales performance, profitability, pricing, discount strategies, product management, customer performance, and regional growth**.

---

## 🗂️ Dataset

The analysis uses the **Sample Superstore dataset**, which contains sales, profit, customer, product, order, discount, and geographic information.

**Dataset Source:** [Superstore Dataset Final on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

---

## 🛠️ Tools & Technologies

* **Microsoft Power BI**
* **Power Query**
* **DAX**
* **CSV Dataset**
* **GitHub**

---

## 🔄 Project Workflow

The project followed a complete Business Intelligence workflow:

**Business Understanding → Data Preparation → Data Cleaning → Data Modelling → DAX Measures → Time Analysis → Advanced Business Analysis → Dashboard Development → Business Insights → Recommendations**

### Data Preparation

Using Power Query, I:

* Reviewed the dataset structure
* Checked for missing values
* Checked for duplicate records
* Corrected inappropriate data types
* Performed basic cleaning and transformation
* Prepared the dataset for analysis in Power BI

The dataset had **no missing values or exact duplicate records** requiring removal.

---

# 📈 Dashboard Development

The project was expanded from an initial **single-page dashboard** into a **four-page interactive Business Intelligence dashboard**.

### Dashboard Pages

#### 1. Executive Summary

Provides a high-level overview of overall business performance using key KPIs and summary visuals.

#### 2. Time Analysis

Analyses:

* Monthly sales and profit trends
* Quarterly performance
* Yearly performance
* Year-over-year Sales Growth
* Year-over-year Profit Growth
* Seasonal patterns
* Month × Year performance heatmap

#### 3. Product Analysis

Focuses on:

* Product-level performance
* Top-performing products
* Low-performing products
* Category and sub-category profitability
* Loss-making products and orders
* Sales, profit, discount, and profitability relationships

#### 4. Customers & Regions

Analyses:

* Customer performance
* Customer profitability
* Sales by customer segment
* Regional performance
* City performance
* Geographic sales distribution

The dashboard also includes **page navigation buttons, interactive slicers, and a reset-filters bookmark** to improve usability and exploration.

---

## 📌 Key Performance Indicators

The advanced dashboard includes **9 KPIs**, covering key areas of sales, profitability, customers, growth, and business risk.

These include:

* Total Sales
* Total Profit
* Total Orders
* Total Customers
* Average Sales per Order
* Profit Margin
* Sales Growth %
* Profit Growth %
* Loss-Making Orders %

---

## 🧮 DAX Measures

The project uses **9 DAX measures** to calculate and analyse business performance.

The measures support:

* Sales calculations
* Profit calculations
* Order and customer analysis
* Profit margin
* Average sales
* Year-over-year growth
* Discount analysis
* Loss-making order analysis

Advanced calculations were also used to support the **Loss-Making Orders % measure**, including `SUMMARIZE` and variables (`VAR`) to evaluate profitability at the order level.

---

## ⏱️ Advanced Time Analysis

The Superstore dataset covers the period **2014 to 2017**.

The analysis examined monthly, quarterly, and yearly sales and profit performance to identify business trends and seasonal patterns.

### Key Seasonality Finding

**Q4 outperformed Q1 in every year of the dataset.**

A **Month × Year heatmap** was created to visualise sales patterns and identify periods of stronger and weaker performance.

This provides useful information for:

* Sales planning
* Inventory planning
* Resource allocation
* Seasonal campaigns

---

## 🔍 Advanced Business Analysis

The Week 3 analysis moved beyond reporting results to investigating the factors behind business performance.

The analysis focused on:

### 1. Sales and Profit Growth

Year-over-year analysis was used to determine whether business growth was consistent and whether increases in sales translated into increases in profit.

### 2. Product Profitability

Products were analysed beyond total sales to identify:

* High-performing products
* Low-performing products
* Loss-making products
* Profitability differences across categories and sub-categories

### 3. Loss-Making Orders

Orders were evaluated at the order level to identify transactions where overall profitability was negative.

### 4. Discount Impact

The relationship between discounting and profitability was investigated to understand whether higher discounts were contributing to business losses.

### 5. Customer and Regional Performance

Customer-level, segment, regional, and city-level analysis was performed to identify strong contributors and areas requiring attention.

---

## 🔑 Key Business Finding

One of the strongest findings from the advanced analysis was the relationship between **discounting and profitability**.

The analysis found that:

> **Discounting above 20% was consistently associated with loss-making performance.**

Further analysis within the **Furniture category** showed a negative relationship between discount levels and profit, with a correlation of approximately **r = -0.48**.

This was one of the most actionable findings because it points to a potential **discount policy issue** that management can investigate and address.

Rather than treating the problem as a general sales or profitability issue, the analysis provides evidence for reviewing discount thresholds, particularly for products and categories where higher discounts are associated with losses.

---

## 🔑 Key Business Insights

The analysis produced five key business insights focused on:

1. Sales and profit performance over time
2. Seasonal performance patterns
3. Product and category profitability
4. Loss-making products and orders
5. The impact of discounting on profitability

Each insight is supported by evidence from a specific dashboard visual, KPI, or DAX measure.

---

## ⚠️ Business Risks

The analysis identified key risks including:

* Continued losses from unprofitable products and orders
* Excessive discounting reducing overall profit margins
* High sales being mistaken for strong business performance despite weak profitability
* Underperforming business areas requiring further investigation

---

## 💡 Business Opportunities

The analysis identified opportunities to:

* Strengthen focus on profitable products and categories
* Review discount policies to protect profitability
* Use seasonal patterns to improve sales and inventory planning
* Improve performance in weaker regions or cities
* Apply insights from high-performing customers and markets to support growth

---

## 📌 Business Recommendations

Based on the findings, the analysis recommends that management:

1. **Review discounts above 20%**, particularly within areas where higher discounting is associated with negative profitability.

2. **Investigate loss-making products and orders** to determine whether pricing, discount levels, product costs, or other factors are driving losses.

3. **Prioritise profitable products and categories** when making sales, inventory, and promotional decisions.

4. **Use Q4 performance patterns for business planning**, including inventory preparation, staffing, and sales campaigns.

5. **Monitor sales and profit growth together** to ensure that revenue growth is translating into improved profitability.

6. **Investigate underperforming regions, cities, products, and customer areas** and use successful performance patterns from stronger areas to guide improvement strategies.

---

## 📊 Skills Demonstrated

### Data Analysis

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis
* Trend Analysis
* Profitability Analysis
* Correlation Analysis
* Seasonal Analysis

### Power BI

* Power Query
* DAX
* Data Modelling
* Time Intelligence
* KPI Development
* Conditional Formatting
* Heatmaps
* Interactive Dashboard Design
* Bookmarks and Page Navigation

### Business Analysis

* Business Problem Investigation
* Performance Analysis
* Risk Identification
* Opportunity Analysis
* Data-Driven Decision-Making
* Evidence-Based Recommendations

---

## 📁 Project Structure

```text
superstore-business-intelligence-analysis/
│
├── data/
│   └── Sample-Superstore.csv
│
├── dashboard/
│   ├── Superstore_Business_Intelligence.pbix
│   └── Superstore_Dashboard.pdf
│
├── reports/
│   ├── Week3_1_Project_Continuity_Summary.docx
│   ├── Week3_2_Advanced_Business_Analysis.docx
│   ├── Week3_3-4_KPIs_And_DAX_Measures.docx
│   ├── Week3_5-6_TimeAnalysis_And_BusinessProblems.docx
│   └── Week3_8_Business_Insights_And_Recommendations.docx
│
├── images/
│   └── superstore-dashboard.png
│
└── README.md
```

---

## 🖼️ Dashboard Preview

Add a screenshot of your dashboard to the `images` folder and use:

```markdown
![Superstore Business Intelligence Dashboard](images/superstore-dashboard.png)
```

> **Note:** GitHub cannot display files using a local computer path such as `C:\Users\USER\Downloads\...`. Upload the image or PDF into your repository first and reference it using the correct repository file path.

---

## 👩🏽‍💻 About Me

**Gladys Ogbeifun**

**Data Analyst | AI Automation | Business Operations**

I build systems and analyse data to help businesses save time, simplify work, and support better decisions.

**Tools:** Power BI | Excel | SQL | Python | n8n | AI Automation
