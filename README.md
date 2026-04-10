# Physiological Signal Time-Series Analysis
### ECG Arrhythmia Detection via ARIMA Modeling & Anomaly Detection — MIT-BIH Database (PhysioNet)

---

## Overview

This project applies time-series statistical methods to continuous ECG waveform data from the MIT-BIH Arrhythmia Database (PhysioNet) to model heart rate dynamics and detect clinically significant signal deviations. The analytical pipeline — stationarity testing, ARIMA modeling, and residual-based anomaly detection — is directly applicable to the kind of bedside monitoring and alarm system challenges faced in clinical research settings.

**Core questions explored:**
- Are ICU-style physiological signals stationary, and what preprocessing is required before modeling?
- Can ARIMA models accurately forecast short-horizon heart rate trends from continuous ECG data?
- Can residual-based thresholds reliably flag anomalous signal windows analogous to clinical alarm triggers?

---

## Dataset

**MIT-BIH Arrhythmia Database**
- Source: [PhysioNet](https://physionet.org/content/mitdb/1.0.0/)
- 48 half-hour ECG recordings from 47 subjects
- Sampled at 360 Hz, two-lead annotations
- No data use agreement required — freely available
- Citation: Moody GB, Mark RG. The impact of the MIT-BIH Arrhythmia Database. *IEEE Eng in Med and Biol* 20(3):45-50 (May-June 2001).

> **Note:** Raw data files are not committed to this repository per PhysioNet's redistribution terms. See [Data Setup](#data-setup) below for download instructions.

---

## Methods

| Step | Technique | Purpose |
|------|-----------|---------|
| Signal loading | `wfdb` Python library | Read PhysioNet waveform + annotation files |
| Preprocessing | Interpolation, resampling | Handle missing values, normalize sampling rate |
| Stationarity | ADF test, KPSS test | Determine differencing order for ARIMA |
| Diagnostics | ACF / PACF plots | Identify AR and MA lag orders |
| Modeling | AR, MA, ARIMA (manual + auto) | Fit and compare models via AIC/BIC |
| Validation | Ljung-Box test, residual plots | Confirm white-noise residuals |
| Forecasting | Out-of-sample prediction intervals | Evaluate model generalizability |
| Anomaly detection | Residual threshold (mean ± 2.5σ) | Flag clinically significant deviations |

---

## Repository Structure

```
physionet-ecg-timeseries/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── .gitkeep
│   └── README.md              # Download instructions
│
└── notebooks/
    ├── 01_data_exploration.ipynb
    ├── 02_preprocessing_stationarity.ipynb
    ├── 03_arima_modeling.ipynb
    └── 04_anomaly_detection.ipynb
```

---

## Notebooks

| Notebook | Description |
|----------|-------------|
| `01_data_exploration` | Load ECG records with `wfdb`, visualize raw signals, inspect sampling rate, annotations, and signal quality |
| `02_preprocessing_stationarity` | Handle missing values, extract RR intervals / heart rate, run ADF and KPSS stationarity tests, plot ACF/PACF |
| `03_arima_modeling` | Fit AR, MA, ARIMA models; compare AIC/BIC; validate residuals; generate forecasts with prediction intervals |
| `04_anomaly_detection` | Apply residual-based threshold detection; visualize flagged windows; discuss clinical alarm analogy |

---

## Key Findings

*To be updated as analysis is completed.*

- ARIMA order selection: TBD
- Forecast performance (MAE/RMSE): TBD
- Anomaly detection threshold and flag rate: TBD

---

## Data Setup

**Step 1 — Install the `wfdb` downloader:**
```bash
pip install wfdb
```

**Step 2 — Download records directly in Python:**
```python
import wfdb
# Download a single record (e.g., record 100)
wfdb.dl_database('mitdb', dl_dir='data/', records=['100'])

# Or download all 48 records
wfdb.dl_database('mitdb', dl_dir='data/')
```

**Step 3 — Verify:**
```bash
ls data/
# Should show: 100.atr, 100.dat, 100.hea, ...
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/Fei-p/physionet-ecg-timeseries.git
cd physionet-ecg-timeseries

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download data (see Data Setup above)

# 4. Launch notebooks in order
jupyter notebook notebooks/
```

---

## Requirements

See `requirements.txt`. Core dependencies:

| Library | Purpose |
|---------|---------|
| `wfdb` | PhysioNet waveform I/O |
| `pandas` / `numpy` | Data manipulation |
| `statsmodels` | ARIMA, ADF test, ACF/PACF |
| `matplotlib` / `seaborn` | Visualization |
| `scipy` | Statistical tests |
| `pmdarima` | Auto ARIMA order selection (optional) |

Python 3.10+ recommended.

---

## Relevance to Clinical Monitoring

The anomaly detection component of this project is directly analogous to the alarm generation challenge in bedside patient monitoring — a central problem in clinical biosignal research. By modeling expected signal behavior with ARIMA and flagging statistically significant residual deviations, this pipeline mirrors the core logic of threshold-based alarm systems, with a statistical foundation that can be tuned to reduce false alarm rates.

---

## Author

**Feini Pek**
MS Statistics, UC Davis | [GitHub](https://github.com/Fei-p) 
