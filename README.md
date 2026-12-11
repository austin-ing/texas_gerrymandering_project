# Partisan Redistricting and Hispanic Voters in Texas

CS 439, Fall 2026 · Austin Ing and Bono Kolinjavadi

Compares majority-Hispanic areas in Texas (partisan 2021 map) with California (independent commission) in the 2016, 2020 and 2024 presidential elections.

## Data

Uses data from Dave's Redistricting App (https://davesredistricting.org), included in `texas_data/` and `california_data/`. Column definitions are in `Demographics README` and `Election README`.

## Setup


Libraries used:

Python 3.14
pandas==3.1.2
numpy==2.5.5
matplotlib==3.11.2
seaborn==0.13.2
statsmodels==0.15.0
scikit-learn==1.9.1
scipy==1.18.1
ipykernel==7.4.0

## How to run

Run in this order. In each notebook choose RUN ALL.

1. `data_cleaning.ipynb` creates `clean_texas_data.csv` and `clean_california_data.csv`
2. `eda.ipynb` exploratory analysis and charts
3. `predictions.ipynb` models and report results

No API keys needed.