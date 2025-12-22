
1) To analyze the geographic distribution of MSMEs across Indian states and districts.

2) To examine the sectoral composition of MSMEs based on enterprise type (Micro, Small, Medium).

3) To evaluate the penetration and effectiveness of Mudra loan disbursements across states over the last five years.

4) To assess MSME and loan penetration relative to district-level population.

5) To build an interactive Power BI dashboard that integrates MSME, population, and PMMY loan data for cross-filtering and decision insights.

├── data/
│ ├── raw/ # Original datasets from government portals
│ ├── cleaned/ # Cleaned and transformed datasets used in Power BI
│
├── dashboard/
│ └── MSME_PMYY_Dashboard.pbix # Final Power BI dashboard file
│
├── exports/
│ ├── screenshots/ # Dashboard screenshots for submission & LinkedIn
│
├── docs/
│ ├── data_sources.md
│ ├── methodology_notes.md
│ ├── project_objectives.md
│
└── README.md


---

## 📊 Datasets Used
All datasets are sourced from **official Government of India portals**:

- **MSME (UDYAM) Registration Data**
  - District-wise MSME counts (Micro, Small, Medium)
  - Source: data.gov.in

- **PMMY Loan Data**
  - State-wise loan accounts, sanctioned amount, disbursed amount (2020–2023)
  - Source: data.gov.in

- **Census 2011 Population Data**
  - District-level population, households, area
  - Source: Office of the Registrar General & Census Commissioner of India

---

## 🔧 Data Processing & Modelling
- Extensive cleaning performed using **Power Query**
- Standardized state and district naming across datasets
- Converted wide-format data into **normalized year-based structure**
- Built a **Star Schema** data model:
  - Fact_MSME_District
  - Fact_PMMY_StateYear
  - Dim_State
  - Dim_Year
  - Dim_DistrictPopulation
- Relationships implemented as **one-to-many with single-direction filtering**

---

## 📈 Key Metrics & Measures
- Total MSMEs
- MSMEs per 10,000 population
- Loan Accounts per 10,000 population
- Disbursement Efficiency
- Average Loan Size
- Low Performance Flag (policy attention indicator)

Population normalization ensures **fair comparison across regions** of different sizes.

---

## 🧠 Key Insights
- High-population states may show large MSME counts but **low penetration**
- Micro enterprises dominate across all regions
- Significant **district-level imbalance** exists between urban and rural areas
- PMMY loan effectiveness varies widely across states
- Normalized metrics reveal **underserved regions** hidden by absolute numbers

---

## 🛠️ Tools & Technologies
- **Power BI** (Power Query, DAX, Interactive Visuals)
- Microsoft Excel (initial inspection)
- Government Open Data APIs
- LaTeX (IEEE-format academic paper)

---

## 🎓 Academic Context
- **Course**: INT 374 – Data Analytics with Power BI  
- **Programme**: B.Tech – Computer Science & Engineering  
- **University**: Lovely Professional University  
- **Semester**: August–December 2025  

---

## 📌 How to Use
1. Download the `.pbix` file from the `dashboard/` folder  
2. Open using **Power BI Desktop**
3. Use slicers (State, District, Year) to explore insights
4. Hover over visuals to access detailed tooltips

---

## 📬 Author
**Varun Dhyani**  
B.Tech – CSE  
Lovely Professional University  

---

## ⚠️ Disclaimer
This project is intended for **academic and analytical purposes only**.  
All data used is publicly available and sourced from official government portals.

---

⭐ If you found this project insightful, feel free to explore, fork, or connect.

