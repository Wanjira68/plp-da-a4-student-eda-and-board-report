# plp-da-a4-student-eda-and-board-report
## Project Overview

This repository contains two data analytics projects completed for the PLP Data Analytics Week 4 assignment.

1. **Student Performance EDA:** Explores student academic performance, study hours, attendance and school type.
2. **Duka Electronics Board Report:** Analyses sales performance from January to June 2026 and presents business insights through charts and an interactive dashboard.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Looker Studio

## How to Run the Projects

1. Clone or download this repository.
2. Install the required libraries using:

   `pip install -r requirements.txt`

3. Open `student_eda.ipynb` in Google Colab or Jupyter Notebook.
4. Run the notebook cells from top to bottom.
5. Open `board_report.ipynb` and run its cells from top to bottom.

## Five Key Student EDA Insights

1. 56.1% of students are in the Meeting performance band.
2. 35.6% of students are in the Exceeding performance band.
3. 8.3% of students are in the At Risk performance band.
4. Private school students have an average score of 76.01, compared with 70.46 for public school students.
5. Study hours have a positive relationship with average scores, with a correlation of 0.70.

## Duka Electronics Sales Insights

- Total revenue was KES 71,792,500 across 1,000 orders.
- April recorded the highest monthly revenue.
- Laptops generated the highest product revenue.
- Nairobi was the leading branch.
- In-store sales contributed the largest share of revenue.

## Board Summary

Duka Electronics generated KES 71.79 million in revenue from 1,000 orders between January and June 2026. Laptops were the strongest product category, Nairobi was the leading branch, and in-store transactions contributed the largest share of revenue. Monthly revenue peaked in April before declining in May and June. Weekday sales also exceeded weekend sales. Management should protect strong laptop and Nairobi performance, investigate the decline after April, support lower-performing branches, and test targeted weekend promotions. These actions could help strengthen revenue performance and improve sales across the business.

## Dashboard

[Open the Duka Electronics Looker Studio Dashboard](https://datastudio.google.com/reporting/46245e9c-15fe-4ae2-a571-5cc80b69942a)

See `dashboard.md` for dashboard screenshots.

## Limitations

The student and Duka datasets are simulated. The analysis identifies patterns and relationships but does not establish causation. The Duka analysis covers only six months and does not include costs or profit margins.

## Repository Contents

- `student_eda.ipynb`
- `board_report.ipynb`
- `generate_data.py`
- `requirements.txt`
- `figures/`
- `reports/`
- `dashboard.md`
## One-Page Board Report

![Duka Electronics Board Report](duka_board_report.png)
