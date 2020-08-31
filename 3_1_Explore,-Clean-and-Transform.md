* [1_Weather Data](#1_Weather-Data)
* [2_Taxis Data](#2_Taxis-Data)

# 1_Weather Data
This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Weather_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Weather_Clean_Transform.ipynb).

In this notebook I study, clean and transform the weather dataset ``./data/NOAA_CentralPark_Weather.csv`` downloaded from [NOAA](https://www.ncdc.noaa.gov/cdo-web/datasets#LCD) (National Centers for Environmental Information).

It contains 124 fields, including hourly precipitation values from 2017, 2018 and 2019, which is what I am interested in.

### Main actions and insights:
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

### Main actions and insights:
1. I used ``bash`` to check the file size. It was to big (7,63 GB), so I compressed it to ``bz2`` (797 MB). Due to its size, I also used ``bash`` to count lines (84.399.020) and explore the first lines to check separator and header.
    * Count lines. Result 84.399.020 lines.
```bash
!bzip2 2017_Yellow_Taxi_Trip_Data.csv
!bzcat -c ./2019_Yellow_Taxi_Trip_Data.csv.bz2 | wc -l
!bzcat ./2019_Yellow_Taxi_Trip_Data.csv.bz2 | head -n 5
```
2. In order to explore, clean and transform such a big dataset I took a 10.000 lines sample.
```python
year = 2017
dfsample = pd.read_csv('../data/'+str(year)+'_Yellow_Taxi_Trip_Data.csv.bz2', sep=',',
                       nrows=9999)
dfsample = dfsample.rename(columns={'PULocationID':'LocationID'})
```
**3.** I found trips with 0 ``trip_distance`` (6%). I also found negative ``fare_amount`` values (0.9%). I consider these measurement errors so:
    * I removed all trips with trip_distance < 0.06 (100 meters).
    * I removed records with ``fare_amount`` values > 1$
```python
DistIndex_to_drop = dfsample[dfsample['trip_distance'] < 0.06].index
dfsample.drop(DistIndex_to_drop, inplace=True)

FareIndex_to_drop = dfsample[dfsample['fare_amount']<1].index
dfsample.drop(FareIndex_to_drop, inplace=True)
```
