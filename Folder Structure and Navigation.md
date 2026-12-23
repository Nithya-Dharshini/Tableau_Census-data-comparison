# EMATM0066 - Health Inequality and its Socio-Economic Determinants in England and Wales

**Username:** xa25711     
**Student No.:** 2789572     
**Programme:** MSc Data Science      

---

## Folder Structure and Navigation

```
EMATM0066_xa25711_2789572/
│
├── README.md		# This file
│
├── Data/		#Raw census input files (ONS Nomis)
│   ├── TS037_LSOA.csv		#2021 Census - General Health
│   ├── TS066_LSOA.csv		#2021 Census - Economic Activity
│   ├── TS046_LSOA.csv		#2021 Census - Central Heating
│   ├── TS039_LSOA.csv		#2021 Census - Unpaid Care
│   ├── TS001_LSOA.csv		#2021 Census - Total Population (for care normalisation)
│   ├── QS302EW_LSOA.csv		#2011 Census - General Health
│   ├── QS601EW_LSOA.csv		#2011 Census - Economic Inactivity
│   ├── QS415EW_LSOA.csv		#2011 Census - Central Heating
│   ├── QS301EW_LSOA.csv		#2011 Census - Unpaid Care
│   └── LSOA_LAD_lookup.csv		#ONS geographic lookup (2011 to 2021 LSOA alignment)
│
├── Extra/		#Geocoding pack for Tableau boundary rendering
│   └── (geocoding pack files)		#Craig Bloodworth's UK LSOA geocoding pack
│
├── Python_Notebooks/		#All analysis code and generated outputs
│   ├── Data_Preprocessing.ipynb		#Cleans and joins all census tables to produce clean_data.csv
│   ├── Bayesian.ipynb		#Bayesian Ridge Regression to produce 2031 predictions and CSVs
│   ├── Dimensionality_Reduction.ipynb		#PCA and UMAP to produce cluster CSVs and figures
│   └── PCA_Component.txt		#PCA loadings output (used for Scree Plot in Dashboard 3)
│
├── Report/
│   └── EMATM0066_xa25711_report.pdf		#Final report
│
└── Tableau_Workbook/
    └── (packaged .twbx file)		#All three dashboards, underlying sheets and data
```

---

## Order of Navigation


1. **Report** - `Report/EMATM0066_xa25711_report.pdf` contains the full write-up covering data preparation, task definition, visualisation justification, evaluation, and conclusions.

2. **Tableau Workbook** - Open the `.twbx` file in `Tableau_Workbook/` to interact with all three dashboards:
   - **Dashboard 1** - RQ1: Geographical co-occurrence of deprivation, 2011–2021
   - **Dashboard 2** - RQ2: Bayesian predicted health trajectories and uncertainty for 2031
   - **Dashboard 3** - RQ3: Multivariate PCA and UMAP cluster agreement

3. **Python Notebooks** - order to run:
   - `Data_Preprocessing/clean.ipynb` produces `clean_data.csv`, which feeds Notebooks 2 and 3
   - `Bayesian/Bayesian.ipynb` produces the prediction CSVs used in Dashboard 2
   - `Dimensionality_Reduction/PCA_UMAP.ipynb` produces the PCA and UMAP CSVs used in Dashboard 3

4. **Raw Data** — Files in `Data/` are unmodified ONS Nomis downloads, processed entirely by Notebook 1

---

## Dashboard Quick Reference

| Dashboard | Research Question | Python Output Used |
|-----------|-------------------|--------------------|
| Dashboard 1 | RQ1 - Geographical co-occurrence, 2011–2021 | `clean_data.csv` (Notebook 1) |
| Dashboard 2 | RQ2 - Bayesian 2031 predictions and uncertainty | Bayesian CSV (Notebook 2) |
| Dashboard 3 | RQ3 - PCA and UMAP cluster agreement | PCA CSV and UMAP CSV (Notebook 3) |

