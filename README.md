# titanic-exploratory-data-analysis
Exploratory Data Analysis (EDA): Titanic Dataset


Project Overview

This repository contains my submission for Task 5: Exploratory Data Analysis (EDA). The objective of this project is to explore the Titanic passenger dataset using statistical summaries and data visualizations to uncover patterns, trends, correlations, and anomalies affecting passenger survival.

Tools & Libraries Used

• Python 3
• Pandas – Data inspection, cleaning, and summary statistics (.info(), .describe(), .value_counts())
• Matplotlib – Customizing plots, distributions, and layouts
• Seaborn – Statistical visualizations (sns.pairplot(), sns.heatmap(), boxplots, count plots)

Repository Structure

• titanic_eda.ipynb – Jupyter Notebook containing the complete Python code, visualizations, and per-chart observations. (Update filename if yours differs)
• Task5_Titanic_EDA_Report.pdf – Formatted PDF report summarizing the methodology, visual insights, anomalies, and executive findings.
• README.md – Project documentation and overview.

Key Findings

• Gender Was the Strongest Factor: Females had a significantly higher survival rate (74.2%) compared to males (18.9%), reflecting the "women and children first" evacuation protocol.
• Socioeconomic Class Shaped Survival Odds: First-class passengers survived at 63.0%, compared to 47.3% in Second class and 24.2% in Third class.
• Age & Family Structure Mattered: Young children (under age 10) and passengers traveling in small families (2–4 members, 55%–72% survival) fared much better than solo travelers (30.4%) or large families of 5+ members (~16%).
• Data Quality & Anomalies: Cabin has 77.1% missing values and Age has 19.9% missing values. Notable anomalies include $0.00 fares (likely crew or complimentary passes) and shared ticket numbers reflecting group bookings up to $512.33.

How to Run

1. Clone this repository or download titanic_eda.ipynb.
2. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
3. Ensure pandas, matplotlib, and seaborn are installed, then run all cells sequentially.
