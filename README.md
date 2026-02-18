# Excel-Data-Analytics-Dashboard
Bike Buyers Demographic Dashboard - comprehensive analysis of bike buyer demographics using Excel data analytics
# 🚲 End-to-End Data Analytics Project: Bike Sales Dashboard

## 📌 Project Overview
This project involves a full-cycle data analysis of a dataset containing details of 1000+ bike buyers. The goal was to analyze customer demographics (Income, Commute, Age, Education) and determine the key factors influencing the decision to purchase a bike.

The final output is an interactive **Excel Dashboard** that allows stakeholders to filter data dynamically using slicers.

## 🛠️ Process & Methodology

### 1. Data Cleaning & Standardization
* **Duplicate Removal:** Identified and removed 26 duplicate records to ensure data integrity.
* **Standardization:** Corrected inconsistent values (e.g., changing 'M'/'S' to 'Married'/'Single' and 'F'/'M' to 'Female'/'Male') using Find & Replace for better readability.
* **Currency formatting:** Standardized income columns to currency format (USD).

### 2. Data Processing (Feature Engineering)
* **Age Brackets:** Created a new column to categorize customers into age groups (`Adolescent`, `Middle Age`, `Old`) using **Nested IF Statements** to simplify demographic analysis.
* **Commute Distance:** Cleaned and standardized text values (e.g., "10+ Miles") to ensure proper sorting in visualizations.

### 3. Data Visualization & Dashboarding
* **Pivot Tables:** Created aggregated summaries for Income per Gender, Commute Distance, and Age Brackets.
* **Charts:** Built Bar Charts and Line Graphs to visualize trends.
* **Interactive Dashboard:** Assembled a single-view dashboard with **Slicers** for Marital Status, Region, and Education, enabling dynamic filtering.

## 📊 Key Insights
* **Income Impact:** Males generally have a higher average income than females in this dataset, and higher income correlates with a higher likelihood of purchasing a bike.
* **Commute Distance:** Customers with shorter commutes (0-1 Miles) are more likely to buy bikes compared to those with long commutes (10+ Miles).
* **Age Demographics:** The "Middle Age" bracket (31-54) is the most active purchasing group.

## 🧰 Tools Used
* **Microsoft Excel:** Data Cleaning, Formulas (Nested IF), Pivot Tables, Pivot Charts, Slicers.

---
*Based on the "Alex The Analyst" Bootcamp Project.*
