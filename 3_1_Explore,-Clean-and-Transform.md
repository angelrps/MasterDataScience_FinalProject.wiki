* [1_Weather Data](#1_Weather-Data)
* [2_Taxis Data](#2_Taxis-Data)

# 1_Weather Data
This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Weather_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Weather_Clean_Transform.ipynb).

In this notebook I study, clean and transform the weather dataset ``./data/NOAA_CentralPark_Weather.csv`` downloaded from [NOAA](https://www.ncdc.noaa.gov/cdo-web/datasets#LCD) (National Centers for Environmental Information).

It contains 124 fields, including hourly precipitation values from 2017, 2018 and 2019, which is what I am interested in.

### Actions and insights:
1. The dataset was generally quite clean and had **36035 records**.
2. I only explored these two columns: ``DATE`` and ``HourlyPrecipitation``.
```python
dfw = pd.read_csv('../data/NOAA_CentralPark_Weather.csv',
                  low_memory=False,
                  sep=',')
dfw = dfw[['DATE','HourlyPrecipitation']]
```
3. The field of interest (``HourlyPrecipiation``) had **5936 NaNs** (16% of total rows). I **replaced this NaNs with ``0``**.
```python
dfw['HourlyPrecipitation'].fillna('0.00', inplace=True)
```
4. 2103 rows (6%) of ``HourlyPrecipiation`` were marked as ``T``, which stands for "*trace* amounts of precipitation". A *trace* is such a tiny precipitation that I also **replaced this values with ``0``**.
```python
dfw.loc[(dfw.HourlyPrecipitation == 'T'), 'HourlyPrecipitation'] = '0.00'
```
5. I also found some trailing ``'s`` in a few ``HourlyPrecipiation`` records. This was throwing an error when trying to convert the data type to numeric, so I **stripped these trailing ``'s`` out** before casting to numeric.
```python
dfw['HourlyPrecipitation'] = dfw['HourlyPrecipitation'].str.replace('s', '')
```
6. I **converted ``DATE`` into periods of one hour** so they match how the taxis data would be structured.
```python
dfw['DATE'] = pd.to_datetime(dfw['DATE'])
dfw['HourlyPrecipitation'] = pd.to_numeric(dfw['HourlyPrecipitation'])

dfw.set_index('DATE', inplace=True)
dfw = dfw.to_period("H")
dfw = dfw.resample('H').sum()
dfw.reset_index(level=0, inplace=True)
```
7. I **renamed the columns to ``date`` and ``precipitation``**.
```python
dfw = dfw.rename(columns={'DATE':'datetime','HourlyPrecipitation':'precipitation'})
```
8. Finally I **exported the table to ``../data/Data_Weather_Cleaned.csv``**.
```python
dfw.to_csv('../data/Data_Weather_Cleaned.csv', index = False, header=True)
```

# 2_Taxis Data
This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Taxis_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Taxis_Clean_Transform.ipynb).