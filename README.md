# revenue-2019-2023
This project analyses Kenya  revenue collection trends from 2019 to 2023. The goal was to explore how different tax types performed over time, understand the impact of COVID-19 on collections, and identify seasonal patterns in monthly revenue data.

This is a portfolio project built as part of my data science training after GoMyCode Kenya.


Dataset


Source: Simulated dataset inspired by publicly available KRA annual reports and Kenya government fiscal data
Period: January 2019 — December 2023
Rows: 360
Columns: Year, Month, Tax Type, Amount Collected (KES), Target (KES), Performance Rate, Amount in Billions


Tax types included:


PAYE (Pay As You Earn)
VAT (Value Added Tax)
Corporate Tax
Excise Duty
Import Duty
Withholding Tax



Tools & Libraries


Python 3
Pandas
Matplotlib
Seaborn
Google Colab



Project Structure

revenue-analysis/

revenue_2019_2023.csv       # Dataset used for analysis
revenue_analysis_2019-2023.ipynb      # Main analysis notebook
README.md                       # Project documentation


Key Findings

1. Strong Growth Disrupted by COVID-19

Total KRA revenue grew from KES 1,745 billion in 2019 to KES 2,068 billion
in 2023; an overall increase of 18.5%. However, 2020 recorded a sharp
decline of KES 361 billion (20.7%) due to the economic impact of COVID-19.
Recovery began in 2021 and surpassed pre-COVID levels by 2022.

2. PAYE and VAT Dominate Collections

PAYE is the largest contributor at KES 2,795 billion over five years,
followed by VAT at KES 2,295 billion. Together they account for over 55%
of all revenue collected. Withholding Tax is the smallest contributor
at KES 638 billion.

3. KRA Consistently Misses Its Targets

The average performance rate across all years ranged between 90.5% and
91.3%; meaning KRA collected between 90 and 91 cents for every shilling
targeted. While consistent, this suggests targets may be set aspirationally
rather than based on realistic collection capacity.

4. June and December Are Peak Collection Months

The monthly heatmap reveals June as the strongest collection month —
peaking at KES 240 billion in 2022 wich is driven by end-of-financial-year
settlements. December follows as the second strongest month due to
increased consumer spending. April and February are consistently the
weakest months across all years.

5. COVID-19 Hit Hardest Between April and June 2020

June 2020 collected only KES 106 billion compared to KES 240 billion
in 2022 there's a difference of KES 134 billion in a single month. The heatmap
clearly shows 2020 as the lightest row, with the most severe dip
concentrated in Q2 2020.


Visualizations

The notebook includes the following charts:


Line Chart — Total revenue collection trend (2019–2023)
Bar Chart — Total revenue by tax type
Highlighted Bar Chart — COVID-19 impact on 2020 collections
Heatmap — Monthly revenue patterns by year



How to Run


Clone or download this repository
Open revenue 2019-2023 Google Colab
Run all cells from top to bottom


No additional installations required since all libraries used are pre-installed in Google Colab.


Author

Jaydee Mwangi
Data Science  | GoMyCode Kenya
GitHub: jaydeekageni-sudo
LinkedIn: Jaydee Mwangi


Disclaimer

The dataset used in this project is simulated and inspired by publicly
available KRA annual reports. It is intended purely for educational and
portfolio purposes and does not represent official KRA data.
