# Clinical Trial Data Analysis and Management

## Project Overview

An end-to-end clinical data management and analytics
portfolio project using synthetic data from 1,000
simulated clinical trial participants across five
study sites.

## Objectives

- Clinical data cleaning and validation
- Data discrepancy identification and query resolution
- Data correction audit logging
- Patient demographic analysis
- Adverse event analysis
- Statistical analysis
- SQL-based clinical reporting
- SDTM-inspired data standardization
- Interactive dashboard development

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- SQLite and SQL
- Plotly
- Google Colab

## Data Quality Results

| Metric | Result |
|---|---:|
| Raw records | 1,010 |
| Unique participants | 1,000 |
| Missing values identified | 70 |
| Duplicate records removed | 10 |
| Invalid age values | 3 |
| Inconsistent treatment labels | 2 |
| Clinical data queries resolved | 75 |
| Remaining detected validation errors | 0 |

## Clinical Trial Summary

| Metric | Investigational | Placebo |
|---|---:|---:|
| Participants | 494 | 506 |
| Completed | 404 | 399 |
| Completion rate | 81.78% | 78.85% |
| Adverse events reported by participants | 135 | 125 |
| Adverse event rate | 27.33% | 24.70% |

Overall study completion rate: 80.3%.

## Demographic Dashboard

![Demographic Dashboard](visualizations/demographic_dashboard.png)

## Adverse Event Analysis

![Adverse Event Analysis](visualizations/adverse_event_analysis.png)

## Interactive Dashboard

Download the HTML dashboard and open it in your browser.

[Clinical Trial Analytics Dashboard](visualizations/clinical_trial_dashboard.html)

## SQL Database

The SQLite database contains three tables:

- patients
- clinical_queries
- audit_log

The notebook demonstrates SQL aggregation,
conditional calculations, grouping and JOIN operations.

## Project Structure

- data/ : Raw, cleaned and standardized datasets
- reports/ : Clinical queries, audit logs and summaries
- database/ : SQLite clinical trial database
- visualizations/ : Charts and interactive dashboard
- requirements.txt : Python dependencies

## How to Run

1. Open the Jupyter notebook in Google Colab.
2. Install the required Python libraries.
3. Execute the notebook cells sequentially.

## Limitations

All patient records are artificially generated.

This project is intended for educational purposes.
It does not establish actual drug efficacy or safety.
The SDTM-inspired datasets are simplified educational
examples, not regulatory submission-ready datasets.

## Author

Divya Dharani J

B.Tech Bioinformatics, SASTRA Deemed University

Developed as an AI-assisted personal portfolio project
to practise clinical data management and analytics.
