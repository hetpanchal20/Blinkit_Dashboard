# Blinkit Sales & Inventory Dashboard

An interactive business intelligence dashboard built using **Excel data** to analyze **Blinkit** sales performance, inventory volume, customer ratings, and outlet-level metrics across **Tier 1, Tier 2, and Tier 3** locations, **Small, Medium, and High** outlet sizes, and **16 product categories**.

## Dashboard Preview

![Blinkit Dashboard Preview]([./assets/dashboard-preview.png](https://github.com/hetpanchal20/Blinkit_Dashboard/blob/main/snapshot%20of%20blinkit_dashboard.png))

> *Note: The preview image above shows a sample filtered view (`Outlet Location Type: Tier 2` | `Outlet Size: Small` | `Item Type: Dairy`). All filters can be adjusted interactively in the dashboard.*

## Project Overview

This project transforms raw Blinkit grocery sales records stored in an **Excel workbook (`.xlsx`)** into a dynamic, visual dashboard. It helps stakeholders quickly evaluate sales trends, product category performance, fat content preferences, and outlet efficiency without manually sifting through spreadsheets.

## Data Source

* **Source File:** Microsoft Excel (`.xlsx`) — raw Blinkit grocery sales and outlet dataset
* **Data Preparation:** Imported into the BI tool from Excel, cleaned for consistency (standardizing labels such as fat content and item types), and modeled to power interactive slicers and KPI cards

## Key KPIs (Sample View: Tier 2 | Small | Dairy)

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Sales** | `$17.30K` | Total sales for the active filtered slice |
| **Avg Sales** | `149.13` | Average sales value across the filtered items |
| **Total Items** | `116` | Total number of items in the current view |
| **Avg Rating** | `3.88` | Average customer rating |

## Filters & Scope

* **Outlet Location Type:** `Tier 1`, `Tier 2`, `Tier 3`
* **Outlet Size:** `Small`, `Medium`, `High`
* **Metric Switcher Tabs:** `Total Sales`, `Avg Sales`, `Total Items`, `Avg rating`
* **Item Type (16 Categories):**
  * Baking Goods
  * Breads
  * Breakfast
  * Canned
  * Dairy
  * Frozen Foods
  * Fruits and Vegetables
  * Hard Drinks
  * Health and Hygiene
  * Household
  * Meat
  * Others
  * Seafood
  * Snack Foods
  * Soft Drinks
  * Starchy Foods

## Dashboard Visuals

* **Fat Content (Donut Chart):** Compares **Low Fat** vs. **Regular** items (sample view: `84 Low Fat (72.41%)` vs. `32 Regular (27.59%)`).
* **Fat by Outlet (Bar Chart):** Displays Low Fat vs. Regular item counts by outlet location tier.
* **Item Type (Bar Chart):** Visualizes metrics across selected product categories.
* **Outlet Size & Location:** Shows sales breakdown across outlet sizes and city tiers.
* **Outlet Establishment Trend (Area Chart, 2015–2020):** Tracks sales performance by outlet establishment year (sample view: `$0.5K` in 2015, peaking at `$10.8K` in 2017, and `$6.0K` in 2020).
* **Outlet Type Summary Table:** Displays **Total Sales**, **Total Items**, **Avg Sales**, and **Avg rating** by outlet type (e.g., `Supermarket Type1`).
