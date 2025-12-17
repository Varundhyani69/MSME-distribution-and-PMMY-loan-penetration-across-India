# Methodology Notes

This section outlines the approach used to clean, transform, model, and visualize the datasets in Power BI. The methodology ensures analytical accuracy and maintains alignment with project objectives.

---

## 1. Data Cleaning & Preparation

### 1.1 MSME District-wise Dataset
- Trimmed and cleaned text fields (State and District names).
- Standardized names across datasets (uppercasing, whitespace trimming).
- Ensured numeric fields (Micro, Small, Medium, Total) were properly typed.
- Retained only essential columns for analysis.

### 1.2 PMMY State-wise Loan Dataset
- Unpivoted year-wise columns to create a long-format structure.
- Split combined attributes into separate fields (Year, Sanctioned Amount, Disbursed Amount, Loan Accounts).
- Converted all financial fields to decimal values.
- Constructed a clean Fact table for year-wise state-level loan metrics.

### 1.3 Census A-01 Population Dataset
- Filtered rows to keep only district-level records.
- Selected relevant fields: State, District, Total Population.
- Standardized state and district naming for model alignment.
- Removed non-district geographic levels (subdistricts, towns, etc.).

---

## 2. Data Modeling

### 2.1 Fact and Dimension Tables
- **Fact_MSME_District**: District-wise MSME counts.  
- **Fact_PMYY_StateYear**: State-year loan metrics.  
- **Dim_DistrictPopulation**: District-level population.  
- **Dim_State**: Unique state list.  
- **Dim_Year**: Unique year list.

### 2.2 Relationships
- One-to-many from Dim_State → both Fact tables.  
- One-to-many from Dim_DistrictPopulation → Fact_MSME_District.  
- Year dimension joins with PMYY fact table.  
- Relationships kept *single-direction* to avoid ambiguity.

---

## 3. DAX Measures

Measures created for analysis include:

- Total MSMEs  
- MSMEs by category (Micro/Small/Medium)  
- Total Loan Accounts  
- Total Sanctioned Amount  
- Total Disbursed Amount  
- Disbursement Efficiency (`Disbursed / Sanctioned`)  
- Average Loan Size  
- MSMEs per 10,000 population  
- Loans per 10,000 population  

These measures support KPI cards, maps, ranking visuals, and normalized comparisons.

---

## 4. Visualization Methodology

### 4.1 Page 1 – Executive Overview
- KPIs summarizing MSME totals, loan totals, and efficiency scores.
- State-level choropleth map.
- Loan disbursement trend line.

### 4.2 Page 2 – MSME Distribution & Composition
- District-level tables and bar charts.
- Stacked visuals comparing Micro/Small/Medium enterprises.
- Heat maps for MSME density.

### 4.3 Page 3 – PMYY Loan Analysis
- Year-wise loan trends.
- State-level rankings.
- Disbursement efficiency and average loan size charts.

### 4.4 Page 4 – Population-Normalized Insights
- MSME per 10,000 population.
- Loan accounts per 10,000 population.
- Scatter correlation between MSME density and PMMY penetration.

---

## 5. Design & UX
- Applied minimal, modern theme with a single accent color.
- Used a left sidebar for page navigation (buttons).
- Ensured consistent font, spacing, and padding.
- Grouped visuals using clean background shapes to improve readability.

---

## 6. Validation & Quality Checks
- Cross-checked totals against official dataset summaries.
- Verified relationship paths for correctness.
- Ensured no circular dependencies in the model.
- Compared DAX outputs with sample manual calculations.

---

## Conclusion
The structured methodology ensures a reliable and insightful Power BI dashboard that integrates MSME distribution, population context, and PMMY credit performance. The result is a professional analytical tool useful for policymakers, researchers, and economic planners.
