# Why Do Some Nigerian Electricity Bands Get Steady Power While Others Don't?
**An Empirical Analysis of Nigeria's 11 DisCos & Benin (BEDC) (2015–2025)**

[![Open In Colab](https://colab.research.google.com/drive/13H9-b3Y3WPXEJtRQPjBuSRJG78fKOFxW#scrollTo=BXhrkGJj1jeg&printMode=true)

## 📌 Project Overview
Since the introduction of Service-Based Tariffs (Bands A–E), electricity supply across Nigeria has become sharply divided—with Band A feeders receiving 20+ hours daily while lower bands experience prolonged outages. 

This project analyzes **11 years of official monthly data (2015–2025)** across all 11 Distribution Companies (DisCos), with a deep-dive case study on **Benin Electricity Distribution Company (BEDC)**, to uncover the financial and operational drivers behind how scarce megawatts are allocated.

---

## 🔍 Key Findings
1. **Metering Strongly Drives Revenue Recovery (`r = 0.88`):** 
   Across all 11 DisCos in 2025, there is a strong positive correlation (**r = 0.88**) between a DisCo's metering rate and the cash it collects per GWh supplied. High-metering DisCos like **Ikeja (83.0%)** and **Eko (78.8%)** collect **₦110M–₦113M per GWh**, whereas poorly metered DisCos like **Kaduna (31.4%)** collect just **₦42.2M per GWh**.
2. **Band A Tariff Reform Nearly Doubled Revenue Efficiency:** 
   Tracking **Benin (BEDC)** from 2015 to 2025 reveals that revenue per GWh remained between ₦12M and ₦45M until the **April 2024 Band A subsidy removal**, after which it surged to **₦70M–₦86.5M per GWh** without a proportional doubling in energy supplied.
3. **The Rationing Incentive (Benin Case Study):** 
   With nearly half of BEDC's customer base still unmetered (**50.8% metering rate in 2025**, ranking 8th of 11 nationally at **₦74.8M/GWh**), supplying scarce power to unmetered low-tariff feeders risks estimated billing defaults. Concentrating supply on metered, cost-reflective Band A feeders guarantees immediate cash flow.

---

## 📊 Visual Highlights

### 1. Metering Coverage vs. Revenue Efficiency Across All 11 DisCos (2025)
![DisCo Metering and Revenue Trend](nigeria_disco_band_analysis_with_trend.png)

### 2. Benin (BEDC) 10-Year Revenue Impact Under Band Policies (2015–2025)
![BEDC 10-Year Trend](bedc_10yr_band_impact.png)

---

## 🗂️ Repository Structure
```text
├── Nigeria_Electricity_Band_Analysis.ipynb   # Main Python analysis & visualization notebook
├── ELECTRICITY DATA 2015-Q4 2025.xlsx        # Raw NBS multi-table Excel dataset
├── nigeria_electricity_clean_2015_2025.csv   # Cleaned, tidy 1,584-row dataset (ready for BI/SQL)
├── nigeria_disco_band_analysis_with_trend.png
├── bedc_10yr_band_impact.png
└── README.md
```

---

## ⚙️ How to Run This Project

### Option 1: Work Directly with the Cleaned CSV (Fastest)
If you want to skip the data-wrangling pipeline and jump straight into analysis, visualization, or **Power BI / Tableau / SQL**, load the pre-cleaned dataset directly:

```python
import pandas as pd

# Point to the local cleaned CSV file in the repository folder
df = pd.read_csv('nigeria_electricity_clean_2015_2025.csv')
df['Date'] = pd.to_datetime(df['Date'])

df.head()
```

### Option 2: Run the Full Wrangling Pipeline from the Raw Excel File
If you want to reproduce the data-cleaning pipeline from scratch using the raw NBS spreadsheet:

1. Download `ELECTRICITY DATA 2015-Q4 2025.xlsx` from this repository (or from the [National Bureau of Statistics Microdata Catalog](https://nigerianstat.gov.ng)).
2. Place the `.xlsx` file in the **same folder** as the Jupyter notebook (or upload it to the `/content/` directory if using Google Colab).
3. Update the `file_path` variable in Cell 1 to point to your local file path:

```python
# If running locally in VS Code / Jupyter (file in the same folder):
file_path = 'ELECTRICITY DATA 2015-Q4 2025.xlsx'

# If running in Google Colab (uploaded to session storage):
# file_path = '/content/ELECTRICITY DATA 2015-Q4 2025.xlsx'

raw = pd.read_excel(file_path, sheet_name=0, header=None)
```

---

## 🛠️ Data Wrangling & Cleaning Methodology
The raw NBS spreadsheet contains 10 stacked wide-format tables on a single sheet. To make it analysis-ready, the pipeline performs:
* **Structural Slicing:** Isolates the 5 monthly tables (`2015-01` to `2025-12`) across all 11 DisCos and national totals.
* **Column Alignment:** Strips embedded annual `TOTAL` summary columns present in the Revenue and Energy sheets to prevent double-counting and misalignment.
* **Reshaping:** Unpivots (`melt`) 132 monthly date columns into a tidy long format (`1,584 rows × 11 columns`).
* **Data Sanitization & Imputation:** Converts non-numeric typos (e.g., `'d'` in Eko May 2015, `'-'` in Kano Nov 2023) to `NaN`, reconstructs single-field missing values algebraically (`Total - Known`), and applies within-DisCo linear interpolation for Kano's November 2023 gap while preserving `Total = Metered + Estimated`.

## ⚠️ Limitations & Data Notes
* **Feeder Granularity:** NBS reports DisCo-wide aggregates rather than feeder-level Band A–E breakdowns; NERC MYTO tariff schedules were used to contextualize the April 2024 structural break.
* **April 2025 Customer Enumeration Drop:** Total customer counts decline sharply in April 2025 (e.g., BEDC drops from 1.46M to 972k) due to NERC-mandated database cleanups of inactive accounts rather than physical grid disconnections.
