# Swiggy Order Quality, Wrong Orders & Refund Analytics

An end-to-end data cleaning, integration, and support-triage pipeline built in **Google Colab** using **Python** and **Pandas** to turn fragmented food-delivery operational logs into an auditable handover report for Order Quality Operations and Customer Support teams.

## Project Overview
In high-volume food delivery, delayed orders, wrong items, stuck refunds, and repeat complaints directly affect customer retention. When these records live across separate files with inconsistent formatting or multi-row histories per order, support and operations teams lack a single source of truth.

This project unifies **5,000 orders** across three source formats and produces a priority-ranked support queue alongside executive summary tables.

## Input Datasets & Outputs
* **Inputs**
  * `orders.csv`: Core order records, cities, order statuses, promised vs. actual delivery times, and wrong-order flags.
  * `refund_requests.xlsx`: Refund amounts and processing statuses (such as pending or failed).
  * `customer_complaints.json`: Customer support tickets, issue categories, and repeat complaint records.
* **Outputs**
  * `swiggy_order_quality_report.csv`: Order-level support triage report sorted with highest-priority cases at the top.
  * `swiggy_issue_summary.xlsx`: Multi-tab summary workbook containing `Priority_Summary` and `Restaurant_Summary` sheets.

## Pipeline & Business Logic Summary
* **Data Validation & Cleaning**: Checks required files and keys, standardizes mixed-case status labels, handles missing values safely without distorting counts, and isolates edge cases (such as orders missing delivery timestamps) rather than forcing assumptions.
* **Pre-Aggregation & Left Joins**: Aggregates refund and complaint records at the `order_id` level *before* left-joining onto the orders table so multi-refund or multi-complaint orders do not inflate row counts.
* **Risk Signals & Priority Tiers**: Evaluates delivery delay (`> 15` minutes SLA breach threshold), wrong-order issues, refunds needing attention, and repeat complaints to classify orders into **High** (444), **Medium** (2,199), and **Low** (2,357) support priority tiers, while rolling up restaurant-level issues for targeted operational follow-up.

## Tech Stack
* **Language & Library**: Python, Pandas
* **Environment**: Google Colab
* **Formats**: CSV, Excel (`.xlsx`), JSON

## Interactive Tableau Dashboard

An interactive Tableau dashboard built on the order-level triage report (`swiggy_order_quality_report.csv`) to explore support workload and refund concentration across **5,000 orders**:

* **Orders by Priority**: Compares order volume across **High** (444), **Medium** (2,199), and **Low** (2,357) support priority tiers[cite: 3].
* **Top 10 Restaurants by Refund**: Ranks the top 10 restaurants by total refund amount so operations teams can spot high-refund merchants quickly[cite: 8, 9].
* **Cross-Filtering**: Clicking a support priority tier dynamically filters the top-refund restaurant view.

* **Live View (Tableau Public)**: [Swiggy Orders Analytics Dashboard](https://public.tableau.com/app/profile/parveen.parveen8394/viz/Swiggy_orders_analytics_/Dashboard1)
* **Packaged Workbook**: `./dashboard/swiggy_order_quality_dashboard.twbx` (update the filename if your saved `.twbx` has a different name)
