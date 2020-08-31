* [1_Weather Data](#1_Weather-Data)
* [2_Taxis Data](#2_Taxis-Data)
    * [2_1_Preliminary Works](#2_1_Preliminary-Works)
    * [2_2_Prepare a sample file](#2_2_Prepare-a-sample-file)
    * [2_3_Study, Clean and Transform data](#2_3_Study-Clean-and-Transform-data)
    * [2_4_Adjust the code to work with Big Data](#Adjust-the-code-to-work-with-Big-Data)

# 1_Weather Data
This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Weather_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Weather_Clean_Transform.ipynb).

In this notebook I study, clean and transform the weather dataset ``./data/NOAA_CentralPark_Weather.csv`` downloaded from [NOAA](https://www.ncdc.noaa.gov/cdo-web/datasets#LCD) (National Centers for Environmental Information).

It contains 124 fields, including hourly precipitation values from 2017, 2018 and 2019, which is what I am interested in.

### Main actions and insights:
**1.** The dataset was generally quite clean and had **36035 records**.
**2.** I only explored these two columns: ``DATE`` and ``HourlyPrecipitation``.
```python
dfw = pd.read_csv('../data/NOAA_CentralPark_Weather.csv',
                  low_memory=False,
                  sep=',')
dfw = dfw[['DATE','HourlyPrecipitation']]
```
**3.** The field of interest (``HourlyPrecipiation``) had **5936 NaNs** (16% of total rows). I **replaced this NaNs with ``0``**.
```python
dfw['HourlyPrecipitation'].fillna('0.00', inplace=True)
```
**4.** 2103 rows (6%) of ``HourlyPrecipiation`` were marked as ``T``, which stands for "*trace* amounts of precipitation". A *trace* is such a tiny precipitation that I also **replaced this values with ``0``**.
```python
dfw.loc[(dfw.HourlyPrecipitation == 'T'), 'HourlyPrecipitation'] = '0.00'
```
**5.** I also found some trailing ``'s`` in a few ``HourlyPrecipiation`` records. This was throwing an error when trying to convert the data type to numeric, so I **stripped these trailing ``'s`` out** before casting to numeric.
```python
dfw['HourlyPrecipitation'] = dfw['HourlyPrecipitation'].str.replace('s', '')
```
**6.** I **converted ``DATE`` into periods of one hour** so they match how the taxis data would be structured.
```python
dfw['DATE'] = pd.to_datetime(dfw['DATE'])
dfw['HourlyPrecipitation'] = pd.to_numeric(dfw['HourlyPrecipitation'])

dfw.set_index('DATE', inplace=True)
dfw = dfw.to_period("H")
dfw = dfw.resample('H').sum()
dfw.reset_index(level=0, inplace=True)
```
**7.** I **renamed the columns to ``date`` and ``precipitation``**.
```python
dfw = dfw.rename(columns={'DATE':'datetime','HourlyPrecipitation':'precipitation'})
```
**8.** Finally I **exported the table to ``../data/Data_Weather_Cleaned.csv``**.
```python
dfw.to_csv('../data/Data_Weather_Cleaned.csv', index = False, header=True)
```

# 2_Taxis Data
This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Taxis_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Taxis_Clean_Transform.ipynb).

## 2_1_Preliminary Works
**1.** I used ``bash`` to check the file size. It was to big (7,63 GB), so I compressed it to ``bz2`` (797 MB). Due to its size, I also used ``bash`` to count lines (84.399.020) and explore the first lines to check separator and header.
    * Count lines. Result 84.399.020 lines.
```bash
!bzip2 2017_Yellow_Taxi_Trip_Data.csv
!bzcat -c ./2019_Yellow_Taxi_Trip_Data.csv.bz2 | wc -l
!bzcat ./2019_Yellow_Taxi_Trip_Data.csv.bz2 | head -n 5
```

## 2_2_Prepare a sample file
**2.** In order to explore, clean and transform such a big dataset I took a 10.000 lines sample.
```python
year = 2017
dfsample = pd.read_csv('../data/'+str(year)+'_Yellow_Taxi_Trip_Data.csv.bz2', sep=',',
                       nrows=9999)
dfsample = dfsample.rename(columns={'PULocationID':'LocationID'})
```

## 2_3_Study, Clean and Transform data
**3.** I found trips with 0 ``trip_distance`` (6%). I also found negative ``fare_amount`` values (0.9%). I consider these measurement errors so:
    * I removed all trips with trip_distance < 0.06 (100 meters).
    * I removed records with ``fare_amount`` values > 1$
```python
DistIndex_to_drop = dfsample[dfsample['trip_distance'] < 0.06].index
dfsample.drop(DistIndex_to_drop, inplace=True)

FareIndex_to_drop = dfsample[dfsample['fare_amount']<1].index
dfsample.drop(FareIndex_to_drop, inplace=True)
```
**4.** Drop unwanted years (I found some).
```python
dfsample.drop(dfsample[dfsample['datetime'] < pd.Timestamp(dt(year,1,1))].index, inplace=True)
dfsample.drop(dfsample[dfsample['datetime'] >= pd.Timestamp(dt(year+1,1,1))].index, inplace=True)
```
**5.** Create a Data Frame with Manhattan boroughs and LocationIDs to filter just Manhattan records.
```python
dfzones = pd.read_csv('../data/NY_taxi_zones.csv', sep=',',
                      usecols=['LocationID', 'borough'])
dfManZon = dfzones[dfzones['borough']=='Manhattan']\
            .sort_values(by='LocationID')\
            .drop_duplicates('LocationID').reset_index(drop=True)

dfManZon_array = dfManZon.iloc[:,0].values

dfsample = dfsample.loc[dfsample['LocationID'].isin(dfManZon_array)]
```
**6.** Group by hour and LocationID.
```python
    # set time period index
dfsample.set_index('datetime', inplace=True) # Set timestamp as index
dfsample = dfsample.to_period("H") # convert DATE to 1 hour PERIODS
    # Sort by datetime and by Location
dfsample.sort_values(['datetime', 'LocationID'], inplace=True)
    # Create new column to count Number of Pickups per LocationID
dfsample['pickups'] =1
    # Groupby Datetime and Location to get Pickups sum()
dfsample=dfsample.groupby(['datetime', 'LocationID'])['pickups'].sum().reset_index()
    # Convert Period[H] to datetime64
dfsample['datetime'] = dfsample['datetime'].dt.to_timestamp()
```
**7.** Break down ``datetime`` into other useful features: ``year``, ``month``, ``day``, ``hour``, ``week``, ``dayofweek``, ``isweekend``, ``isholiday``.
```python
from pandas.tseries.holiday import USFederalHolidayCalendar as calendar

# 8. Create new variables from datetime
dfsample['year'] = dfsample['datetime'].dt.year
dfsample['month'] = dfsample['datetime'].dt.month
dfsample['day'] = dfsample['datetime'].dt.day
dfsample['hour'] = dfsample['datetime'].dt.hour
dfsample['week'] = dfsample['datetime'].dt.week
dfsample['dayofweek'] = dfsample['datetime'].dt.dayofweek
    # 8.1 create variable 'isweekend'
mask = (dfsample['dayofweek'] == 5) | (dfsample['dayofweek'] == 6)
dfsample['isweekend'] = np.where(mask, 1, 0)
#dfsample.sample(50)

    # 8.2 Create date time index calendar
drange = pd.date_range(start=str(year)+'-01-01', end=str(year)+'-12-31')
cal = calendar()
holidays = cal.holidays(start=drange.min(), end=drange.max())
    # 8.3 create new columns 'date' and 'isholiday'
dfsample['date'] = pd.to_datetime(dfsample['datetime'].dt.date)
dfsample['isholiday'] = dfsample['datetime'].isin(holidays).astype(int)
    # 8.4 drop column 'date'
dfsample.drop(['date'], axis=1, inplace=True)
```
This is how the data looks like now:<br>
![data frame taxis image](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Taxis_Clean_Transform_FinalDataFrame.png)

## 2_4_Adjust the code to work with Big Data
The Big Data approach is to run the code by file chunks and append the results at the end. I have to test this approach in smaller chunks, taken from the sample of 10000 rows.