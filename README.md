# Wind Turbine Power and Energy Regression

Predicts the output power and short-term energy yield of a wind turbine from wind speed, using regression models fitted to wind turbine SCADA data. A Flask web app serves the predictions.

## Data

[Wind Turbine SCADA Dataset](https://www.kaggle.com/berkerisen/wind-turbine-scada-dataset) on Kaggle (`T1.csv`, 10-minute records). The model uses two columns: wind speed (m/s, column 3) and LV active power (kW, column 2). Negative power readings are taken as their absolute value.

`data.pkl` is a pickled pandas DataFrame of `T1.csv`, created by `data.py`.

## Power model

Output power is predicted piecewise from wind speed v:

| Wind speed (m/s) | Prediction |
|---|---|
| v < 3 | 0 kW (below cut-in) |
| 3 <= v < 12 | Degree-3 polynomial regression of power on wind speed, fitted to all records |
| 12 <= v < 17 | Linear regression of power on v cubed, fitted to records with v > 12 |
| v >= 17 | 3400 kW (fixed rated output) |

## Energy model

The user gives three wind speeds measured 10 minutes apart. The code:

1. Estimates the wind speed rate of change from the two 10-minute differences.
2. Extrapolates wind speed linearly in 10-minute steps for the next 2 hours (13 points).
3. Predicts power at each point with the power model.
4. Integrates power over the 2 hours with the trapezoidal rule (kWh per 10-minute step = mean power / 6).
5. Reports half of the 2-hour total, which is the mean energy per hour in kWh.

## Repository contents

| Path | Content |
|---|---|
| `ENERGY-POWER-PREDICTION.ipynb` | Notebook that fits the models on `T1.csv` and prompts for wind speeds |
| `app.py` | Flask app with power and energy prediction pages |
| `data.py` | Converts `T1.csv` to `data.pkl` |
| `data.pkl` | Pickled dataset used by `app.py` |
| `templates/`, `static/` | HTML templates and assets for the web app |
| `Procfile` | Process definition for running under gunicorn |
| `DOCS/` | Project report (PDF) and presentation (PPTX) |

## How to run

Install the dependencies (Python 3):

```
pip install -r requirements.txt
```

### Notebook

Download `T1.csv` from the Kaggle link above into the repository folder, then open `ENERGY-POWER-PREDICTION.ipynb` in Jupyter and run all cells. The last cells prompt for three wind speeds and print the predicted energy.

### Web app

`app.py` loads the dataset from a hard-coded path, `C:\app\IBM-master\data.pkl`. Change that line to point to the `data.pkl` in this repository, for example:

```python
data = pickle.load(open('data.pkl', 'rb'))
```

Then start the app:

```
python app.py
```

Open http://127.0.0.1:5000. The power page takes one wind speed (m/s) and returns power (kW). The energy page takes three wind speeds 10 minutes apart and returns energy (kWh). To run with gunicorn instead, use `gunicorn app:app`.

## Project report

[DOCS/project_report.pdf](DOCS/project_report.pdf)
