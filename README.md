# Project Star Gazer

## Overview

Project Star Gazer investigates nighttime radiance around Merced, California, and explores the relationship between population and artificial nighttime lighting.

## Research Objectives

- Visualize nighttime radiance around Merced.
- Identify areas with relatively low nighttime radiance.
- Investigate the relationship between population and radiance.
- Compare Linear Regression and Decision Stump Regression.

## Dataset

This project uses the 2025 VIIRS Annual Nighttime Lights dataset provided by the Earth Observation Group.

Source: https://eogdata.mines.edu/products/vnl/

The original global GeoTIFF is excluded from this repository due to its file size.

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Rasterio

## Installation

Install the required dependencies using:

`python -m pip install -r requirements.txt`

Open `analysis.ipynb` using Jupyter Notebook or Visual Studio Code.

Download the 2025 annual average VIIRS GeoTIFF from the dataset source, extract it, and place it in the `data/Raw/` directory before running the notebook.

## Results

Linear Regression achieved a leave-one-out cross-validation MAE of 3.1761, compared to 8.2151 for the Decision Stump model.

The results suggest a positive association between population and nighttime radiance, although the small sample of three communities limits prediction reliability.

## Future Development

Future improvements may include additional population data, weather conditions, geographic features, and an interactive website for identifying potential stargazing locations.