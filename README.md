# Urban Air Quality Intelligence

### A Multi-City Analysis of Hourly Air Quality Data

![Python](https://img.shields.io/badge/Python-Data%20Analytics-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![EDA](https://img.shields.io/badge/EDA-15%20Visualisations-4f8982)

## Project Overview

Urban Air Quality Intelligence is an environmental data analytics project that explores hourly air quality observations across four Indian cities. The project applies data preprocessing, descriptive statistics and exploratory data analysis (EDA) to identify spatial and temporal pollution patterns, pollutant relationships and associations with meteorological conditions.

The aim is to transform raw environmental monitoring data into meaningful insights that can support air quality monitoring and evidence-based decision-making.

## Dataset

| Attribute | Details |
| --- | --- |
| Source | Central Pollution Control Board (CPCB) / State Pollution Control Board monitoring data |
| Study period | 19 August – 18 November 2026 |
| Frequency | Hourly |
| Cities | Bengaluru, Delhi, Shillong and Thiruvananthapuram |
| Records | 8,832 (2,208 per city) |
| Fields after initial preprocessing | 29 |
| Data type | Real-world, non-synthetic environmental observations |

**Data portal:** [CPCB Air Quality Monitoring Portal](https://airquality.cpcb.gov.in/)

The dataset includes 11 pollutant variables (PM2.5, PM10, NO, NO2, NOX, NH3, SO2, CO, OZONE, BENZENE and TOLUENE), seven meteorological variables (RH, WD, SR, AT, RF, WS and BP), monitoring location details and timestamps. Additional temporal features were derived during preprocessing and analysis.

## Project Objectives

- Assess data quality and prepare raw hourly observations for analysis.
- Compare pollutant concentrations across the four monitoring locations.
- Identify hourly, daytime and weekday–weekend pollution patterns.
- Explore relationships among pollutants and meteorological variables.
- Develop a relative composite pollution score for cross-city comparison.
- Communicate findings through clear visualisations and actionable recommendations.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python | Data analysis and processing |
| Pandas | Data cleaning, aggregation and pivot tables |
| NumPy | Numerical operations and feature engineering |
| Matplotlib | Statistical visualisation |
| Seaborn | Distribution and relationship analysis |
| Plotly | Interactive and animated visualisations |
| Jupyter Notebook | Analysis, documentation and presentation |
| HTML & CSS | Notebook formatting |

## Project Workflow

### Phase 1 — Project Overview and Data Understanding

- Define the problem, objectives and study scope.
- Identify data sources and describe dataset variables.
- Examine the structure and characteristics of the raw data.

### Phase 2 — Data Preprocessing

- Inspect data types, missing values and inconsistencies.
- Convert timestamps and derive date, hour, month, day of week and time-period features.
- Apply selective city-wise median imputation based on missingness.
- Detect outliers using the city-wise interquartile range (IQR) method.
- Mask identified outlier values as missing rather than deleting entire records.
- Retain all 8,832 rows for subsequent analysis.

### Phase 3 — Exploratory Data Analysis

The EDA consists of 15 scenarios: five univariate, five bivariate and five multivariate. Each scenario combines numerical analysis, visualisation and key insights.

| Analysis | Focus | Visualisations |
| --- | --- | --- |
| Univariate | Pollutant distributions, averages, variability, ranges and temperature distribution | 5 |
| Bivariate | City comparisons, time-period and hourly patterns, wind speed–PM10 association | 5 |
| Multivariate | Pollutant correlations, city-wise profiles, hourly city patterns, weekday–weekend differences and composite pollution comparison | 5 |
| **Total** | | **15** |

Visualisation techniques include box plots, bar charts, point plots, range plots, histograms, line charts, density plots, regression plots, correlation heatmaps, animated scatter plots and a radar chart.

### Phase 4 — Documentation, Insights and Presentation

- Consolidate overall findings.
- Document analytical limitations.
- Provide recommendations and future research directions.
- Present a final project conclusion.

## Key Findings

1. **Overall pollution:** Delhi recorded the highest relative composite pollution score (0.833), while Thiruvananthapuram recorded the lowest (0.225).
2. **Particulate matter:** PM10 had the highest average concentration among the comparable pollutants in Bengaluru, Delhi and Thiruvananthapuram.
3. **Ozone:** Shillong recorded the highest available average ozone concentration among the four cities.
4. **Hourly patterns:** Average particulate matter concentrations peaked during evening or night hours in Bengaluru, Delhi and Thiruvananthapuram.
5. **Daytime ozone:** Pooled average ozone concentration peaked at 3 PM.
6. **Weekday–weekend variation:** Delhi recorded lower average PM2.5 and NO2 concentrations on weekends than on weekdays.
7. **Pollutant relationships:** PM2.5 and PM10 showed a strong positive Pearson correlation (0.84).
8. **Meteorological association:** Wind speed and PM10 showed a negative Pearson correlation (-0.31), suggesting a possible association with pollutant dispersion.

## Overall Relative Pollution Ranking

The composite score is calculated by applying min-max normalisation to city-wise average concentrations of PM2.5, PM10, NO2, SO2, CO and OZONE, then taking their equally weighted mean.

| Rank | City | Composite score (0–1) |
| ---: | --- | ---: |
| 1 | Delhi | 0.833 |
| 2 | Shillong | 0.315 |
| 3 | Bengaluru | 0.314 |
| 4 | Thiruvananthapuram | 0.225 |

```text
Delhi                 █████████████████  0.833
Shillong              ██████             0.315
Bengaluru             ██████             0.314
Thiruvananthapuram    ████▌              0.225
```

> This is an exploratory relative score, not an official Air Quality Index (AQI) or a health-risk measure. Shillong and Bengaluru have nearly identical scores, and Shillong's limited data coverage makes their ranking difference inconclusive.

## Limitations

- The three-month study period does not capture full annual or seasonal patterns.
- Missing observations and unequal data coverage, particularly in Shillong, may bias comparisons.
- IQR-based treatment may exclude genuine extreme pollution events; median imputation may reduce natural variability.
- Selected monitoring stations may not represent entire cities.
- Correlations do not establish causal relationships.
- The composite score depends on the selected cities, pollutants and equal-weight normalisation methodology.

## Recommendations and Future Scope

- Prioritise particulate matter monitoring and investigate potential emission sources in Delhi.
- Strengthen monitoring during evening and night hours where particulate matter peaks were observed.
- Investigate ozone patterns in Shillong and improve monitoring data completeness.
- Expand the study to longer periods and additional monitoring stations.
- Compare treated and untreated data to validate the effect of outlier treatment.
- Explore CPCB-guideline AQI calculations, time-series forecasting and predictive analytics in future work.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly notebook
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open the project `.ipynb` file and ensure that dataset paths match your local files.
5. Restart the kernel and run all cells in sequence.

For the best viewing experience, open the notebook locally in Jupyter, as GitHub previews may not display all interactive Plotly charts or custom HTML/CSS styling.

## Conclusion

This project demonstrates how environmental data can be transformed into meaningful insights through systematic preprocessing, statistical analysis and visualisation. The findings highlight distinct pollution profiles and temporal patterns across the four monitoring locations, emphasising the importance of reliable data collection and location-specific air quality management.

## Author

**Akhila Manikandan**  
Master of Computer Applications (MCA) | Data Analytics

---

*Developed as part of the AI-Driven Data Analytics Programme.*
