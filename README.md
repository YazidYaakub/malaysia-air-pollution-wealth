# Air Pollution and Wealth in Malaysia

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-models-F7931E?logo=scikitlearn&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

A student project that looks at how wealth and air pollution (PM2.5) are related across Malaysia, and tests how well PM2.5 can be predicted from location and wealth. The first part follows the idea of [Behrer & Heft-Neal (2024)](https://www.nature.com/articles/s41893-023-01254-x), applied to Malaysia only.

**Contents:** [Summary](#summary) | [Wealth and pollution](#wealth-and-pollution) | [Predicting PM2.5](#predicting-pm25) | [Data](#data) | [Run it yourself](#run-it-yourself) | [Limitations](#limitations) | [Project files](#project-files)

## Summary

| Question | Result |
|---|---|
| Are wealthier areas more polluted? | On average, yes. The richest quarter of locations has about 24% higher PM2.5 than the poorest (16.7 vs 13.4 μg/m³). The correlation is moderate (r = 0.43). |
| Is any location within the WHO guideline? | No. All 18,147 locations are above the yearly guideline of 5 μg/m³. |
| Can PM2.5 be predicted from location and wealth? | Partly. The best model reaches R² = 0.80 on areas it has not seen, but guesses too low in the most polluted places. |

## Wealth and pollution

![Wealth vs pollution](plots/correlation_plot.png)
*PM2.5 tends to rise with the Relative Wealth Index (RWI), with a lot of spread around the trend.*

![PM2.5 by wealth quartile](plots/quartile_comparison.png)
*Average PM2.5 for each wealth quartile. The dashed line is the WHO guideline.*

A likely reason is that wealth and pollution both gather in cities. This is a pattern in the data, not proof that one causes the other.

<details>
<summary>PM2.5 by region</summary>

![Regional analysis](plots/regional_analysis.png)

The region names here come from simple cuts on latitude and longitude, so some are wrong. For example, Kuala Lumpur is labelled "Southern". Treat this chart as a rough view only.

</details>

### Interactive map

https://github.com/user-attachments/assets/16e312e9-8c84-468a-a561-ac46412c6230

The map shows PM2.5 and wealth with district boundaries, as bubbles or a heatmap. See [Run it yourself](#run-it-yourself) to open it.

## Predicting PM2.5

This part asks whether a model can predict PM2.5 using only location and wealth. It was built with AI help (Claude) for the CSC649 course.

The map is cut into 0.5° squares (about 55 km), and whole squares are kept for testing, so each model is scored on areas it has not seen.

| Model | MAE (μg/m³) | RMSE (μg/m³) | R² |
|---|---|---|---|
| Baseline: Linear Regression | 1.95 | 2.79 | 0.48 |
| Baseline: Random Forest | 1.18 | 1.88 | 0.76 |
| Linear Regression + neighbourhood features | 1.89 | 2.68 | 0.53 |
| **Random Forest + neighbourhood features, tuned** | **1.09** | **1.76** | **0.80** |
| Gradient Boosting + neighbourhood features, tuned | 1.18 | 1.82 | 0.78 |

The neighbourhood features describe how built-up and how wealthy the surrounding 10, 25 and 50 km are.

- **The split matters.** With an ordinary random split, the baseline Random Forest scores R² = 0.97, because test points sit right beside training points. On unseen areas it scores 0.76.
- **Location matters most.** The wealth of the surrounding 10 km matters more than the wealth of the exact spot.
- **Main weakness.** Where PM2.5 is above 20 μg/m³, the best model guesses about 2.5 μg/m³ too low on average.

![Error analysis](plots/ml_error_analysis.png)
*Left: predictions fall below the line at high PM2.5. Right: many of the largest errors (dark blue) are around the Klang Valley.*

<details>
<summary>More charts: model comparison and feature importance</summary>

![Model comparison](plots/ml_model_comparison.png)

![Feature importance](plots/ml_feature_importance.png)

</details>

## Data

| Data | Source | Details |
|---|---|---|
| Relative Wealth Index (RWI) | Meta Data for Good | 18,147 locations, about 2.4 km resolution |
| PM2.5 | WUSTL Atmospheric Composition Analysis Group (V6.GL.02.04) | Satellite-based yearly average for 2021, 0.01° grid (about 1.1 km) |

Each wealth location was matched to its nearest PM2.5 grid point using a K-D tree (average distance 0.42 km). The merged data is in `malaysia_rwi_pm25_merged.csv`.

## Run it yourself

```bash
git clone https://github.com/YazidYaakub/malaysia-air-pollution-wealth.git
cd malaysia-air-pollution-wealth
```

**Prediction notebook** (uses the merged CSV in this repository, takes a few minutes):

```bash
pip install numpy pandas matplotlib seaborn scikit-learn notebook
jupyter notebook ml/air_pollution_prediction.ipynb
```

**Interactive map.** The district boundary file is not included in this repository. Download the Malaysia ADM2 boundaries from [geoBoundaries](https://www.geoboundaries.org), save the file as `geoBoundaries-MYS-ADM2.geojson` in the project folder, then start a local server:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000/malaysia_map_interactive.html>.

`analysis.ipynb` also needs the original RWI and PM2.5 files, which are not included here.

## Limitations

- PM2.5 is a satellite-based estimate, not a ground sensor reading. RWI is also an estimate.
- The PM2.5 data covers 2021 only and may not reflect current conditions.
- The models have no data on traffic, industry, weather or haze, so they should not be used alone to decide which places are safe.
- The values describe areas, not individual people.

## Project files

```
malaysia-air-pollution-wealth/
├── analysis.ipynb                      # Wealth and pollution analysis
├── ml/
│   └── air_pollution_prediction.ipynb  # PM2.5 prediction
├── malaysia_rwi_pm25_merged.csv        # Merged dataset
├── malaysia_map_interactive.html       # Interactive map
├── dashboard.html                      # Dashboard with six charts
├── plots/                              # Charts used in this README
└── LICENSE
```

## Reference

Behrer, A. P., & Heft-Neal, S. (2024). Higher air pollution in wealthy districts of most low- and middle-income countries. *Nature Sustainability*. https://doi.org/10.1038/s41893-023-01254-x

## Author

Yazid Yaakub, [LinkedIn](https://www.linkedin.com/in/yazidyaakub/)

The code is under the [MIT License](LICENSE). The source data belongs to its providers.
