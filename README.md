# Gym Performance Data Analysis

This project is a case study completed using the Google Data Analytics framework to analyze a 200-day personal fitness dataset. The goal of the analysis was to explore how daily nutrition and activity habits, including calorie intake, protein intake, steps walked, and workout duration, were associated with changes in weight over time.

## Business Question
What daily fitness and nutrition habits appear to have the strongest relationship with weight over time?

## Dataset
The dataset used in this project is a public Kaggle dataset containing 200 days of fitness tracking data, including:
- Calorie intake
- Protein intake
- Weight (kg)
- Steps walked
- Workout duration

Source: [link](https://www.kaggle.com/datasets/rishabhagarwal997889/gym-progress-tracking-dataset-200-days)

## Tools Used
- R
- R Markdown
- tidyverse
- lubridate
- ggplot2
- patchwork

## Process
The dataset was imported into R and prepared for analysis by creating time-based variables such as weeks, months, and 100-day intervals. Weekly and monthly averages were calculated to reduce day-to-day noise and make long-term trends easier to interpret. Additional groupings, such as high-step and low-step days, were also created to support comparisons.

## Analysis
The analysis focused on identifying relationships between fitness variables and weight over time. Scatterplots, smoothed trend plots, grouped summary tables, boxplots, and monthly trend lines were used to examine the data from multiple perspectives.

## Key Findings
- No single variable showed a strong relationship with weight over time.
- Weekly average calories, steps, and workout time all showed weak relationships with weekly average weight.
- Weight remained relatively stable across the 200-day period.
- The first 100 days and second 100 days showed no major differences in overall averages.
- Monthly average weight also remained fairly consistent, aside from a small temporary increase.

## Conclusion
This analysis suggests that weight change is influenced by multiple factors rather than one habit alone. It also shows that weekly and monthly averages are more useful than daily values for identifying broader patterns in personal fitness data.

## Files
- `Gym Performance Google Cert.Rmd` – R Markdown notebook containing the full analysis
- `Gym Performance Google Cert.html` – rendered report
- `Gym_Progress_Dataset.csv` – dataset used for the case study
