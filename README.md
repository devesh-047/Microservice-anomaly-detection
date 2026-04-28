# Notebooks Repository

This repository contains trained anomaly detection models (e.g., ResNet, LSTM, XGBoost) for memory anomalies and login failures. It includes Jupyter Notebooks for training traces and scripts to deploy these models to a Raspberry Pi environment.

## Overview
- **Models**: Includes PyTorch (`.pth`) and XGBoost (`.pkl`/`.json`) model files for binary and multi-class evaluations.
- **Notebooks**: Contains training logs, trace analysis, and metric combination notebooks.
- **Scripts**: Includes various python scripts (`update_nb.py`, `fix_notebook.py`, etc.) to clean, fix, and update the notebooks, as well as to generate self-contained deployment bundles.

## Setup
1. Clone the repository.
2. It's recommended to create a virtual environment.
3. Install the necessary dependencies using pip:
   ```bash
   pip install -r requirements.txt
   ```

## Raspberry Pi Deployment
Run `test_script.py` or the final cells in the notebooks to automatically generate a `test_dir` or `rpi_deployment` directory containing all files required to run the trained XGBoost models on a Raspberry Pi.
