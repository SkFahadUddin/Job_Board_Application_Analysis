# Job Board Application Analysis

## Project Overview

An exploratory data analysis project examining student job applications from July to September 2026.

The goal was to identify hiring patterns, understand the relationship between application completion and shortlisting, and compare employer response behaviour for paid and unpaid opportunities.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code

## Dataset

The dataset contains 1,200 application records and 11 columns, covering:

- Application details and dates
- Role categories and work modes
- Monthly stipend information
- Application sources
- Application completion steps
- Shortlisting, interviews and hiring outcomes
- Employer response times

## Analysis & Key Findings

### 1. Hiring Performance by Application Source

Referral had the highest overall hiring rate, with approximately 11 hires per 100 applications.

Search generated the highest application volume (441) and the highest number of hires (25).

The best-performing source varied across role categories.

### 2. Application Completion and Shortlisting

Applicants completing all four application steps had a shortlisting rate of 48.39%, compared with 9.28% among applicants completing fewer steps.

This represents a difference of 39.11 percentage points.

### 3. Paid vs Unpaid Application Response

| Metric | Paid | Unpaid |
|---|---:|---:|
| Average response time | 3.22 days | 7.62 days |
| No-response rate | 13.08% | 29.61% |

Unpaid applications experienced slower responses and a higher no-response rate across all six role categories.

## Visualisation

The project includes a comparison of average first-response time and no-response rates for paid and unpaid applications.

![Paid vs Unpaid Application Response](output/paid_vs_unpaid_response.png)

## Data Cleaning

The following cleaning activities were performed:

- Removed 6 duplicate application records.
- Standardised work-mode categories.
- Converted application dates to datetime format.
- Retained missing source values rather than imputing them.
- Preserved missing response times rather than treating them as zero.
- Investigated response-time outliers and retained valid observations.

## Limitations

- 15 records have missing application-source information.
- 234 records have no recorded first-response time.
- The findings show associations and patterns, not proof of causation.
- The dataset covers only a three-month period.

## Project Structure

- `analysis/` – Jupyter notebooks for the analysis.
- `data/` – Dataset and supporting findings.
- `output/` – Generated visualisations.
- `report/` – Report materials.

## Conclusion

The analysis highlights the importance of application sources, completing application steps, and employer responsiveness. Referral channels performed best overall, applicants completing all steps were more frequently shortlisted, and paid opportunities generally received faster responses.

---

**Note:** This project was completed as a data analysis exercise using Python and Jupyter Notebook.
