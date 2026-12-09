# Tetouan Power Consumption Forecasting

This project forecasts Zone 1 power consumption in Tetouan from historical readings and weather measurements. The notebook compares SimpleRNN, LSTM, and GRU models with persistence and same-time-yesterday baselines.

## Project files

- `Tetouan_Forecasting.ipynb` — data preparation, model training, evaluation, plots, and interpretation.
- `Tetuan City power consumption.csv` — the dataset used by the notebook.
- `requirements.txt` — Python dependencies.

The assignment PDF is kept locally and excluded from Git.

## Run the notebook

From the repository directory, create an environment and install the dependencies.

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

macOS or Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Open `Tetouan_Forecasting.ipynb` in a Jupyter-compatible editor, select the `.venv` Python kernel, and run its cells in order.

The CSV must remain beside the notebook. Training all model configurations can take time, especially without a GPU.

## Experiments

- Forecast the next 10-minute reading and the next six readings from a 24-hour history.
- Compare 6-hour, 24-hour, and 48-hour input windows for each recurrent model.
- Tune the LSTM using validation data, then evaluate on a chronological test split.
- Retrain the LSTM without weather inputs to measure their effect.
- Report MAE, RMSE, and MAPE, along with loss curves and a test-week forecast plot.

The notebook uses chronological train, validation, and test splits, fits scaling parameters on training data only, and keeps Zone 2 and Zone 3 consumption out of the inputs.

## Results from the saved run

With a 24-hour window, the LSTM achieved a test MAE of **260.7** for the next reading and **689.6** for the next six readings. In the window comparison, the 48-hour GRU had the lowest six-reading MAE at **628.9**. These are single-seed results; see the notebook for the full comparison and limitations.
