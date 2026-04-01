# Diwali Sales Analysis — EDA Report

---

## 1. Project Overview

This Exploratory Data Analysis (EDA) project examines **Diwali Sales Data** to uncover purchasing patterns and identify the most valuable customer segments. The goal is to provide actionable business intelligence for targeted marketing and inventory planning.


**Dataset:**
- **Source:** `Diwali Sales Data.csv`
- **Total Records:** 11,251 rows × 15 columns (before cleaning)
- **After Cleaning:** 11,239 rows × 13 columns
- **Libraries Used:** `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## 2. Data Cleaning & Preparation

| Step | Action | Detail |
|------|--------|--------|
| Drop Irrelevant Columns | Removed `Status` and `unnamed1` | Both columns were entirely NaN — no useful information |
| Handle Missing Values | Dropped 12 null rows in `Amount` | Represents ~0.1% of data — negligible loss |
| Type Conversion | Converted `Amount` from `float64` → `int32` | Cleaner numeric representation for aggregations |

**Final Dataset Shape:** 11,239 rows × 13 columns

**Columns retained:**
`User_ID`, `Cust_name`, `Product_ID`, `Gender`, `Age Group`, `Age`, `Marital_Status`, `State`, `Zone`, `Occupation`, `Product_Category`, `Orders`, `Amount`

---

## 3. Analysis Findings

### 3.1 Gender Analysis

**Question:** Which gender makes more purchases and generates more revenue?

**Finding:** Females dominate both count and purchasing power.

| Gender | Count | Total Amount |
|--------|-------|-------------|
| Female (F) | ~7,832 | Higher |
| Male (M) | ~3,407 | Lower |

> **Insight:** Most buyers are **female**, and the purchasing power of females is **greater than males**. Diwali sales campaigns should prioritise female-targeted offers.

---

### 3.2 Age Group Analysis

**Question:** Which age group is the most active buyer, and does gender play a role?

**Finding:** The **26–35 years female** age group is the dominant buyer segment.

| Age Group | Observation |
|-----------|------------|
| 26–35 | Highest buyers (especially female) |
| 36–45 | Second most active |
| 18–25 | Moderate activity |
| 0–17 & 55+ | Lowest engagement |

> **Insight:** Most buyers fall in the **26–35 age group**, predominantly **female**. Marketing and product recommendations should be tailored to this demographic.

---


### 3.3 State-wise Analysis

**Question:** Which states contribute the most in terms of orders and revenue?

**Finding (Top 10 States by Orders):**

| Rank | State |
|------|-------|
| 1 | Uttar Pradesh |
| 2 | Maharashtra |
| 3 | Karnataka |
| 4 | Delhi |
| 5 | Madhya Pradesh |

**Finding (Top 10 States by Amount/Sales):** Same top 3 — Uttar Pradesh, Maharashtra, Karnataka lead in total revenue.

> **Insight:** **Uttar Pradesh, Maharashtra, and Karnataka** are the top-performing states in both order volume and total sales. Logistics and promotional budgets should be concentrated here.

---


### 3.4 Marital Status Analysis

**Question:** Does marital status influence buying behavior?

**Finding:**

| Marital Status | Count |
|----------------|-------|
| Married (1) | ~6,512 |
| Unmarried (0) | ~4,727 |

When combined with gender, **married women** generate the highest total sales amount.

> **Insight:** **Married women** are the biggest spenders. Wedding anniversary deals, household product bundles, and family-oriented promotions would resonate most with this group.

---

### 3.5 Occupation Analysis

**Question:** Which professions drive the most Diwali sales?

**Finding (Top Occupations by Count & Amount):**

| Rank | Occupation |
|------|------------|
| 1 | IT Sector |
| 2 | Healthcare |
| 3 | Aviation |

> **Insight:** Buyers working in **IT, Healthcare, and Aviation** are the most frequent and highest-spending customers. These are typically high-income professions, explaining higher average order values.

---

### 3.6 Product Category Analysis

**Question:** Which product categories are most popular?

**Finding (Top Categories by Count):**

| Rank | Product Category |
|------|-----------------|
| 1 | Food |
| 2 | Clothing |
| 3 | Electronics |

**Finding (Top Categories by Amount):**

| Rank | Product Category |
|------|-----------------|
| 1 | Food |
| 2 | Clothing |
| 3 | Electronics |

> **Insight:** **Food, Clothing, and Electronics** dominate both order volume and total revenue. Inventory stocking should prioritize these categories heading into the Diwali season.

---

### 3.7 Top Products by Orders

**Question:** Which specific products (by Product ID) have the highest order volume?

**Finding:** The top 10 products by order count were identified. These represent the most in-demand SKUs during the Diwali season.

> **Insight:** Ensuring stock availability for the **top 10 best-selling Product IDs** is critical for avoiding lost sales during peak Diwali demand.

---

## 4. Final Conclusion

> ###  Target Customer Profile
> **Married women in the 26–35 age group from Uttar Pradesh, Maharashtra, and Karnataka, working in IT, Healthcare, or Aviation, are the most likely to purchase products from Food, Clothing, and Electronics categories during Diwali.**

This profile should guide:
- **Marketing campaigns** — personalized offers for married women aged 26–35
- **Regional focus** — UP, Maharashtra, Karnataka for ads, delivery, and promotions
- **Category stocking** — Food, Clothing, Electronics for peak inventory planning
- **Occupational targeting** — Premium offers for IT, Healthcare, Aviation professionals
