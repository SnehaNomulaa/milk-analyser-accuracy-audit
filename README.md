# Milk Analyser Accuracy Audit

## Project Overview

An end-to-end data analytics project completed as part of Task 3
of the Torodo by Workora Data Analytics Internship.

This project evaluates the measurement accuracy of 14 milk
analysers, identifies equipment faults, estimates their
financial impact and recommends corrective actions.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Google Sheets
- Git and GitHub

## Project Workflow

1. Exploratory Data Analysis
2. Data Cleaning and Preprocessing
3. Sample Eligibility Validation
4. FAT and SNF Measurement Accuracy Analysis
5. Analyser Performance Classification
6. Weekly Trend Analysis
7. Financial Impact Estimation
8. Early Warning and Fault Detection
9. Corrective Recommendations

## Key Findings

| Metric | Result |
|---|---:|
| Total Milk Samples | 2,856 |
| Analysers Audited | 14 |
| PASS | 11 |
| WATCH | 1 |
| FAIL | 2 |
| Eligible FAT Measurements | 2,484 |
| Eligible SNF Measurements | 2,691 |
| Estimated Underpayment | ₹2,47,047.42 |
| Estimated Overpayment | ₹2,58,171.32 |
| Gross Financial Impact | ₹5,05,218.73 |
| Net Overpayment | ₹11,123.90 |

## Analyser Insights

### A05 – Hirvali
- Classified as FAIL.
- Buffalo FAT under-reading following a firmware update.
- Estimated underpayment of ₹1,87,282.92.

### A09 – Nandwal
- Classified as WATCH.
- Inconsistent FAT and SNF readings.
- Accuracy improved after maintenance on 24 October 2026.
- Estimated net underpayment of ₹56,131.26.

### A12 – Savargaon Tarf
- Classified as FAIL.
- Increasing positive SNF bias associated with delayed calibration.
- Estimated overpayment of ₹2,54,538.07.

## Google Sheets Dashboard

The dashboard consists of six analytical sheets:

1. Analyser Scorecard
2. Weekly Accuracy Analysis
3. Payment Impact
4. Data Exclusions
5. Early Warning Analysis
6. Key Findings & Recommendations

## Project Structure

```text
milk-analyser-accuracy-audit/
├── datasets/
├── outputs/
├── reports/
├── visualizations/
├── Milk_Analyser_Accuracy_Audit.ipynb
├── requirements.txt
└── README.md
```

## Project Resources

- [Google Colab Notebook](https://colab.research.google.com/drive/1lJB8MukDWQjUhVjSm2khI5xKBTzTiwkv?usp=sharing)

- [Google Sheets Dashboard](https://docs.google.com/spreadsheets/d/1sIoOax7hF4wTHRbLIyIfV7ORdTMWNOrP60o0XGwIJRM/edit?usp=sharing)

- [Final Audit Report (PDF)](reports/Milk_Analyser_Audit_Report.pdf)

## How to Run

1. Open the notebook in Google Colab.
2. Upload the required CSV files from the datasets folder.
3. Obtain any additional template files from the original task kit.
4. Run the notebook cells sequentially.
5. Review the generated tables, statistical results and visualizations.

## Corrective Recommendations

- Recalibrate faulty milk analysers.
- Verify firmware updates and calibration settings.
- Implement weekly analyser accuracy monitoring.
- Strengthen laboratory quality control procedures.
- Reconcile affected payment records.
- Schedule preventive equipment maintenance.

## Limitations

The dataset is synthetic and intended for educational analysis.

Financial impacts are estimates rather than verified individual
farmer payments.

The final audit report uses a test-week early warning rule,
which differs from the initial collection-week alert method
implemented in the notebook.

## Data Source

Synthetic educational datasets provided by Torodo by Workora.

## Author

**Sneha Nomula**

Computer Science Engineering

Specialization: Artificial Intelligence and Machine Learning