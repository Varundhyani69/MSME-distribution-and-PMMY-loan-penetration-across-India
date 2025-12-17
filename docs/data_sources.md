# Data Sources

This project uses three official datasets obtained from the Government of India’s open data platforms. Each dataset serves a distinct analytical purpose within the MSME–Population–PMMY framework.

---

## 1. District-wise Total MSME Registered Enterprises under UDYAM  
**Source:** Ministry of Micro, Small & Medium Enterprises (MSME)  
**Link:** https://www.data.gov.in/resource/district-wise-total-msme-registered-enterprises-under-udyam-registration-till-last-date
**Platform:** data.gov.in  
**Coverage:** All districts in India  
**Fields Used:**  
- State Name  
- District Name  
- Micro Enterprises Count  
- Small Enterprises Count  
- Medium Enterprises Count  
- Total MSMEs  

**Purpose:**  
Provides the total number of MSMEs registered under UDYAM at the district level. Used for MSME distribution, enterprise type comparison, and population-normalized density calculations.

---

## 2. State/UT-wise Details of Loans under Pradhan Mantri Mudra Yojana (2020–21 to 2023–24)  
**Source:** Ministry of Finance  
**Link:** https://www.data.gov.in/resource/stateut-wise-details-pradhan-mantri-mudra-yojana-pmmy-2020-21-2023-24
**Platform:** data.gov.in  
**Coverage:** All States and Union Territories  
**Fields Used:**  
- Year  
- State/UT  
- Number of Loan Accounts  
- Sanctioned Amount  
- Disbursed Amount  

**Purpose:**  
Used to assess credit penetration, disbursement efficiency, average loan size, and loan growth trends across states.

---

## 3. Census 2011 – A-01: Number of Villages, Towns, Households, Population and Area  
**Source:** Office of the Registrar General & Census Commissioner, India  
**Link:** https://censusindia.gov.in/census.website/data/census-tables
**Platform:** censusindia.gov.in  
**Coverage:** All districts of India (2011 Census)  
**Fields Used:**  
- State Name  
- District Name  
- Total Population  
- Male Population  
- Female Population  
- Rural/Urban Split (optional)  

**Purpose:**  
Provides population baselines for normalizing MSME counts and PMMY accessibility metrics (e.g., MSMEs per 10,000 population, loans per 10,000 population).

---

## Summary  
These three datasets collectively enable a multi-dimensional analysis of MSME presence, financial support under PMMY, and demographic context, forming the foundation of the Power BI dashboard.
