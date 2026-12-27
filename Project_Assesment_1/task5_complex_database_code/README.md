# AeroFlow

ADS-B traffic and congestion analysis: Hadoop Streaming and Spark pipelines, a next-hour forecasting model,
and a Flask dashboard with an interactive world map.

## Quick start (Ubuntu / WSL or any machine with Python 3.9+)
    pip install -r requirements.txt
    python3 hadoop/run_hadoop.py --local      # builds data/v2/ (use no flag to use real Hadoop if installed)
    python3 ml/train_forecast.py              # needs data/v2/features_hourly.csv, made by the Spark step
    python3 backend/app.py                    # open http://127.0.0.1:5000

`data/v2/` already contains the outputs of every step, so the dashboard runs straight after `pip install`.
Spark step: `pip install -r requirements-spark.txt` then `python3 spark/spark_analysis.py` (Java 8, 11 or 17 for Spark 3.5).
HDFS step: `bash scripts/hdfs_setup.sh`. Details are in `docs/RUNNING.md`.

## Folders
| Folder | Contents |
|---|---|
| `hadoop/` | Streaming mapper, reducer and the driver that submits the job |
| `spark/` | Spark SQL, DataFrame and RDD versions of the same analysis, plus a lazy evaluation demo |
| `ml/` | `train_forecast.py` (next-hour forecast) and the saved model and metrics in `models_v2/` |
| `backend/`, `frontend/` | Flask API and the dashboard (world map, forecast, pipeline, flights, analytics) |
| `data/v2/` | All generated outputs |
| `docs/` | `PROJECT_ANALYSIS.md`, `RUNNING.md`, `VIVA_ANSWERS.md` |
| `legacy/` | The original project exactly as uploaded, still runnable on its own |

The dashboard needs an internet connection for the map tiles only.
The saved `forecast_model.pkl` was made with scikit-learn 1.9; the dashboard does not load it (it shows stored test
predictions), and `python3 ml/train_forecast.py` recreates it for your version.
