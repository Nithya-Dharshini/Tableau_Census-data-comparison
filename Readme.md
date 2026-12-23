# Health Inequality in England and Wales: Census 2011 vs 2021

## Table of Contents
* [Preview](#preview)
* [Overview](#overview)
* [Motivation & Goal](#motivation--goal)
* [Technical Aspect](#technical-aspect)
* [Installation](#installation)
* [Run](#run)
* [Deployment on Heroku (Cloud)](#deployment-on-heroku-cloud)
* [Directory Tree](#directory-tree)
* [Bug / Feature Request](#bug--feature-request)
* [Technologies Used](#technologies-used)
* [Team](#team)
* [License](#license)
* [Credits](#credits)

## Preview

![Dashboard 2](Tableau%20Workbook/dashboard2.png)

![Dashboard 3](Tableau%20Workbook/dashboard3.png)

## Overview
A visual analytics study of health deprivation across 34,753 Lower Super Output Areas (LSOAs), using ONS Nomis census data from 2011 and 2021, processed with pandas, NumPy, scikit-learn, umap-learn and Matplotlib, and presented in three Tableau dashboards.
It uses Bayesian Ridge regression (chosen because it gives credible intervals, not only point estimates), plus PCA and UMAP: PCA for an interpretable linear view, and UMAP (preferred to t-SNE for preserving more global structure) as a non-linear check.
K-means on the PCA output gives four health profiles, which are then overlaid on the UMAP projection.

## Motivation & Goal
Health inequality is geographically uneven, and single-factor, single-year views miss how deprivation overlaps and changes. The goal is to help population health analysts at NHS Integrated Care Boards answer:

1. Where do poor health, lack of central heating, economic inactivity and unpaid care occur together, and how did this change from 2011 to 2021?
2. Where could bad health worsen by 2031, and how certain is that prediction?
3. What health profiles emerge, and do linear and non-linear views agree?

## Technical Aspect
1. **Preprocessing:** joins the census tables, aligns 2011 and 2021 LSOA boundaries with the ONS lookup, converts counts to percentages and calculates the change over ten years.
2. **Bayesian Ridge regression:** models bad health from heating, inactivity and unpaid care. The 2031 estimate adds the national trend change to each area's modelled 2021 value, with 95% credible intervals.
3. **Dimensionality reduction:** standardises the eight variables, then applies PCA and UMAP (`n_neighbors=15`, `min_dist=0.1`). K-means (four clusters) is fitted on the two principal components, and the same labels colour the UMAP plot.
4. **Dashboards:** choropleth maps, linked charts, parameters and tooltips in Tableau.

### Key results
* Mean LSOA bad health fell from 5.66% to 5.37%, yet 14,443 areas (41.6%) worsened.
* The first two principal components explain 69.54% of the variance.
* The regression has an R² of 0.375, so 2031 estimates should be read with caution.
* One cluster (21.5% of areas) has the highest bad health, inactivity and unpaid care.

### Limitations
* The inactivity age range differs: 16 to 74 in 2011, 16 and over in 2021.
* The census measures are self-reported.
* The linear model gives a few slightly negative predictions.

## Installation
The notebooks were run with Python 3.13.5.

```bash
git clone https://github.com/Nithya-Dharshini/Tableau_Census-data-comparison.git
cd Tableau_Census-data-comparison
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib scikit-learn umap-learn jupyter
```

To open the dashboards, use Tableau on macOS or Windows. Tableau Desktop does not run on Linux.

## Run
Before running, edit `INPUT` and `OUTPUT` in `clean.ipynb` to point to your local `Data/` and `Data_Preprocessing/` folders (keep the trailing `/`).

### Linux and macOS
```bash
source .venv/bin/activate
jupyter notebook
```

Run the notebooks in this order:
1. `Python_Notebooks/Data_Preprocessing/clean.ipynb`
2. `Python_Notebooks/Bayesian/Bayesian.ipynb`
3. `Python_Notebooks/Dimensionality_Reduction/PCA_UMAP.ipynb`

Then open the `.twbx` file in `Tableau Workbook/` (macOS or Windows).

## Deployment on Heroku (Cloud)
This project is not deployed. It is a set of notebooks and a Tableau workbook rather than a web app.

## Directory Tree
```
├── Data
│   ├── LSOA_LAD_lookup.csv
│   ├── QS301EW / QS302EW / QS415EW / QS601EW _LSOA.csv   (2011)
│   └── TS001 / TS037 / TS039 / TS046 / TS066 _LSOA.csv   (2021)
├── Extra
│   └── Local Data          (geocoding pack)
├── Python_Notebooks
│   ├── Data_Preprocessing  (clean.ipynb, clean_data.csv)
│   ├── Bayesian            (Bayesian.ipynb, output, figures)
│   ├── Dimensionality_Reduction (PCA_UMAP.ipynb, outputs, figures)
│   └── PCA Component.txt
├── Report
│   └── EMATM0066_xa25711_report.pdf
├── Tableau Workbook
│   └── EMATM0066_xa25711.twbx
├── images
├── Folder Structure and Navigation.md
└── README.md
```

## Bug / Feature Request
Please [open an issue](https://github.com/Nithya-Dharshini/Tableau_Census-data-comparison/issues/new) describing the problem or idea and the expected result.

## Technologies Used
Python, pandas, NumPy, scikit-learn, umap-learn, Matplotlib, Jupyter and Tableau.

## Team
[Nithya-Dharshini](https://github.com/Nithya-Dharshini)

## License
No license has been added to this project.

## Credits
**Datasets**
* [ONS Nomis](https://www.nomisweb.co.uk): Census 2011 and 2021 tables
* [ONS Open Geography Portal](https://geoportal.statistics.gov.uk): LSOA lookup
* Craig Bloodworth: UK LSOA geocoding pack

**Research**
* Marmot, M. (2010). *Fair Society, Healthy Lives*.
* Marmot, M. et al. (2020). *Health Equity in England: The Marmot Review 10 Years On*.
* Munzner, T. (2014). *Visualization Analysis and Design*.
* Shneiderman, B. (1996). *The Eyes Have It*.
* McInnes, L., Healy, J. and Melville, J. (2018). [*UMAP*](https://arxiv.org/abs/1802.03426).
* van der Maaten, L. and Hinton, G. (2008). *Visualizing Data using t-SNE*.
