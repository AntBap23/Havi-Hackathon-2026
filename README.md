# HAVI × NIU — Restaurant Demand Forecasting

**Second-place team project · HAVI × Northern Illinois University forecasting hackathon**

A restaurant demand forecasting case study combining exploratory analysis, time-based validation, and LightGBM to support inventory planning. The project forecasts daily demand at the restaurant–menu-item grain and evaluates errors with weighted mean absolute percentage error (wMAPE).

## Recorded results

The [EDA and modeling review](summary_report.qmd) records this September 2025 validation comparison:

| Model | Validation wMAPE |
| --- | --- |
| Prior-year-average baseline | 15.18% |
| LightGBM | 12.22% |

That is a **2.96 percentage-point reduction**, approximately **19.5% lower error relative to the baseline**. These figures are recorded in the review; they are not a new benchmark run or the competition holdout score.

The original project summary describes approximately 1.37 million historical observations and a target of 69,000 forecasts for October–December 2025.

## Approach

- Inspect missing demand observations and compare dropping versus imputation strategies.
- Build calendar, restaurant, product, weather, and promotional features.
- Reserve a later time period for validation rather than using a random split.
- Compare LightGBM with an explicit seasonal baseline.
- Examine errors by restaurant and category to identify where forecasts are less reliable.
- Generate forecast submissions and a business-facing readout.

Lower wMAPE indicates less absolute error relative to total observed demand. It does not directly measure inventory savings or reductions in food waste.

## Explore the work

| Artifact | What it shows |
| --- | --- |
| [Data preparation](00_data_prep.qmd) | Cleaning and alternative missing-value treatments |
| [Baseline](models/01_baseline.qmd) | Reference forecast for comparison |
| [LightGBM](models/02_lightgbm.qmd) | Model specification, validation, and diagnostics |
| [Modeling review](summary_report.qmd) | Recorded scorecard and interpretation |
| [Final deliverable](03_final_deliverable.qmd) | Consolidated analysis and submission work |
| [Charts](charts/) | Prediction, residual, importance, and subgroup views |

## Tools and reproduction

The repository contains **R/Quarto analysis and Python notebooks**. R dependencies are recorded in [renv.lock](renv.lock); Python dependencies are in [requirements.txt](requirements.txt).

For the R reports, install R and Quarto, restore the `renv` environment, and obtain the competition datasets. Several CSV files are Git LFS pointers, so a checkout without the LFS objects does not contain the full data. Review the expected paths in each report; preparation outputs are also needed by the model reports.

From the project directory:

```r
renv::restore()
```

Then render the selected report, for example:

```bash
quarto render summary_report.qmd
```

For Python exploration:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open the included notebooks in a compatible Jupyter environment. The R and Python artifacts document related iterations and should not be assumed to produce identical model runs.

## Skills demonstrated

Business forecasting, baseline design, temporal validation, feature engineering, missing-data analysis, error diagnostics, and team-based analytical delivery.

## License

[MIT](LICENSE).
