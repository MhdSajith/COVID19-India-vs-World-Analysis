# COVID-19 Impact Analysis: India vs the World

## Problem Statement
Find which countries were hit hardest by COVID-19, how India's waves
looked, and whether vaccination level was linked to deaths.

## Dataset
Our World in Data (OWID) COVID-19 compact dataset.
Link: https://catalog.ourworldindata.org/garden/covid/latest/compact/compact.csv
Data credit: Our World in Data. Please check their page for the licence terms.

## Tools Used
Python (Pandas), SQL (DuckDB) in Google Colab, Power BI

## Workflow
1. Load and inspect the data
2. Clean the data (remove duplicates, fix dates, remove group rows)
3. SQL analysis (GROUP BY, CASE WHEN, window functions, LAG)
4. Build a 4-page Power BI dashboard
5. Insights and recommendations

## Dashboard
<a href="images/page1_global.png">
  <img src="images/page1_global.png" width="450" alt="Global Overview">
</a>
<a href="images/page2_india.png">
  <img src="images/page2_india.png" width="450" alt="India Trend">
</a>

<a href="images/page3_comparison.png">
  <img src="images/page3_comparison.png" width="450" alt="Country Comparison">
</a>
<a href="images/page4_vaccination.png">
  <img src="images/page4_vaccination.png" width="450" alt="Vaccination vs Deaths">
</a>

## Key Findings
- About 772 million cases and 7.0 million deaths across the countries
  analysed (death rate 0.90%).
- India had three waves. The second was the biggest, peaking at about
  414 thousand cases on 7 May 2021.
- Across 125 countries there was no clear link between vaccination
  level and deaths per million.
- <add your Page 3 finding>

## Limitations
- Countries counted cases and deaths differently.
- Only countries with more than 100,000 cases are included.
- The vaccination chart shows a relationship, not cause.

## Recommendations
- Keep strong reporting and testing systems.
- Plan hospital capacity for sudden peaks.
- Compare countries per million people.

## How to Run
Open the notebook in Google Colab and run all cells.
Open dashboard/COVID19_Dashboard.pbix in Power BI Desktop (Windows).

## Author
Mohamed Sajith | linkedin.com/in/mohamed-sajith-3a747b3a5
