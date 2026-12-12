# County Heart Health Explorer

**Author:** Jinxiang Xiong  
**Course:** CMSE 830 — Final Project

An interactive Streamlit application for exploring coronary heart disease (CHD) prevalence across U.S. counties. The project uses public CDC health estimates to examine relationships between health indicators, evaluate regression models on unseen states, and compare local health conditions with county-level benchmarks.

## 1. Project overview

The intended users are public health researchers, local health departments, and health data analysts. The application addresses three questions:

- Which of the selected health indicators is most strongly associated with county-level CHD prevalence?
- How well can regression models estimate same-year CHD prevalence in states excluded from training?
- How does a selected county compare with the other counties in the dataset?

This project extends the midterm heart disease analysis by replacing the weak-signal individual-level dataset with a documented public dataset and a continuous outcome. It adds exploratory data analysis, geographic validation, model comparison, feature importance, and structured error analysis.

## 2. Data source

The dataset is the [CDC PLACES: County Data, 2025 release](https://data.cdc.gov/d/swc5-untb). All six measures in the documented analysis have a 2023 reference year. Each observation after reshaping represents one county or county equivalent, identified by its five-digit FIPS code. All health measures are age-adjusted prevalence percentages.

| Measure ID | Health indicator | Role |
| --- | --- | --- |
| `CHD` | Coronary heart disease prevalence | Target |
| `OBESITY` | Obesity prevalence | Predictor |
| `CSMOKING` | Current smoking prevalence | Predictor |
| `DIABETES` | Diagnosed diabetes prevalence | Predictor |
| `BPHIGH` | High blood pressure prevalence | Predictor |
| `LPA` | Physical inactivity prevalence | Predictor |

The Python downloader (`download_data.py`, which calls `download_data()` in `analysis.py`) retrieves the six selected measures through the [CDC Socrata CSV endpoint](https://data.cdc.gov/resource/swc5-untb.csv), filtering for `datavaluetypeid = 'AgeAdjPrv'`. The selected long-format records are saved as `data/places_2025.csv` and subsequently reshaped into a county-level table.

For consistent reproduction, use the CSV snapshot from the original analysis rather than downloading a potentially revised copy. See the [CDC PLACES methodology](https://www.cdc.gov/places/methodology/index.html) for information about the underlying estimates.

### Data preparation and quality

| Data audit item | Count |
| --- | ---: |
| Selected raw long-format rows | 17,748 |
| Exact duplicate rows | 0 |
| Rows excluded for missing county identifiers | 6 |
| County-level observations before outcome cleaning | 2,957 |
| Counties excluded for missing CHD | 1 |
| Final county-level observations | **2,956** |
| State/DC groups | 49 |

The preparation workflow normalizes county identifiers, removes exact duplicates, rejects conflicting county-measure keys, and treats nonnumeric or out-of-range percentages as missing. Counties with missing CHD values are excluded. Predictor median imputation is fitted within the training pipelines, and predictors are standardized for linear and ridge regression to avoid preprocessing leakage. Counties receive equal weight in the analysis.

## 3. Exploratory data analysis

The application provides scatter plots, a CHD prevalence histogram, state-level box plots, a Pearson correlation heatmap, and a sortable county comparison table. Most counties have CHD prevalence between approximately 5% and 7%, with a right-skewed distribution.

| Predictor | Pearson correlation with CHD |
| --- | ---: |
| Smoking | 0.921 |
| Physical inactivity | 0.850 |
| Diabetes | 0.825 |
| High blood pressure | 0.791 |
| Obesity | 0.701 |

Smoking has the strongest marginal association with CHD among the five selected indicators. Strong correlations among predictors, including diabetes and high blood pressure (r = 0.876), also motivate the use of ridge regression. These associations do not establish causality.

## 4. Modeling and validation

Four regression approaches are compared:

- **Mean baseline:** predicts the mean CHD prevalence of the training counties.
- **Multiple linear regression:** provides an interpretable linear benchmark.
- **Ridge regression:** applies L2 regularization to address correlated predictors.
- **Random forest regression:** tests whether nonlinear relationships improve prediction.

A state-grouped holdout split (`GroupShuffleSplit`, random seed 42) reserves approximately 20% of state/DC groups for testing. The remaining groups are used for training and five-fold grouped cross-validation (`GroupKFold`). Model selection and hyperparameter tuning use training CV MAE only; the holdout data are not used for tuning. The documented split contains 2,474 training counties and 482 holdout counties across 10 unseen states.

Evaluation metrics are mean absolute error (MAE), root mean squared error (RMSE), and R². MAE and RMSE are measured in percentage points (pp), not relative percentages.

## 5. Results

The following metrics come from the documented local execution on the CDC snapshot.

| Model | Training CV MAE (pp) | Holdout MAE (pp) | Holdout RMSE (pp) | Holdout R² |
| --- | ---: | ---: | ---: | ---: |
| Mean baseline | 0.6351 | 0.7096 | 0.9023 | -0.0062 |
| Linear regression | 0.1814 | 0.1912 | **0.2464** | **0.9250** |
| Ridge regression | **0.1812** | **0.1911** | 0.2467 | 0.9248 |
| Random forest | 0.1998 | 0.2185 | 0.2729 | 0.9080 |

Ridge regression (alpha = 10) was selected because it achieved the lowest training cross-validation MAE. Its holdout MAE of 0.1911 percentage points represents an approximately 73.1% reduction relative to the mean baseline. Ordinary linear regression performs almost identically, so the results do not demonstrate a meaningful advantage of ridge over ordinary linear regression. Random forest performs less well on this split.

Held-out permutation importance identifies smoking as the most important predictive feature, followed by diabetes. Because predictors are correlated, importance and regression coefficients must be interpreted as model-specific associations rather than causal effects.

### Error analysis

The observed-versus-predicted and residual plots show that the model generally follows the CDC estimates but underestimates some counties. New Mexico and Idaho have relatively high state-level MAE (0.373 and 0.371 pp, respectively). For example, Butte County, Idaho, has a CDC CHD estimate of 7.10% and a model prediction of 6.262%, an absolute error of 0.838 pp. These cases motivate further investigation of omitted geographic, socioeconomic, and healthcare factors.

## 6. Streamlit application

The current dashboard contains four tabs:

| Tab | Function |
| --- | --- |
| Data quality | Audit missing values, duplicates and invalid records; export cleaned data. |
| Explore & compare | Filter states, explore health relationships and distributions, and compare counties. |
| Model validation | Compare regression models, inspect residuals and permutation importance, and review county/state errors. |
| County lookup & limitations | Look up a county, view its CDC CHD estimate and available 95% interval, and compare its health indicators with all-county medians. |

State filters affect descriptive exploration and county lookup only; the regression models continue to use the full prepared dataset and the fixed geographic validation design.

For example, Autauga County, Alabama, has a CDC CHD estimate of 5.6% (CDC 95% interval: 4.9–6.4%). Its high blood pressure prevalence is 38.2%, compared with an all-county median of 32.8%. The difference of 5.4 percentage points illustrates how the application supports local health comparisons.

## 7. Installation and usage

Python 3.10–3.12 is recommended. Open a terminal in the repository root and install the dependencies:

```bash
python -m pip install -r requirements.txt
```

If `data/places_2025.csv` is not already present, download the selected official data:

```bash
python download_data.py
```

Launch the dashboard:

```bash
python -m streamlit run app.py
```

Open the local URL displayed in the terminal (usually `http://localhost:8501`). The application automatically loads the saved CSV when present. The CSV upload control is optional; if no local CSV is available, use the application's **Download selected CDC data** button or upload an official compatible CSV.

### Streamlit Community Cloud deployment

1. Commit `app.py`, `analysis.py`, `requirements.txt`, and the original CSV at `data/places_2025.csv` to the GitHub repository.
2. Select the repository and the `app.py` entry point in [Streamlit Community Cloud](https://share.streamlit.io/).
3. Deploy or reboot the application after updating the repository.

Including the CSV at the exact path above enables users to open the deployed dashboard without manually uploading a dataset.

## 8. Reproducibility and repository structure

| File or folder | Description |
| --- | --- |
| `app.py` | Current four-tab Streamlit application |
| `analysis.py` | Shared data acquisition, preparation and model functions |
| `analysis.ipynb` | Analysis notebook |
| `download_data.py` | CDC data download entry point |
| `requirements.txt` | Python dependency requirements |
| `data/places_2025.csv` | Official selected data snapshot (required for offline use) |
| `outputs/` | Generated analysis tables and metrics |
| `evidence/` | Local execution screenshots, if included |
| `AI_DISCLOSURE.md` | AI assistance, verification and personal contribution documentation |
| `test_analysis.py` | Synthetic smoke tests for the analysis functions |

To reproduce the analysis, run:

```bash
python analysis.py
python -m jupyter notebook analysis.ipynb
```

In Jupyter, restart the kernel, run all cells and save the notebook with its actual outputs. Alternatively, run:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace analysis.ipynb --ExecutePreprocessor.timeout=900
```

Record the original CSV retrieval date, its SHA-256 hash, and installed package versions for reproducibility. The dashboard displays the SHA-256 hash of the input file. The reported metrics above are from the documented local run; actual outputs may vary if the dataset or software versions change.

**Version scope:** The final dashboard and report focus on EDA, regression validation and county comparison. The earlier analysis script and notebook may still contain exploratory analyses no longer displayed in the dashboard; those are outside the scope of the current final product.

## 9. Limitations

- The observation unit is a county, not an individual patient; county-level associations cannot be used for individual diagnosis or risk prediction.
- CDC PLACES values are model-based estimates, not direct measurements of every resident. Shared inputs and estimation methods may contribute to strong observed associations.
- Correlation, regression coefficients and permutation importance do not establish causal relationships.
- Geographic dependence, omitted variables and estimation uncertainty can affect model performance. One held-out state split does not capture all possible geographic generalization scenarios.
- The model uses same-year predictors and outcomes and has not been validated for forecasting future CHD prevalence.
- County-level averages are unweighted and should not be interpreted as national population prevalence. CDC 95% intervals are not prediction intervals from this project's regression models.

Future work could integrate socioeconomic and healthcare accessibility measures, evaluate repeated geographic splits, and investigate changes across years.

## 10. References and AI disclosure

- CDC. [PLACES: County Data, 2025 Release](https://data.cdc.gov/d/swc5-untb).
- CDC. [PLACES Methodology](https://www.cdc.gov/places/methodology/index.html).
- [scikit-learn documentation](https://scikit-learn.org/stable/).
- [pandas documentation](https://pandas.pydata.org/docs/).
- [Streamlit documentation](https://docs.streamlit.io/).
- [Plotly Python documentation](https://plotly.com/python/).

ChatGPT was used to assist with project code development, debugging, documentation and report preparation. The project includes actual locally executed results. The separate AI disclosure should document the tool/version, representative prompts, verification performed and the author's actual personal analytical contributions.

**Educational use only.** This application is designed for county-level public health data exploration, not clinical decision-making.
