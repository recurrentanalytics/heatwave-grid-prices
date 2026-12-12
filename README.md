# heatwave-grid-prices

Do German day-ahead power prices rise during heatwaves? This is a small exploratory study in four notebooks, using Open Power System Data (OPSD). It is not a finished result: the price sample that overlaps with heatwaves is too small for that (see Limits).

## What it does

1. **Prices** (`01_download_and_prepare_data.ipynb`): hourly day-ahead prices for the DE-LU bidding zone from the OPSD time series package.
2. **Temperature** (`02_weather_from_opsd..ipynb`): hourly country-mean 2 m temperature for Germany from the OPSD weather package, 2015 to 2019.
3. **Heatwave flag** (`03_define_heatwaves_and_merge.ipynb`): a day counts as a heatwave day if the daily maximum of the country-mean temperature is at least 30 °C, in a run of at least three such days (`src/heatwave_defs.py`). This finds 21 heatwave days in 2015 to 2019.
4. **Analysis** (`04_basic_analysis.ipynb`): peak hours (08:00 to 20:00 UTC) on heatwave days are compared with other days. Then an OLS regression of price on the heatwave flag, hour and weekday dummies, load, and wind and solar output from OPSD.

## What came out, and how far it goes

- In peak hours, the mean price was 51.34 EUR/MWh on heatwave days and 44.10 EUR/MWh on other days (notebook 04).
- With load, wind and solar as controls, the heatwave coefficient is 6.50 EUR/MWh (notebook 04, R² 0.689).

## Limits

- **Small sample.** OPSD carries DE-LU prices only from October 2018. All price comparisons therefore rest on 7 heatwave days, all in 2019: 23 to 26 July and 26 to 28 August. That is 91 peak hours. There are no standard errors or robustness checks yet, so the 6.50 EUR/MWh is an observation from one summer, not an estimate to rely on.
- **Crude temperature measure.** A country-mean temperature with a fixed 30 °C threshold misses regional heat and differs from official heatwave definitions.
- **Data gaps.** OPSD's price series and weather package end in 2020, so the study cannot be extended with this source as it stands.

## Run

```bash
conda env create -f environment.yml
conda activate heatwave-grid-prices
pip install statsmodels seaborn pyarrow   # used by the notebooks, not yet in environment.yml
jupyter lab
```

Put the OPSD files in `data/raw/`: `time_series_60min_singleindex.csv` from the time series package and `weather_data.csv` from the weather package (2020-09-16). Processed parquet files are already included under `notebooks/data/processed/`.

The notebooks still contain a hard-coded local path (`sys.path.append(...)`). Change it to your checkout, or run from the repo root.

## Data

Open Power System Data: time series and weather data packages. Check each package's licence and source attribution before reusing the processed files.
