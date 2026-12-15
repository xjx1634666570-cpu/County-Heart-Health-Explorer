# County Heart Health Explorer

**Jinxiang Xiong | CMSE 830 | Michigan State University**

## Overview

This project explores county-level coronary heart disease (CHD) prevalence and its relationship with obesity, smoking, diabetes, high blood pressure, and physical inactivity. The Streamlit application helps public health researchers and local health departments explore and compare county health indicators.

## Data and Methods

- **Source:** [CDC PLACES County Data, 2025 Release](https://data.cdc.gov/d/swc5-untb), 2023 reference year.
- **Data:** 2,956 counties and county equivalents; six age-adjusted prevalence measures.
- **Methods:** Data cleaning, exploratory visualizations, Pearson correlation, linear regression, ridge regression, and random forest regression, compared against a mean baseline.
- **Validation:** State-based split (2,474 training counties and 482 holdout counties), with five-fold grouped cross-validation on the training data.

## Results

| Model | Test MAE (pp) | Test R² |
|---|---:|---:|
| Mean baseline | 0.7096 | -0.0062 |
| Linear regression | 0.1912 | 0.9250 |
| Ridge regression | 0.1911 | 0.9248 |
| Random forest | 0.2185 | 0.9080 |

Ridge regression was selected using cross-validation and reduced holdout MAE by approximately 73.1% compared with the baseline. Smoking had the strongest correlation with CHD (r = 0.921) and the highest held-out permutation importance.

## Run the App

```bash
pip install -r requirements.txt
python download_data.py
streamlit run app.py
```

If `data/places_2025.csv` is already included, the download step can be skipped. The app includes Data Quality, Explore & Compare, Model Validation, and County Lookup & Limitations.

For reproducibility, run `python prepare_submission.py` to execute and save `analysis.ipynb`, export results, and record input provenance. See the [final report](FINAL_REPORT.docx) and [execution evidence](evidence/).

## Streamlit Community Cloud

Upload the contents of this folder to your repository. Set the main file to `app.py` (Python 3.11 recommended). Include the original `data/places_2025.csv` for a self-contained deployment. If it is absent, the app attempts to download the selected CDC data automatically; manual upload is an optional fallback. The archive does not include the original CSV or executed notebook.

## Limitations

CDC PLACES values are model-based estimates. County-level associations do not establish causation, individual disease risk, or future prevalence.

## AI Disclosure

ChatGPT (GPT-6.2) assisted with implementation, debugging, and writing. See `AI_DISCLOSURE.md` for details.
