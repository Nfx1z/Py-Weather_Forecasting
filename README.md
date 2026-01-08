# Rainfall 12-Hour Forecasting using Enhanced Meteorological Data

This repository contains a 12-hour ahead rainfall forecasting pipeline using enhanced meteorological data. The pipeline uses ERA5-Land data and cloud cover data to predict the rainfall in the next 12 hours. The pipeline is implemented using Python and uses the XGBoost library for the model training.

## Installation

To install the pipeline, clone the repository and install the required packages using pip:
```bash
git clone https://github.com/Nfx1z/Py-Weather_Forecasting.git
cd Py-Weather_Forecasting
pip install -r requirements.txt
```

>[!IMPORTANT]
> The pipeline requires the ERA5-Land [ECMWF/ERA5_LAND/HOURLY](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_HOURLY) and MODIS cloud cover data [MODIS/061/MOD09GA](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD09GA).\
> Make sure to have the Google Earth Engine API set up and authenticated before running the pipeline.

Put your own project ID in the `.env` file with the name `GEE_PROJECT_ID`.

## Dataset 

The pipeline uses the ERA5-Land dataset for the meteorological data and the MODIS cloud cover dataset for the cloud cover data. The dataset is downloaded using the Google Earth Engine API. The band that use here are:

### ERA5-Land: 
- `total_precipitation`
- `temperature_2m`
- `dewpoint_temperature_2m`
- `relative_humidity_2m`
- `surface_pressure`
- `u_component_of_wind_10m`
- `v_component_of_wind_10m`
- `u_component_of_wind_10m`
- `v_component_of_wind_10m`
- `wind_speed_m_per_s`
- `wind_direction_deg`
- `total_evaporation`
- `soil_moisture`
- `surface_solar_radiation_downwards`
- `surface_thermal_radiation_downwards`

### MODIS Cloud Cover:
- `state_1km`