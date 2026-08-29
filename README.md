# Spatial Air Quality Zone Classification using Machine Learning

A complete R-based machine learning pipeline that classifies Indian air-quality
monitoring stations into pollution risk zones (**Safe / Moderate / Danger**)
based on PM10, Ozone (O₃), and SO₂ readings, and explores the spatial
structure of pollution using regression, clustering, and contour mapping.

## Overview

Air quality varies widely across regions, and identifying pollution "hotspots"
is useful for public health planning and environmental monitoring. This
project takes real-time station-level Air Quality Index (AQI) data from India
and builds a pipeline that:

- Cleans and reshapes raw pollutant readings into a per-station feature table
- Explores correlations and spatial distribution of pollutants
- Classifies each station into a pollution zone (Safe / Moderate / Danger)
  using Decision Tree, Random Forest, and SVM classifiers
- Fits a regression model to predict PM10 from location and other pollutants
- Applies K-Means clustering to uncover spatial pollution groupings
- Visualizes pollution as a contour surface over the map of India

## Repository Structure

```
.
├── data/
│   └── aqi_data.csv                              # Raw station-level AQI data
├── notebooks/
│   └── spatial_air_quality_zone_classification.ipynb   # Full R analysis (Colab/Jupyter, R kernel)
├── docs/
│   └── project_presentation.pdf                  # Project slide deck (methodology, results, findings)
└── README.md
```

## Dataset

`data/aqi_data.csv` contains real-time pollutant readings from monitoring
stations across India, with the following columns:

| Column | Description |
|---|---|
| `country`, `state`, `city`, `station` | Location metadata |
| `last_update` | Timestamp of the reading |
| `latitude`, `longitude` | Station coordinates |
| `pollutant_id` | Pollutant measured (e.g. PM10, OZONE, SO2, ...) |
| `pollutant_min`, `pollutant_max`, `pollutant_avg` | Reading statistics |

The raw data is in **long format** (one row per station–pollutant pair) and
is pivoted to **wide format** (one row per station, one column per pollutant)
during preprocessing.

## Methodology

1. **Preprocessing** — pivot long → wide, drop rows with missing values,
   keep `latitude`, `longitude`, `PM10`, `OZONE`, `SO2`.
2. **EDA** — summary statistics, PM10 distribution, correlation heatmap,
   spatial scatter of stations by zone.
3. **Zone labeling** — `PM10 < 50 → Safe`, `50–100 → Moderate`, `> 100 → Danger`
   (used as the classification target; PM10 itself is excluded from the
   model inputs to avoid data leakage).
4. **Classification** — Decision Tree, Random Forest, and SVM trained on
   `latitude`, `longitude`, `OZONE`, `SO2`; evaluated via confusion matrix
   and accuracy.
5. **Regression** — Random Forest regressor predicting PM10 from location
   and pollutants, evaluated with actual-vs-predicted plots.
6. **Clustering** — K-Means (k = 3) on scaled pollutant/location features to
   find natural spatial pollution groupings, cross-tabulated against the
   rule-based zones.
7. **Spatial surface** — interpolated PM10 contour map overlaid on an
   outline of India.

## Key Findings

- PM10 shows a moderate positive correlation with latitude and ozone.
- Ozone shows a slight negative correlation with longitude, hinting at
  regional variation.
- SO₂ correlates weakly with other variables (relatively independent).
- Overall inter-predictor correlation is low-to-moderate — limited
  multicollinearity, though still checked before modeling.
- Random Forest was the most robust of the three classifiers tested.

See `docs/project_presentation.pdf` for the full write-up, figures, and
model comparison.

## Tech Stack

- **Language:** R
- **Data wrangling:** `dplyr`, `tidyr`
- **Modeling:** `caret`, `randomForest`, `e1071` (SVM), `rpart`
- **Visualization:** `ggplot2`, `corrplot`, `rpart.plot`, base R plotting
- **Spatial interpolation:** `akima`, `maps`

## Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Open `notebooks/spatial_air_quality_zone_classification.ipynb` in
   [Google Colab](https://colab.research.google.com/) (with the R runtime)
   or Jupyter with an R kernel (`IRkernel`).
3. Install the required R packages (the first cell handles this):
   ```r
   install.packages(c("tidyverse", "caret", "randomForest", "e1071",
                       "corrplot", "ggplot2", "rpart.plot", "akima", "maps"))
   ```
4. Make sure `data/aqi_data.csv` is accessible to the notebook (update the
   `read.csv(...)` path if you moved the file), then run all cells.

## Team — AQI Analytics

| Name | Roll No. | Branch |
|---|---|---|
| Mayank Raj | 23114046 | Civil |
| Aniket Singh Rathour | 23114901 | Civil |
| Parasa Srikara Kashyap | 23114058 | Civil |
| Siva Rama Krishna Yelam | 23114077 | Civil |
| Karri Pavithra | 23114035 | Civil |

## Future Work

- Cross-validate models for more robust performance estimates
- Add temporal features (hour, day, season) and monitor for data drift
- Explore ensemble methods for improved accuracy
- Deploy the model for real-time AQI prediction with automated alerting

## License

This project is released under the [MIT License](LICENSE).
