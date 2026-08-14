# Local Inventory Dynamics Analysis

A Python-based data analytics project that bridges real-world observation with data-driven decision-making. This project analyzes a year's worth of daily sales and demand data for a local home-based business to eliminate stockout guesswork, optimize inventory allocation, and maximize revenue.

## 📌 Project Overview

Local businesses frequently experience stockouts on high-demand items, turning customers away and losing potential revenue. This project simulates a real-world consultancy scenario using an AI-generated dataset tailored to a specific neighborhood business's operational reality. By implementing a clean data pipeline, the analysis identifies seasonal demand spikes and provides actionable inventory reallocation strategies.

## 🚀 Key Insights & Business Impact

- **September Demand Surge:** Peak market demand occurs heavily in September, showing the highest variance between customer demand and actual sales quantities.
- **The Stockout Gap:** September represents the highest lost-revenue potential due to frequent stockouts.
- **April Surplus Efficiency:** April achieved a 0% stockout rate, identifying it as a slower, over-provisioned month.
- **Actionable Recommendation:** **Reallocate inventory capital.** Dynamically reduce restocking quantities in slow months (like April) and shift that inventory capacity to high-demand periods (like September). This optimizes cash flow without increasing overall capital expenditure.

## 🛠️ Tech Stack & Libraries

- **Language:** Python 3.x
- **Data Manipulation:** Pandas
- **Data Visualization:** Matplotlib

## 📊 Data Structure

The pipeline processes a 2025 daily sales ledger featuring the following core columns:

| Column Name | Description |

| `Date` | Daily timestamp of records |
| `Demand Quantity` | Total units requested by customers |
| `Sales Quantity` | Total units successfully sold |
| `Sales` | Total revenue generated |
| `Stockout` | Boolean/Binary indicator of a stockout event |

## ⚙️ Data Pipeline Architecture

The project implements a streamlined, lightweight **Import-Clean-Analyze** pipeline designed for scalability:

1. **Import:** Ingests raw daily transactional CSV logs.
2. **Clean & Sort:** Standardizes date formats, handles missing values, and aggregates data into monthly intervals.
3. **Analyze:** Computes descriptive statistics, tracking the delta between demand and sales.
4. **Visualize:** Generates localized trend charts using Matplotlib to highlight operational bottlenecks.

