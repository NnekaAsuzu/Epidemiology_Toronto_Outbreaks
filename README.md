# Toronto Healthcare Infection Outbreaks Analysis

**Project Focus:** Infection trends across hospitals, LTCs, and retirement homes  
**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn, Prophet), Power BI  
**Dataset:** [City of Toronto Open Data – Outbreaks](https://open.toronto.ca/dataset/outbreaks-in-toronto-healthcare-institutions/)

---

## Contents
- [Toronto Healthcare Infection Outbreaks Analysis](#toronto-healthcare-infection-outbreaks-analysis)
  - [Contents](#contents)
  - [1. Why This Matters](#1-why-this-matters)
  - [2. Data at a Glance](#2-data-at-a-glance)
  - [3. Analysis Methodology](#3-analysis-methodology)
  - [4. Visualizations](#4-visualizations)
    - [Python Visualizations](#python-visualizations)
    - [Power BI Dashboard](#power-bi-dashboard)
  - [5. Project Workflow](#5-project-workflow)
  - [6. Tech Stack](#6-tech-stack)
  - [7. Project Deliverables](#7-project-deliverables)
  - [8. Current Status](#8-current-status)
  - [9. Key Insights](#9-key-insights)
  - [10. Limitations \& Considerations](#10-limitations--considerations)
  - [11. Next Steps](#11-next-steps)
  - [12. Project Structure](#12-project-structure)
  - [13. Reproducibility](#13-reproducibility)

---

## 1. Why This Matters
Healthcare institutions face challenges in controlling infections.  
Poor resource planning can lead to staff overload, delayed interventions, and higher patient risk.

**Key Questions:**
- Which facilities have the most frequent outbreaks?  
- How do outbreak types vary by institution?  
- When are the peak periods for infections?  

---

## 2. Data at a Glance
- **Source:** City of Toronto Open Data Portal  
- **Coverage:** 2016–2025  
- **Key Columns:**  
  - `Institution Name` & `Address`  
  - `Outbreak Setting` (Hospital, LTCH, Retirement Home)  
  - `Type of Outbreak` (Respiratory, Enteric, etc.)  
  - `Causative Agents`  
  - `Dates` (Start & End), `Active Status`, `Duration`  

**Cleaning & Preprocessing Steps:**
1. Standardized column names & removed extra whitespace  
2. Converted dates to datetime objects, extracted month/year  
3. Harmonized pathogen names & filled missing values  
4. Calculated outbreak duration & active status  
5. Removed duplicates and empty columns  

---

## 3. Analysis Methodology
**Approach:**  
1. Data aggregation & cleaning using Python (Pandas, NumPy)  
2. Time series modeling with Prophet for monthly trends & forecasts  
3. Scenario planning for resource allocation  

---

## 4. Visualizations

### Python Visualizations
- **Time Series Plots:** Monthly outbreak counts with forecasted trends  
- **Seasonal Decomposition:** Shows seasonal patterns in outbreaks  
- **Forecast Intervals:** Confidence intervals for expected future outbreaks  
- **Heatmaps & Correlation Plots:** Explore relationships between facility type, outbreak type, and causative agents  

### Power BI Dashboard
- **Interactive Map:** Geospatial view of outbreak locations across Toronto  
- **Stacked Column & Bar Charts:** Breakdown of outbreak types and causative agents per facility  
- **KPI Cards:**  
  - Total Active Outbreaks  
  - Most Common Causative Agent  
  - Facility Type with Most Outbreaks  
  - Date of Last Outbreak  
- **Filters / Slicers:** Year, Month, Outbreak Type, Facility Type  
- **Scenario Analysis:** Allows managers to visualize predicted resource needs based on outbreak forecasts  

> The Python visuals provide detailed analytical plots, while the **Power BI dashboard** offers an interactive overview suitable for decision-makers.

---

## 5. Project Workflow

| Phase   | Task                                        | Status        | Deliverable                                 |
|---------|--------------------------------------------|---------------|--------------------------------------------|
| Phase 1 | Data cleaning & preprocessing              | ✅ Completed  | Cleaned dataset                             |
| Phase 2 | Time series exploration & Prophet modeling | ✅ Completed  | Forecast plots                              |
| Phase 3 | Power BI dashboard development             | ✅ Completed  | Interactive map, KPIs, outbreak charts     |
| Phase 4 | Scenario analysis for resource planning    | ✅ Completed  | Staffing/resource recommendations           |
| Phase 5 | Automation & reproducibility               | Pending       | Python scripts + Azure ML pipeline         |


---

## 6. Tech Stack
- Python, Pandas, NumPy  
- Matplotlib, Seaborn, Prophet  
- Power BI Desktop  
- Git/GitHub  

---

## 7. Project Deliverables
- Preprocessed outbreak dataset  
- Monthly outbreak forecasts  
- Interactive Power BI dashboard  
- Actionable insights report  

---

## 8. Current Status
- ✅ Data cleaning & preprocessing complete  
- ✅ Time series exploration complete  
- ✅ Dashboard development complete   

---

## 9. Key Insights
- Outbreaks peak in **winter months**  
- **LTC homes** have the highest outbreak frequency  
- Respiratory and enteric infections dominate  
- Spatial clusters identify priority neighborhoods  

---

## 10. Limitations & Considerations
- Data depends on reported cases; underreporting possible  
- Forecasts do not include unprecedented pandemic events  
- Observed trends are descriptive, not causal  
- Location anonymization may slightly affect spatial analysis  

---

## 11. Next Steps
- Complete Prophet forecasting & Monte Carlo scenario analysis  
- Enhance Power BI dashboards with filters and slicers  
- Automate updates using Python scripts and Azure ML pipelines  

---

## 12. Project Structure
```text
Epidemiology_Outbreaks/
│
├── data/             # Raw and cleaned datasets
├── notebooks/        # Jupyter notebooks for cleaning, EDA, and forecasting
├── scripts/          # Python scripts for preprocessing & modeling
├── dashboard/        # Power BI files & supporting visuals
├── diagrams/         # Architecture and workflow diagrams
├── README.md         # This documentation
└── requirements.txt  # Python environment dependencies

```

## 13. Reproducibility

- All data cleaning and analysis are scripted
- Python environment specified in `requirements.txt`
- Power BI PBIX dashboard file contains applied measures for interactive exploration
- Forecasting and visualizations are fully reproducible
