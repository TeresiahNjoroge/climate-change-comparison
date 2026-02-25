# Climate Change Comparison: FAOSTAT vs Environment Data

> A data validation and trend analysis project comparing global temperature change across two independent datasets — FAOSTAT (UN FAO) and global climate anomaly records — to assess consistency, identify divergences, and extract reliable climate insights.

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## The Problem

Climate data used in policy and programme decisions often comes from multiple sources — and those sources don't always agree. Organisations relying on a single dataset risk making decisions based on incomplete or unvalidated evidence.

This project asks a practical question: **do FAOSTAT and global environment datasets tell the same story about temperature change?** If they diverge, where and why — and which patterns hold up across both sources?

---

## Objectives

- Validate temperature trend consistency across two independent global data sources
- Identify periods or regions where the datasets diverge significantly
- Explore country-specific and seasonal temperature patterns
- Produce clean, reproducible analysis that can be extended to additional indicators or geographies

---

## The Data Challenge

Working with two independent climate datasets introduced several analytical challenges:

- **Different temporal resolutions** — FAOSTAT reports annual temperature anomalies while the environment dataset uses monthly readings, requiring aggregation and alignment before comparison
- **Inconsistent country identifiers** — FAOSTAT uses country names while the environment dataset uses ISO codes, requiring a mapping layer to merge correctly
- **Missing and incomplete records** — certain country-year combinations were absent in one dataset but present in the other, requiring explicit handling rather than silent dropping
- **Baseline differences** — the two datasets use different reference periods for calculating temperature anomalies, making direct comparison non-trivial

Each challenge was addressed explicitly in the analysis pipeline rather than worked around, ensuring the findings are reproducible and auditable.

---

## Project Structure

```
CLIMATE_CHANGE_COMPARISON/
|
|-- 01 Data/
|   |-- raw/                                      # Original unmodified source files
|   |   |-- FAOSTAT_data_1-10-2022.csv
|   |   |-- FAOSTAT_data_11-24-2020.csv
|   |   |-- FAOSTAT_data_en_11-1-2024.csv
|   |   |-- Environment_Temperature_change_E_All.csv
|   |
|   |-- cleaned/                                  # Processed, analysis-ready files
|       |-- cleaned_faostat_single_months.csv
|       |-- cleaned_temperature_change.csv
|
|-- 02 Notebooks/
|   |-- Faostat_data.ipynb                        # FAOSTAT cleaning & exploration
|   |-- Environmental_change.ipynb                # Environment dataset cleaning
|   |-- climate_combined_analysis.ipynb           # Cross-source comparison & findings
|
|-- Images/
|   |-- output1.png                               # Global temperature trend
|   |-- output2.png                               # Kenya: FAOSTAT vs Environment
|
|-- README.md
|-- requirements.txt
```

### Analysis Steps:
1. **Data ingestion & audit** — loaded both sources, profiled structure, identified gaps and inconsistencies
2. **Cleaning & standardization** — aligned temporal resolution, standardized country identifiers, handled missing values explicitly
3. **Cross-source validation** — compared temperature anomaly trends across both datasets at global and country level
4. **Trend analysis** — identified long-term warming patterns, seasonal variation, and regional outliers
5. **Visualization** — produced reproducible charts documenting findings clearly for both technical and non-technical audiences

---

## Key Findings

- Both datasets confirm a **consistent long-term warming trend** globally, validating their use for policy-level reporting despite methodological differences
- **Divergences exist at country level** — particularly for data-sparse regions in Central Africa, where FAOSTAT and environment records show notable differences, likely driven by station coverage gaps
- **Kenya** shows strong agreement between both sources, with a clear upward temperature trend from the 1960s, accelerating post-2000
- Seasonal patterns reveal that warming is **not uniform across months** — certain quarters show higher anomalies, which has implications for agricultural and climate adaptation planning

---

## Sample Visualizations

### Global Average Temperature Trend
![Global Temperature Trend](Images/output1.png)

### Kenya: FAOSTAT vs Environment Dataset Comparison
![Kenya Trend](Images/output2.png)

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/TeresiahNjoroge/climate-change-comparison.git
cd climate-change-comparison

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run notebooks in order:
# 1. Faostat_data.ipynb
# 2. Environmental_change.ipynb
# 3. climate_combined_analysis.ipynb
```

---

## Why This Project Matters

Climate data validation is a foundational skill in development and sustainability work. Organisations like the African Union, World Bank, and UNEP rely on multi-source data to track progress against continental frameworks. This project demonstrates the ability to work critically with real-world datasets — not just technically, but analytically — asking whether the data is trustworthy before drawing conclusions from it.

---

## Author

**Teresiah Njoroge** — Data Analyst | Nairobi, Kenya

- GitHub: [github.com/TeresiahNjoroge](https://github.com/TeresiahNjoroge)
- LinkedIn: [linkedin.com/in/teresiah-njoroge](https://linkedin.com/in/teresiah-njoroge)
