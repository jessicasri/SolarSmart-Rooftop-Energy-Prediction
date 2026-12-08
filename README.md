# SolarSmart – Rooftop Solar Energy Prediction

An end-to-end data analysis and machine learning project developed as part of the SolarSmart Hackathon. The project analyses rooftop solar generation data and builds a Linear Regression model to predict next-day electricity generation across multiple solar sites.

## Project Overview

The objective is to estimate the next day's rooftop solar electricity generation (kWh) using:

- Installed solar capacity (kW)
- Previous day's electricity generation (kWh)
- Next-day cloud forecast (%)

The project covers data cleaning, feature preparation, chronological model training, performance evaluation, and next-day predictions for 12 rooftop solar sites.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook / Google Colab
- Linear Regression
- Git and GitHub

## Dataset

The project uses two datasets:

**1. Rooftop Solar Generation Data.csv**

Contains historical rooftop solar generation records across 12 sites over 120 days.

Important columns:
- `site_id`
- `state`
- `city`
- `day_index`
- `installed_capacity_kw`
- `generation_kwh`
- `next_day_cloud_forecast_pct`

**2. Next Day Solar Inputs.csv**

Contains the latest available observations and next-day cloud forecasts for generating Day 121 predictions.

## Data Cleaning and Preprocessing

The following operations were performed:

- Removed 3 exact duplicate records.
- Processed missing and invalid generation readings.
- Retained valid zero-generation readings.
- Excluded training pairs where either day's generation was unavailable.
- Created consecutive-day training examples for the same site.
- Checked feature validity and capacity consistency.

### Data Preparation Summary

| Metric | Result |
|---|---:|
| Original rows | 1,443 |
| Exact duplicates removed | 3 |
| Rows after duplicate removal | 1,440 |
| Valid next-day examples | 1,410 |
| Pairs excluded due to unavailable generation | 18 |
| Valid zero-generation readings retained | 1 |

## Machine Learning Methodology

**Model:** Linear Regression

Only one machine learning model was trained, as required by the hackathon instructions.

### Input Features

1. `installed_capacity_kw`
2. `previous_day_generation_kwh`
3. `next_day_cloud_forecast_pct`

### Target Variable

`target_generation_kwh`

The target represents the actual electricity generated on the following day.

### Training and Testing Strategy

A chronological split was used to avoid training on future observations.

| Dataset | Target day range | Examples
