# Sliding-Window Signatures for Time Series: Application to Electricity Demand Forecasting ✍️

Code to reproduce the results of the paper "Sliding-Window Signatures for Time Series: Application to Electricity Demand Forecasting", Nina Drobac, Margaux Brégère, Joseph de Vilmarest, Olivier Wintenberger. 

---

## Code Structure 🗂️

```text
code/
├── data/   # Data set on demand and temperature
├── src/    # Source code
│ ├── init.py
│ ├── signatures.py # Compute sliding-window signatures
│ ├── ridge_signatures.py   # Ridge regression on signatures
│ ├── simulation.py # Synthetic data generation
│ ├── baselines.py  # Baseline models for real and synthetic data
│ ├── utils.py  # Exponential smoothing and plot functions
│ └── imports.py    # Import libraries
├── experiments/    # Jupyter notebooks for experiments
│ ├── exp1_synthetic_data.ipynb # Capturing temporal and non-linear dependencies.
│ ├── exp2_synthetic_data.ipynb # Optimal sliding window size.
│ └── exp3_synthetic_data.ipynb # Optimal signature truncation order.
│ └── exp4_real_data.ipynb  # Electricity demand forecasting on real data.
└── requirements.txt # Python dependencies
```

### Install requirements ⚙️
```bash
pip install -r code/requirements.txt
```

⚠️ **IMPORTANT Note on** `iisignature`:  
This project uses a modified version of `iisignature` from [Pull Request #25](https://github.com/bottler/iisignature/pull/25), which introduces double outputs in `sigjoin` and `sigcombine`.  
This version is installed automatically via the `requirements.txt` file.  

### Running Experiments ▶️🚀

Each experiment presented in the paper has a corresponding Jupyer Notebook that can be launched to reproduce the results.

### Data 💾

The real data set can be found in `data.csv`. It contains information on `Temperature` and `Consumption` (electricity demand), as well as the `DateTime` of the data point and its corresponding `HalfHour` (labels between 0 and 47). The synthetic data sets are generated using the functions from `simulation.py` inside each notebook.



