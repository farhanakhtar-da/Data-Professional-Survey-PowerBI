# 📊 Data Professional Survey Breakdown — Power BI Dashboard

## 📌 Project Overview
This project analyzes global survey responses from **381 data professionals** using **Microsoft Power BI** to uncover insights into compensation, career transition difficulty, preferred programming languages, and workplace satisfaction across different roles and countries.

---

## 🛠️ Tools & Technologies Used
* **Microsoft Power BI Desktop:** Data modeling, DAX measures, and interactive report building
* **Power Query Editor:** Data cleaning, transformation, column splitting, and standardization
* **Microsoft Excel:** Raw survey dataset (`Power BI - Final Project.xlsx`).

---

## 🧹 Data Cleaning & Transformation (Power Query)
Using Power Query Editor, the raw survey data was cleaned and structured for accurate visualization.
* **Removed Irrelevant Columns:** Dropped unused metadata and redundant split columns to streamline the data model.
* **Standardized Multi-Select Text Fields:** Split composite survey answers by delimiters and characters (e.g., Job Titles, Programming Languages, and Country responses) and grouped miscellaneous entries into an `"Other"` category.
* **Salary Normalization:** Extracted minimum and maximum salary ranges from text strings and created custom columns to compute a clean numeric **Average Salary** for each respondent.
* **Data Type & Value Formatting:** Replaced inconsistent text values, promoted headers, and enforced accurate numeric and text data types across columns.

![Power Query Applied Steps](power_query.png)

---

## 📈 Dashboard Highlights & Key Insights
The interactive report (`P9_FINALPROJECT.pbix`) features KPI cards, a treemap, bar/column charts, a donut chart, and gauge visuals:
* **Respondent Demographics:** Total survey count of **381** respondents with an average age of **29.69 years**, predominantly based in the **United States**, **India**, **United Kingdom**, and **Canada**.
* **Average Salary by Job Title:** **Data Scientists** lead in average compensation, followed by **Data Engineers**, **Data Architects**, and **Data Analysts**.
* **Favorite Programming Language:** **Python** is the most preferred programming language across all roles (especially among Data Analysts and Data Scientists), followed by **R** and **C/C++**.
* **Difficulty to Break Into Data:** Nearly **42%** of respondents rated breaking into the data field as **Neither easy nor difficult**, while roughly **25%** found it **Difficult** and **21%** found it **Easy**.
* **Workplace Satisfaction:** Overall **Happiness with Work/Life Balance** scored **6.00 / 10**, whereas **Happiness with Salary** scored lower at **4.49 / 10**.

![Data Professional Survey Dashboard](dashboard.png)

---

## 📂 Repository Structure
* `P9_FINALPROJECT.pbix` — Complete Power BI Desktop report and data model.
* `Power BI - Final Project.xlsx` — Raw Excel survey dataset.
* `dashboard.png.png` — Final Power BI dashboard report view.
* `power_query.png.png` — Power Query Editor data transformation steps.
* `README.md` — Project documentation.

---

## 🚀 How to Use
1. Download `P9_FINALPROJECT.pbix` and `Power BI - Final Project.xlsx` from this repository.
2. Open `P9_FINALPROJECT.pbix` in **Microsoft Power BI Desktop**.
3. *(Optional)* If refreshing the dataset locally, update the Excel file path under **Home > Transform data > Data source settings**.
