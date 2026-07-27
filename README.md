# Data Professional Survey Breakdown | Power BI Dashboard

![Dashboard Preview](dashboard%20Preview.png)

## 📌 Project Overview
This project presents an end-to-end interactive **Power BI Dashboard** analyzing real-world survey responses collected from over **630 data professionals** globally. The dataset captures key insights regarding data industry job roles, average compensation, primary programming languages, career transition difficulty, and personal satisfaction metrics (salary and work-life balance).

This project was built as part of the guided Power BI portfolio series by **Alex The Analyst**. It demonstrates core business intelligence workflows including raw data extraction, data cleaning and transformation using **Power Query Editor**, custom calculated measures, data modeling, and user-centric visual layout design.

---

## 🚀 Interactive Dashboard Key Metrics & Highlights

* **Total Survey Respondents:** **630** data professionals across multiple roles and experience levels.
* **Average Respondent Age:** **29.87 years old**.
* **Salary Satisfaction Score:** **4.27 / 10** (indicating a moderate to lower satisfaction level with compensation).
* **Work-Life Balance Score:** **5.74 / 10** (reflecting a slightly above-average satisfaction with work-life balance).

---

## 📊 Key Visualizations & Business Insights

1. **Countries of Survey Takers (Tree Map):**
   * **Insights:** Highlights geographical distribution, with the **United States** and **India** representing the vast majority of respondents, followed by the **United Kingdom**, **Canada**, and other countries.
   * **Dynamic Filtering:** Selecting a specific country updates salary, role distribution, and satisfaction metrics across the entire dashboard.

2. **Average Salary by Job Title (Horizontal Stacked Bar Chart):**
   * **Insights:** Breaks down compensation across core data roles:
     * **Data Scientist:** ~$93,000 / year (highest average salary)
     * **Data Engineer:** ~$65,000 / year
     * **Data Architect:** ~$63,000 / year
     * **Data Analyst:** ~$55,000 / year
     * **Database Developer:** ~$38,000 / year

3. **Favorite Programming Language (Stacked Column Chart):**
   * **Insights:** **Python** is by far the most preferred programming language among data professionals (~400+ votes), followed by **R**, **C/C++**, **JavaScript**, and **Java**. The visual is segmented by job title to showcase language popularity per role.

4. **Difficulty to Break into Data (Donut Chart):**
   * **Insights:** Analyzes respondent sentiment on entering the data field:
     * **Difficult:** 43.21% (156 respondents)
     * **Easy:** 37.12% (134 respondents)
     * **Very Difficult:** 12.19% (44 respondents)
     * **Very Easy:** 7.48% (27 respondents)
   * Over **55%** of respondents reported finding it either difficult or very difficult to break into the industry.

5. **Happiness Gauges (Salary vs. Work-Life Balance):**
   * **Insights:** Comparative gauge indicators measuring survey satisfaction on a scale from 0 to 10.

---

## 🛠️ Data Cleaning & ETL Process (Power Query)

The raw CSV survey data required multi-step transformation within **Power Query Editor** before visualization:

1. **Column Removal & Noise Reduction:**
   * Filtered out administrative columns (e.g., submission timestamps, email addresses, browser identifiers) to streamline data structure.
2. **Text Normalization & Delimiter Splitting:**
   * **Job Title Column:** Split text using custom parenthesis delimiters `(` to separate standardized core titles from free-text `Other` entries.
   * **Programming Language Column:** Split using colon `:` delimiters to clean free-text survey inputs.
3. **Salary Range Processing & Numeric Conversion:**
   * Raw salary values were originally formatted as text ranges (e.g., `$106k - $125k`).
   * Used digit/non-digit splitting and character replacement (removing `k`, `-`, `+`) to extract numerical lower and upper bounds.
   * Constructed a custom **Average Salary** calculated column:
     $$	ext{Average Salary} = rac{	ext{Min Salary} + 	ext{Max Salary}}{2}$$
   * Converted data types to whole numeric formats to enable aggregation functions (SUM, AVERAGE).

---

## 🎨 Design & Visual Polish

* **Color Palette:** Professional navy and slate blue primary palette with color-coded sentiment rings (red/orange/yellow/blue gradient for difficulty metrics).
* **Typography & Hierarchy:** High-level KPI cards at the top right for instant executive glanceability.
* **Interactivity:** Cross-filtering enabled across all visuals (e.g., clicking on a job title updates programming language preferences and salary satisfaction).
