# Carbon Footprint Tracker

A final-year IoT and data-analysis project for collecting environmental sensor readings,
visualising them in a live dashboard, and exploring gas-level predictions with machine-learning models.

The system combines an ESP8266-based sensor node, PHP web services, a MariaDB/MySQL database,
and a browser dashboard. The database, server scripts, and raw sensor exports are kept private
and are not included in this public repository.

## Public Project Contents

- `co2_prediction_analysis_Final results.ipynb` - Jupyter notebook for analysing and comparing
  BiLSTM and XGBoost gas-level prediction models.

## Features

- Environmental sensor data collection
- Temperature, humidity, and gas-level monitoring
- Real-time gauges and historical charts
- CSV export of sensor readings
- CO2/gas-level prediction and model comparison
- Time-series analysis for IoT data

## System Overview

1. An ESP8266 sensor node collects temperature, humidity, and gas readings.
2. Readings are sent through an HTTP API.
3. PHP services store the readings in a MariaDB/MySQL database.
4. A dashboard retrieves recent readings and refreshes its charts and gauges.
5. Recorded data can be exported and used for model training and evaluation.

## Prediction Analysis

The Jupyter notebook compares:

- Bidirectional Long Short-Term Memory (BiLSTM)
- XGBoost

The analysis uses time-series gas and environmental readings to prepare sequences, train
models, generate predictions, and compare model performance.

## Requirements

### Python analysis

- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- scikit-learn
- TensorFlow/Keras
- XGBoost
- Matplotlib

### Private IoT application

- ESP8266
- PHP 8 with MySQLi
- Apache or another PHP-compatible web server
- MariaDB or MySQL

## Run the Analysis

1. Install Jupyter and the required Python packages.
2. Open `co2_prediction_analysis_Final results.ipynb`.
3. Run the notebook cells in order.
4. Supply an appropriate private dataset containing the required environmental and gas-level values.

## Privacy

The following implementation and data assets are intentionally excluded from this repository:

- Database schema and SQL dumps
- PHP ingestion, dashboard, and export scripts
- Raw sensor datasets
- Database credentials and login details
- Temporary office and editor files

Database credentials and private data must not be committed to source control.

## Future Improvements

- Add ESP8266 firmware and wiring documentation
- Support sensor calibration and unit metadata
- Add dashboard authentication
- Add secure HTTPS communication
- Add carbon-footprint estimates using validated conversion factors
- Schedule model retraining with new sensor data
- Add automated tests and deployment documentation
