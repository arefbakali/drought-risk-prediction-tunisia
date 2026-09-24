# Drought Risk Prediction in Tunisia

## Project Date

**May 2026**

## Overview

This project focuses on drought risk prediction in Tunisia using Machine Learning, Deep Learning and spatial visualization. The objective is to model drought-related risk from climatic, temporal and spatial variables, compare several predictive approaches, and generate a territorial interpretation of drought exposure across Tunisian governorates.

The project follows a complete modeling workflow: tabular Machine Learning models, clustering enrichment, neural networks, temporal LSTM forecasting, and interactive cartographic visualization.

## Project Context

Drought is a major environmental and agricultural challenge, especially in regions exposed to climate variability. Predicting drought risk can support decision-making by identifying areas that may require more attention in terms of water resource management, agriculture and environmental monitoring.

This project investigates the following question:

> Can Machine Learning and Deep Learning models predict drought risk in Tunisia using climatic, temporal and spatial indicators?

## Dataset

The project uses the `ex16_secheresse_spi.csv` dataset.

* Number of observations: **2520**
* Number of columns: **32**
* Period covered: **15/01/2017 to 15/09/2025**
* Missing values: **No missing values detected**
* Geographic scope: **Tunisia**

Main types of variables:

* Climatic indicators
* Temporal lag variables
* Monthly variables
* Latitude and longitude
* UTM coordinates
* Drought-related target variables

The dataset is stored in the `data/` folder:

```text
data/ex16_secheresse_spi.csv
```

## Methodology

The project is divided into four modeling stages and one spatial visualization stage.

### Part A — Baseline Tabular Models

Random Forest and XGBoost were trained as baseline models to predict the tabular drought risk score.

### Part B — KMeans Enrichment

A `cluster_kmeans` feature was added after selecting the number of clusters using the elbow method and silhouette score.

### Part C — MLP Modeling

A Multi-Layer Perceptron was trained in two versions:

* Non-tuned MLP
* Tuned MLP with different architectures, dropout rates and learning rates

### Part D — LSTM Temporal Modeling

LSTM models were trained on temporal sequences to predict drought risk for the next three months.

Two versions were compared:

* Non-tuned LSTM
* Tuned LSTM with different sequence lengths and architectures

### Spatial Visualization

A final drought risk map was generated using geographic coordinates and UTM 32N projection to visualize predicted risk levels by governorate.

## Models Compared

| Stage | Model                  |
| ----- | ---------------------- |
| A     | Random Forest          |
| A     | XGBoost                |
| B     | Random Forest + KMeans |
| C     | MLP                    |
| C     | Tuned MLP              |
| D     | LSTM                   |
| D     | Tuned LSTM             |

## Results

### Tabular Prediction Results

| Model                  |    MAE |    RMSE |     R² |
| ---------------------- | -----: | ------: | -----: |
| Random Forest          | 8.7580 | 10.8990 | 0.8210 |
| XGBoost                | 9.0084 | 11.1939 | 0.8111 |
| Random Forest + KMeans | 8.7586 | 10.9129 | 0.8205 |
| MLP                    | 8.8447 | 11.0122 | 0.8172 |
| Tuned MLP              | 8.7848 | 10.9792 | 0.8183 |

The best tabular model was **Random Forest**, with an R² score of **0.8210**.

### Temporal Prediction Results

| Model      |    MAE |   RMSE |     R² |
| ---------- | -----: | -----: | -----: |
| LSTM       | 4.2727 | 5.3290 | 0.9464 |
| Tuned LSTM | 4.0292 | 5.0346 | 0.9526 |

The best temporal model was the **Tuned LSTM**, reaching an R² score of **0.9526**.

> Note: The LSTM target is different from the tabular target, so the temporal models should not be compared directly with the tabular models.

## Key Insights

* Random Forest was the most reliable model for the tabular drought risk score.
* KMeans clustering did not significantly improve the predictive performance.
* The tuned MLP slightly improved over the basic MLP but did not outperform tree-based models.
* The tuned LSTM achieved the best numerical performance for temporal forecasting.
* The spatial visualization showed that drought risk is not homogeneous across Tunisia.
* Southern and inland governorates appear more exposed, while northern coastal regions show lower predicted risk.

## Visual Results

### Model Comparison

![Model Comparison](images/model_comparison.png)

### Feature Importance

![Feature Importance](images/feature_importance.png)

### LSTM Predictions vs Real Values

![LSTM Predictions](images/lstm_predictions.png)

### Drought Risk Map Preview

![Drought Risk Map](images/drought_map.png)

## Interactive Drought Risk Map

The interactive drought risk map is available here:

[Open the interactive map](https://arefbakali.github.io/drought-risk-prediction-tunisia/)

The interactive version allows users to explore drought risk scores by governorate directly on a web map.

## Project Structure

```text
drought-risk-prediction-tunisia/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── ex16_secheresse_spi.csv
│
├── notebooks/
│   └── drought_risk_prediction_tunisia.ipynb
│
├── reports/
│   └── drought_risk_report.pdf
│
├── docs/
│   └── index.html
│
└── images/
    ├── model_comparison.png
    ├── feature_importance.png
    ├── lstm_predictions.png
    └── drought_map.png
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/arefbakali/drought-risk-prediction-tunisia.git
cd drought-risk-prediction-tunisia
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Open the notebook

```bash
jupyter notebook notebooks/drought_risk_prediction_tunisia.ipynb
```

### 6. Open the interactive map locally

Open this file in your browser:

```text
docs/index.html
```

## Requirements

Main libraries used:

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* TensorFlow / Keras
* Matplotlib
* Seaborn
* Folium
* Plotly
* Jupyter

## Limitations

* The LSTM sequence size is limited.
* The project does not include walk-forward temporal validation.
* The dataset may contain synthetic or partially simulated features.
* External meteorological or satellite data could improve robustness.

## Future Improvements

* Add walk-forward validation for time series forecasting
* Integrate real meteorological and satellite data
* Improve spatial granularity beyond governorate-level visualization
* Deploy an interactive Streamlit dashboard
* Add model explainability for Random Forest and LSTM predictions

## Contact

- **GitHub:** https://github.com/arefbakali
- **LinkedIn:** https://www.linkedin.com/in/aref-bak-ali/
- **Email:** aref.bak-ali@dauphine.eu
- **Portfolio:** https://portfolio-aref.vercel.app/

## Author

**Aref Bak Ali**  
AI, Data Science & Agentic AI Student  
Université Paris Dauphine-PSL

