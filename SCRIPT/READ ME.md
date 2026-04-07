# TB Programmatic Analysis in Rwanda (2023–2024)

**Machine Learning for Epidemiology, Treatment Outcomes, and a Smart Decision Support System**

[![Report PDF](https://img.shields.io/badge/Report-PDF-red?logo=adobeacrobatreader)](TB_Rwanda_Analysis_Report.pdf)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)](latex/main.tex)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9+-blue?logo=python)](https://www.python.org/)
[![LightGBM](https://img.shields.io/badge/LightGBM-3.3.5-green)](https://lightgbm.readthedocs.io/)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Findings at a Glance](#key-findings-at-a-glance)
3. [Data & Methods](#data--methods)
   - [Data Cleaning](#data-cleaning)
   - [Machine Learning Models](#machine-learning-models)
   - [Geospatial & Delay Clustering](#geospatial--delay-clustering)
4. [TB Smart Decision Support System (TB‑SDSS)](#tb-smart-decision-support-system-tb-sdss)
5. [Repository Structure](#repository-structure)
6. [How to Reproduce the Analysis](#how-to-reproduce-the-analysis)
7. [Dependencies](#dependencies)
8. [Citation](#citation)
9. [License](#license)
10. [Acknowledgements](#acknowledgements)

---

## Project Overview

Tuberculosis remains a leading cause of infectious disease mortality in low‑ and middle‑income countries. This project presents a **deep, data‑driven analysis** of 8,540 TB cases notified in Rwanda between 2023 and 2024. The work was carried out during an internship at **African Quantitative Service** and combines:

- **Epidemiological profiling** (age/sex, seasonality, geographic distribution)
- **Clinical & diagnostic evaluation** (bacteriological confirmation, drug resistance, diagnostic cascade)
- **Treatment outcome analysis** (success, death, LTFU) and **high‑risk groups** (prisoners, HIV+, household contacts)
- **Contact tracing & TB preventive treatment (TPT)** cascade
- **Machine learning models** to predict death, loss to follow‑up (LTFU), and HIV co‑infection (LightGBM, SHAP, SMOTE)
- **District‑level clustering** (PCA) identifying high‑mortality areas
- **Diagnostic delay clustering** to improve early detection
- **Blueprint for an intelligent TB Smart Decision Support System (TB‑SDSS)** – a real‑time dashboard with automated ETL, risk scoring, early warnings, and WHO‑compliant reporting.

The final output is a **19‑page professional report** (PDF) written in LaTeX, plus all source code and notebooks.

> **Data privacy note:** Raw patient‑level data are **not** included in this repository. Only aggregated, anonymised results and synthetic data structures are provided. To obtain the real data, please contact the Rwanda Biomedical Centre (RBC).

---

## Key Findings at a Glance

| Metric | Value |
|--------|-------|
| **Total cases (2023–2024)** | 8,540 |
| **Male / Female** | 73.5% / 26.5% |
| **Median age (years)** | 36.0 |
| **Bacteriologically confirmed** | 72.6% |
| **Pulmonary TB** | 85.3% |
| **Drug‑resistant TB (DR‑TB)** | 1.1% |
| **Treatment success (cured+completed)** | **30.9%** (WHO target ≥90%) |
| **Unknown outcomes** | 45.2% |
| **Mortality** | 4.7% |
| **Loss to follow‑up (LTFU)** | 1.9% |
| **Prisoners** (% of cases, success rate) | 15.3%, 36.8% |
| **HIV‑positive** (% of cases, success rate, mortality) | 13.6%, 26.1%, 10.4% |
| **TPT coverage – under‑5 contacts** | 93.4% |
| **TPT coverage – adult contacts (≥5 years)** | **6.9%** (major gap) |

### Machine Learning Performance (LightGBM)

| Outcome | AUC | F1 | Top SHAP features |
|---------|-----|----|--------------------|
| Death | 0.794 | 0.257 | age, BMI at start, weight, height, referral, CHW follow‑up |
| LTFU | 0.724 | 0.169 | age, BMI, height, month, weight |
| HIV co‑infection | 0.717 | 0.344 | age, sex, CHW follow‑up, DST result, bacteriological confirmation |

### District Clusters (PCA)

| Cluster | Patients/district | Mortality (%) | LTFU (%) | HIV (%) | DR (%) |
|---------|------------------|--------------|----------|---------|--------|
| 0 | 767 | 3.71 | 2.24 | 14.61 | 1.56 |
| 1 | 203 | 3.91 | 1.21 | 11.27 | 0.80 |
| **2** | **167** | **8.16** | 1.80 | 13.86 | 0.30 |

> **Cluster 2** has a mortality rate **twice** the average – priority for intervention.

---

## Data & Methods

### Data Cleaning

- **Original dataset:** 8,549 rows × 96 columns.
- **Removed** 9 records with implausible years (1971,1990,1997,2021,2022) – DOB errors or pre‑programme entries.
- **Imputed** missing `date_treatment_start` using `date_notified` (same‑day initiation proxy).
- **Standardised** age groups: 0–4,5–14,15–24,25–34,35–44,45–54,55–64,65+.
- **Filled** missing year/month/quarter (20.7%) from `date_xpert_collected`.

### Machine Learning Models

- **Algorithms tested:** Random Forest, LightGBM, XGBoost.
- **Best model:** LightGBM for all three outcomes.
- **Class imbalance handling:** SMOTE for HIV prediction.
- **Interpretability:** SHAP summary plots, odds ratios from logistic regression.
- **Validation:** 5‑fold cross‑validation.

### Geospatial & Delay Clustering

- **District clusters** – PCA on case counts, mortality, LTFU, HIV%, DR%.
- **Diagnostic delay clusters** – PCA on `dnt` (days to diagnosis), month, age, BMI, confirmation status, site, WHO category.

---

## TB Smart Decision Support System (TB‑SDSS)

Building on the retrospective analysis, we are developing an **intelligent, real‑time dashboard** to automate TB program monitoring. The system is designed for:

- **National officers** – full data, all districts, alerts
- **District officers** – upload data, view district‑level KPIs
- **Clinicians** – individual patient risk scores
- **Administrators** – user management

### Automated Pipeline

1. **Data upload** – CSV/Excel validation and cleaning.
2. **Analytics engine** – recalculates KPIs (mortality, LTFU, success, trends, HIV/DR rates).
3. **ML risk scoring** – assigns death/LTFU/HIV risk scores (0–1) to each patient.
4. **Early warning alerts** – hourly checks for spikes (cases +50%, mortality >8%, LTFU >5%, rising DR‑TB) → email notifications.
5. **Automated reporting** – weekly/monthly/quarterly PDF/Excel reports (WHO format).
6. **Unified dashboard** – role‑based views, maps, alerts, high‑risk lists.

### Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js |
| Backend API | FastAPI (Python) + JWT |
| Database | PostgreSQL + Redis (caching) |
| ETL | Pandas / Pydantic |
| ML models | LightGBM (ONNX/Pickle) |
| Scheduling | Celery Beat |
| Notifications | SMTP (email) |
| Reporting | ReportLab (PDF), openpyxl (Excel) |

*The TB‑SDSS is work in progress. Pilot deployment in three districts (Nyarugenge, Rwamagana, Gasabo) is planned for Q3 2025.*

---
