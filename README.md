# PBLH–AOD Analysis: Nevada/Great Basin 2020 Wildfire Season

## 1. Summary

This project asks whether planetary boundary layer height (PBLH) is associated with aerosol optical depth (AOD) over Nevada and the Great Basin during the May to October 2020 wildfire season. Group comparisons without control variables show some association between PBLH and AOD, but PBLH was not a significant predictor in the multivariable regressions. Fire radiative power (FRP, from NASA FIRMS) was strongly associated with AOD and ranked first in Random Forest feature importance. Out-of-sample predictive skill was weak (Section 4).

*Course project, Atmospheric Sciences, University of Nevada, Reno (2026).*

## 2. Background / Motivation

- Air quality degradation from wildfire smoke has become an increasingly severe problem across the western United States, and 2020 was one of the most extreme fire seasons on record (e.g., California's August Complex fire, whose smoke plume spread across much of the western U.S.).
- Aerosol Optical Depth (AOD) is a satellite-derived proxy for atmospheric aerosol/smoke concentration, allowing air quality to be estimated even in regions with sparse ground-based monitoring.
- A common expectation is that a shallow boundary layer traps pollutants near the surface and raises AOD. This project tests that expectation for one region and fire season, and compares it with fire intensity.

## 3. Data & Methodology

**Data sources**

| Source | Content | Notes |
|---|---|---|
| MODIS (MYD04_L2, Aqua) | AOD | NASA Earthdata; 327 of 367 granules loaded successfully |
| ERA5 reanalysis (Copernicus CDS) | PBLH (blh), wind (u10/v10), 2m temperature, solar radiation (SSRD), precipitation (tp) | Hourly data aggregated to daily |
| NOAA / ASOS ground stations | Temperature validation, wind direction (drct) | 22 ASOS stations across Nevada |
| NASA FIRMS (MODIS_SP) | Fire location (lat/lon) + FRP (fire radiative power) | Retrieved in 5-day chunks due to the source's day_range limit |

**Methods**
- Descriptive statistics / ANOVA / Welch's t-test / Cohen's d for group comparisons
- OLS regression with **HAC (Newey-West) standard errors** to correct for residual autocorrelation
- Random Forest with **TimeSeriesSplit** cross-validation, respecting the temporal structure of the data
- Ridge / Lasso regularized regression as alternative models and for independent feature selection
- **Deduplication** of the sample from the granule level to the date level
- Haversine distance from the domain center to each fire detection

## 4. Key Findings

| Variable | Result |
|---|---|
| PBLH, multivariable regression | Not significant: granule level p = 0.53 (HAC 0.57); date level with fire variables p = 0.68 (HAC 0.70). Lasso set its coefficient to zero in the date-level model. |
| PBLH, group comparisons (no controls) | ANOVA across PBLH bins is significant (granule level p = 0.0004; date level p = 0.0033), although mean AOD does not change monotonically with PBLH. A 90th-percentile extreme-event t-test was significant at granule level (p = 0.0017) but not at date level (p = 0.115). Date-level high/low AOD comparisons were significant at the 20/80 (p = 0.030) and 25/75 (p = 0.041) splits but not at three other splits, without correction for multiple comparisons. |
| Fire radiative power | Date-level OLS including fire variables: in-sample R² = 0.445, FRP p < 0.00001. Date-level Random Forest: importance 0.487 for FRP and 0.028 for PBLH. |
| Temperature | Significant in the granule-level weather-only regression (p = 0.001; HAC 0.023), not significant in the date-level regression with fire variables (p = 0.34; HAC 0.42). Temperature may partly reflect fire activity, but the two models also differ in sample. |

### Out-of-sample performance (Random Forest, chronological splits)

| Setting | 5-fold TimeSeriesSplit mean R² | Held-out R² (last 20%) |
|---|---|---|
| Granule level (325 rows), weather variables including precipitation, no fire variables | -0.186 | -0.243 |
| Date level (177 days), with fire variables | -0.348 | 0.100 |

The two rows differ in both the sample and the predictors, so the change between them cannot be attributed to the fire variables alone. With a negative cross-validation mean in both settings, these models should not be used for forecasting.

**Conclusion**: within this season and region, fire intensity is strongly associated with AOD. The evidence for an independent PBLH effect is weak: associations appear in some uncontrolled comparisons and disappear in multivariable models. This is an observational result and does not establish causation.

## 5. Methodological Checks

1. **Repeated dates**: the 327 granule-level rows cover only 178 dates, and rows from the same date share identical daily weather values. The analysis was repeated with one row per date, which removed the significance of the extreme-event PBLH t-test.
2. **Temporal leakage**: an earlier version evaluated Random Forest with a random train/test split and shuffled K-fold cross-validation (test R² 0.561, cross-validation mean 0.213), which let neighboring days fall on both sides of the split. With chronological, date-grouped splits (weather-only inputs, with wind direction and precipitation added), the cross-validation mean was -0.186 and the held-out R² was -0.243. The earlier values should be disregarded.
3. **HAC (Newey-West) correction**: Durbin-Watson statistics of about 1.17 to 1.33 indicated residual autocorrelation, so models were refit with HAC standard errors. In the date-level model with fire variables, the conclusions for PBLH, temperature and FRP were unchanged, while solar radiation (p = 0.057 to 0.030) and precipitation (p = 0.263 to 0.044) moved below 0.05.
4. **Missing data**: 40 of 367 MODIS granules did not enter the analysis, and 6 dates have no usable AOD. Several of those dates had high fire activity, including 2020-09-21. With so few dates, the direction and size of any resulting bias are unknown.
5. **Alternative models**: on the same date-level splits, Ridge and Lasso had lower mean R² (-0.391 and -0.757) than Random Forest (-0.348). None of the three had positive mean skill.

## 6. Limitations

- The date-level sample is small (178 days; 177 in the regression after dropping rows with missing inputs).
- Cross-validation of the date-level Random Forest is unstable and negative on average (mean R² -0.348, standard deviation 0.274; four of five folds below zero). Fire activity and AOD levels differ strongly between folds.
- Only one fire season (2020) was analyzed.
- Bias from missing satellite retrievals was examined descriptively and not corrected.
- FRP importance and the regression R² are in-sample quantities.
- The analysis is observational and cannot establish causation.

## 7. How to Reproduce

**Required packages**
```
pip install -r requirements.txt
```

**Step 1 — Set up credentials** (loaded from environment variables, never hardcoded)
- NASA Earthdata: register at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov) and generate a bearer token
- CDS API: register at [cds.climate.copernicus.eu](https://cds.climate.copernicus.eu) and generate an API key
- NASA FIRMS: register at [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov) and generate a MAP_KEY

Store these in local files rather than pasting them into code, and load them into the environment only when needed:
```bash
echo -n "your_token" > ~/.nasa_earthdata_token && chmod 600 ~/.nasa_earthdata_token
export NASA_EARTHDATA_TOKEN="$(cat ~/.nasa_earthdata_token)"
export CDS_API_KEY="your_cds_key"
export FIRMS_MAP_KEY="your_firms_key"
```

**Step 2 — Download the data**
```bash
jupyter nbconvert --to notebook --execute --inplace 01_data_download.ipynb
```
This downloads MODIS (367 granules), ERA5 (wind, PBLH, temperature, solar radiation), and NOAA/ASOS data into the `data/` directory. **The ERA5 total precipitation file is not downloaded by either notebook**: obtain hourly `total_precipitation` for the same domain and period from the Copernicus CDS and save it as `data/ERA5/era5_nevada_tp_202005_10.nc` before Step 3. (If `~/.cdsapirc` is already configured, ERA5 downloads will work without `CDS_API_KEY` being set.) FIRMS fire data is **not** downloaded here — see Step 3.

**Step 3 — Run the analysis**
```bash
export FIRMS_MAP_KEY="your_firms_key"
jupyter nbconvert --to notebook --execute --inplace "02_data_analysis.ipynb"
```
This notebook runs the analysis in order: preprocessing, statistical tests, regression/tree models, and the robustness diagnostics (deduplication, temporal-leakage correction, HAC, missing-data analysis). It also downloads the NASA FIRMS fire location/FRP data itself (Cell 37–38, skipped automatically if `data/FIRMS/fires_nevada_202005_10.csv` already exists), so `FIRMS_MAP_KEY` must be set in the environment before running this notebook.
