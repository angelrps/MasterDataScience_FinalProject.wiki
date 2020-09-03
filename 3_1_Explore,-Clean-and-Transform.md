* [1_Weather Data](#1_Weather-Data)
* [2_Taxis Data](#2_Taxis-Data)
    * [2_1_Preliminary Works](#2_1_Preliminary-Works)
    * [2_2_Prepare a sample file](#2_2_Prepare-a-sample-file)
    * [2_3_Study, Clean and Transform data](#2_3_Study-Clean-and-Transform-data)
    * [2_4_Adjust the code to work with Big Data](#2_4_Adjust-the-code-to-work-with-Big-Data)
        * [2_4_1_Define functions](#2_4_1_Define-functions)
        * [2_4_2_Test functions and sanity check](#2_4_2_Test-functions-and-sanity-check)
    * [2_5_Run the program with Big Data](#2_5_Run-the-program-with-Big-Data)
* [3_Merge Taxis and Weather Data](#3_Merge-Taxis-and-Weather-Data)
    * [3_1_Fill missing LocationIDs in the Taxis dataset](#3_1_Fill-missing-LocationIDs-in-the-Taxis-dataset)
    * [3_2_Join Taxis and Weather datasets](#3_2_Join-Taxis-and-Weather-datasets)
    * [3_3_Manage NaNs](#3_3_Manage-NaNs)
    * [3_4_Everything put together](#3_4_Everything-put-together)
        * [3_4_1_Define functions](#3_4_1_Define-functions)
        * [3_4_2_Run all and export to CSV](#3_4_2_Run-all-and-export-to-CSV)

# 1_Weather Data
***This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Weather_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Weather_Clean_Transform.ipynb).***

In this notebook I study, clean and transform the weather dataset ``./data/NOAA_CentralPark_Weather.csv`` downloaded from [NOAA](https://www.ncdc.noaa.gov/cdo-web/datasets#LCD) (National Centers for Environmental Information).

It contains 124 fields, including hourly precipitation values from 2017, 2018 and 2019, which is what I am interested in.

### Main actions and insights:
**1.** The dataset was generally quite clean and had **36035 records**.<br>
**2.** I only explored these two columns: ``DATE`` and ``HourlyPrecipitation``.
```python
dfw = pd.read_csv('../data/NOAA_CentralPark_Weather.csv',
                  low_memory=False,
                  sep=',')
dfw = dfw[['DATE','HourlyPrecipitation']]
```
**3.** The field of interest (``HourlyPrecipiation``) had **5936 NaNs** (16% of total rows). I **replaced these NaNs with ``0``**.
```python
dfw['HourlyPrecipitation'].fillna('0.00', inplace=True)
```
**4.** 2103 rows (6%) of ``HourlyPrecipiation`` were marked as ``T``, which stands for "*trace* amounts of precipitation". A *trace* is such a tiny precipitation that I also **replaced these values with ``0``**.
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
***This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Taxis_Clean_Transform.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Taxis_Clean_Transform.ipynb).***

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

### 2_4_1_Define functions
- ``get_manhattan_zones()``: returns array with Manhattan zones LocationIDs.
- ``clean_data()``: returns clean DataFrame according to the studies above.
- ``add_date_features()``: adds additional features to the clean DataFrame.
- ``process_data_sample()``: process data sample in chunks making use of the previous functions.
```python
# FUNCTION TO GET MANHATTAN ZONES
def get_manhattan_zones():
    # 1. Import Location and Borough columns from NY TAXI ZONES dataset
    dfzones = pd.read_csv('../data/NY_taxi_zones.csv', sep=',',
                      usecols=['LocationID', 'borough'])

    # 2. Filter Manhattan zones
        # Drop Borough column
        # Sort values
        # Drop duplicates
                    #.drop(['borough'], axis=1)\
    dfManZon = dfzones[dfzones['borough']=='Manhattan']\
                .sort_values(by='LocationID')\
                .drop_duplicates('LocationID').reset_index(drop=True)

    dfManZon_array = dfManZon.iloc[:,0].values
    return dfManZon_array

# FUNCTION TO CLEAN DATASET
def clean_data(dfinput, yearinput, manhattan_zones_array):
    
    dfinput = dfinput.rename(columns={'PULocationID':'LocationID'})
    dfinput.dropna(inplace=True)
    DistIndex_to_drop = dfinput[dfinput['trip_distance'] < 0.06].index
    dfinput.drop(DistIndex_to_drop, inplace=True)

    FareIndex_to_drop = dfinput[dfinput['fare_amount']<1].index
    dfinput.drop(FareIndex_to_drop, inplace=True)
    
    dfinput = dfinput.loc[dfinput['LocationID'].isin(manhattan_zones_array)]

    dfinput = dfinput[['datetime','LocationID']].copy()

    dfinput.drop(dfinput[dfinput['datetime'] < pd.Timestamp(dt(yearinput,1,1))].index, inplace=True)
    dfinput.drop(dfinput[dfinput['datetime'] >= pd.Timestamp(dt(yearinput+1,1,1))].index, inplace=True)

    dfinput.set_index('datetime', inplace=True) # Set timestamp as index
    dfinput = dfinput.to_period("H") # convert DATE to 1 hour PERIODS
    dfinput.sort_values(['datetime', 'LocationID'], inplace=True)
    dfinput['pickups'] =1
    
    dfinput=dfinput.groupby(['datetime', 'LocationID'])['pickups'].sum().reset_index()
    dfinput['datetime'] = dfinput['datetime'].dt.to_timestamp()
    
    return dfinput

# FUNCTION TO ADD DATE FEATURES TO DATASET
def add_date_features(dfinput, yearinput):
    
    dfinput['year'] = dfinput['datetime'].dt.year
    dfinput['month'] = dfinput['datetime'].dt.month
    dfinput['day'] = dfinput['datetime'].dt.day
    dfinput['hour'] = dfinput['datetime'].dt.hour
    dfinput['week'] = dfinput['datetime'].dt.week
    dfinput['dayofweek'] = dfinput['datetime'].dt.dayofweek

    mask = (dfinput['dayofweek'] == 5) | (dfinput['dayofweek'] == 6)
    dfinput['isweekend'] = np.where(mask, 1, 0)

    drange = pd.date_range(start=str(yearinput)+'-01-01', end=str(yearinput)+'-12-31')
    cal = calendar()
    holidays = cal.holidays(start=drange.min(), end=drange.max())
        # 6.3 create new columns 'date' and 'isholiday'
    dfinput['date'] = pd.to_datetime(dfinput['datetime'].dt.date)
    dfinput['isholiday'] = dfinput['datetime'].isin(holidays).astype(int)
    
    dfinput.drop(['date'], axis=1, inplace=True)
    
    return dfinput

# FUNTION TO PROCESS DATA SAMPLE IN CHUNKS AND SAVE A CSV
def process_data_sample(yearIN, manhattan_zones_array):
    
    # 1. Get iterator with 3000 chunksize
    dfsi = pd.read_csv('../data/'+str(yearIN)+'_Yellow_Taxi_Trip_Data.csv.bz2', sep=',',
                       usecols=['tpep_pickup_datetime','PULocationID','trip_distance','fare_amount'],
                       nrows=9999,
                       chunksize=3000,
                       parse_dates={'datetime':['tpep_pickup_datetime']})
    
    # 2. Declare empty DataFrame to store results of each chunk
    all_chunks=pd.DataFrame()

    # 3. Iterate through chunks and append results
    for i, dfs in enumerate(dfsi):
        print(i, len(dfs))

        # clean dataset
        result = clean_data(dfs, yearIN, manhattan_zones_array)

        all_chunks=all_chunks.append(result)

    # The chunks may be just part of a single day so I need to sort and groupby again
    result_all = all_chunks.sort_values(['datetime', 'LocationID']). \
                                        groupby(['datetime', 'LocationID'])['pickups'].sum().reset_index()
    # add date features to dataset
    add_date_features(result_all, yearIN)
    
    # save csv
    result_all.to_csv('../data/Data_Taxis_'+str(yearIN)+'_Cleaned_TEST.csv', index = False, header=True)
    return result_all
```
### 2_4_2_Test functions and sanity check
I run the functions and see the result:
```python
year = 2019
dfManZon_array = get_manhattan_zones()
dfsample_test = process_data_sample(2019,dfManZon_array)
dfsample_test.head()
```
I verify that ``dfsample`` and ``dfsample_test`` are the same, checking the following:
- Shape.
- Head and Tail.
- Comparing the same random row from both DataFrames, they should be the same.

## 2_5_Run the program with Big Data
In order to process the whole dataset I just remove the line ``nrows=9999`` from ``read_csv()`` within the function

```python
def process_data(yearIN, manhattan_zones_array):
```
The resulting output file is ``Data_Taxis_2019_Cleaned.csv`` which I will merge with ``Data_Weather_Clean.csv``.


# 3_Merge Taxis and Weather Data
***This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Prepare_For_Models.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Prepare_For_Models.ipynb).***

The purpose of this notebook is to merge ``Data_Taxis_2019_Cleaned.csv`` with ``Data_Weather_Cleaned.csv`` and create a dataset that is ready to be used by machine learning models: ``Data_Cleaned_2019_To_Model.csv``.

## 3_1_Fill missing LocationIDs in the Taxis dataset
It may occur that there were no pickups at all for a specific zone and time period. I will need to fill those missing time slots and LocationIDs with 0.00 so that the model learns that there were no pickups.

In order to do this I need to prepare a Data Frame with LocationIDs and perform a LEFT JOIN with the Taxis dataset.
```python
# 1. Import Location and Borough columns form NY TAXI ZONES dataset
dfzones = pd.read_csv('../data/NY_taxi_zones.csv', sep=',',
                      usecols=['LocationID', 'borough'])

# 2. Filter Manhattan zones
dfzones = dfzones[dfzones['borough']=='Manhattan']\
                .drop(['borough'], axis=1)\
                .sort_values(by='LocationID')\
                .drop_duplicates('LocationID').reset_index(drop=True)

dfzones = pd.concat([dfzones]*8760).reset_index(drop=True)

dfzones.head()
```
![LocationIDs DataFrame](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Prepare_For_Models_LocationIDsDataFrame.PNG)

After many "trial & error" I came to the conclusion that I needed to create a Multi Index based on ``month``, ``day``, ``hour`` and ``LocationID`` in order to perform the JOIN successfully. So I prepared the LocationIDs DataFrame for the Multi Index:
```python
year = 2019
a = pd.period_range(start=str(year)+'-01-01', end=str(year)+'-12-31T23:00', freq='H')
df_index = pd.DataFrame({'datetime':a})

df_index['month'] = df_index['datetime'].dt.month
df_index['day'] = df_index['datetime'].dt.day
df_index['hour'] = df_index['datetime'].dt.hour
df_index = df_index.drop(columns=['datetime'],inplace=False)
df_index = df_index.iloc[np.arange(len(df_index)).repeat(67)].reset_index(drop=True)
df_index['LocationID'] = dfzones['LocationID']

df_index.head()
```
![LocationIDs MultiIndex](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Prepare_For_Models_LocationIDsDataFrame_MultiIndex.PNG)


**Import taxis dataset**
```python
year = 2019
dftax = pd.read_csv('../data/Data_Taxis_'+str(year)+'_Cleaned.csv', sep=',',
                        #dtype = {"PULocationID" : "object"},
                        parse_dates=['datetime'])
```
**Create Multi Index with groupby**
```python
dftax_g = dftax.groupby(['month','day','hour','LocationID']).sum()
df_index_g = df_index.groupby(['month','day','hour','LocationID']).sum()
```

**Perform the JOIN**<br>
This Join will fill the missing LocationIDs within the taxis dataset.
```python
taxis_join = dftax_g.join(df_index_g, how='right').reset_index()
taxis_join.head()
```
![LocationIDs JOIN](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Prepare_For_Models_JOIN.PNG)


## 3_2_Join Taxis and Weather datasets
**Import cleaned Weather dataset**
```python
# Filter one year data
year = 2017

# Import WEATHER DATASET to dataframe.
dfwea = pd.read_csv('../data/Data_Weather_Cleaned.csv', sep=',',
                        parse_dates=['datetime'])

# Filter one year data
dfwea.drop(dfwea[dfwea['datetime'] < pd.Timestamp(date(year,1,1))].index, inplace=True)
dfwea.drop(dfwea[dfwea['datetime'] >= pd.Timestamp(date(year+1,1,1))].index, inplace=True)

dfwea.sample(5)
```
![Weather](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Prepare_For_Models_Weather.PNG)

**Insert ``datetime`` column in Taxis dataset**<br>
I lost this column when creating the multi index so I need to put it back in order to perform the MERGE on ``datetime``.
```python
# I will take the 'datetime' sequence from the Weather data frame
datetime_col = dfwea.copy()
datetime_col.drop(columns=['precipitation'], inplace=True)

# repeat values to have one hour per LocationID (67)
datetime_col = pd.DataFrame(np.repeat(datetime_col.values,67))
# rename column
datetime_col = datetime_col.rename(columns={0:'datetime'})

taxis_final = pd.concat([datetime_col,taxis_join], axis=1)
taxis_final.head()
```
![taxis final](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Prepare_For_Models_TaxisFinal.PNG)

**Merge Taxis and Weather datasets**<br>
```python
df_merge = pd.merge(taxis_final, dfwea, on='datetime')
# taxis dataframe and merged dataframe should have same number of rows

df_merge.head()
```
![taxis merged](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Data_Prepare_For_Models_Merged.PNG)

## 3_3_Manage NaNs
After filling the LocationID gaps, I need to manage the NaNs of the following variables:
- ``pickups``: will be 0.
- ``year``: will be calculated from ``datetime``
- ``week``: will be calculated from ``datetime``
- ``dayofweek``: will be calculated from ``datetime``
- ``isweekend``: will be calculated from ``datetime``
- ``isholiday``: will be calculated again with ``USFederalHolidayCalendar``

```python
df_merge['pickups'].fillna(0, inplace=True)
df_merge['year'] = df_merge['datetime'].dt.year
df_merge['week'] = df_merge['datetime'].dt.week
df_merge['dayofweek'] = df_merge['datetime'].dt.dayofweek
# isweekend
mask = (df_merge['dayofweek'] == 5) | (df_merge['dayofweek'] == 6)
df_merge['isweekend'] = np.where(mask, 1, 0)

# isholiday: Create date time index calendar
from pandas.tseries.holiday import USFederalHolidayCalendar as calendar

drange = pd.date_range(start=str(year)+'-01-01', end=str(year)+'-12-31')
cal = calendar()
holidays = cal.holidays(start=drange.min(), end=drange.max())

# isholiday: create new column 'date'
df_merge['date'] = pd.to_datetime(df_merge['datetime'].dt.date)
df_merge['isholiday'] = df_merge['datetime'].isin(holidays).astype(int)


# isholiday: drop column 'date'
df_merge.drop(columns=['date'], inplace=True)
```

## 3_4_Everything put together
I create 3 functions to perform the steps above in a clean way everytime that I need to re-run the code.

### 3_4_1_Define functions
- ``fill_locationids()``: Fill missing LocationIDs in the Taxis dataset.
- ``join_taxis_and_weather()``: Join Taxis and Weather datasets.
- ``prepare_data_for_models()``: process all the above for a specific year and export to CSV
```python
# FUNCTION TO FILL MISSING LOCATIONIDs IN THE TAXIS DATASET
def fill_locationids(year):
    # Manhattan LocationIDs: Create DataFrame
    dfzones = pd.read_csv('../data/NY_taxi_zones.csv', sep=',',
                          usecols=['LocationID', 'borough'])

    dfzones = dfzones[dfzones['borough']=='Manhattan']\
                    .drop(['borough'], axis=1)\
                    .sort_values(by='LocationID')\
                    .drop_duplicates('LocationID').reset_index(drop=True)

    dfzones = pd.concat([dfzones]*8760).reset_index(drop=True)

    # Manhattan LocationIDs: Prepare columns for Multi Index
    a = pd.period_range(start=str(year)+'-01-01', end=str(year)+'-12-31T23:00', freq='H')
    df_index = pd.DataFrame({'datetime':a})

    df_index['month'] = df_index['datetime'].dt.month
    df_index['day'] = df_index['datetime'].dt.day
    df_index['hour'] = df_index['datetime'].dt.hour
    df_index = df_index.drop(columns=['datetime'],inplace=False)
    df_index = df_index.iloc[np.arange(len(df_index)).repeat(67)].reset_index(drop=True)
    df_index['LocationID'] = dfzones['LocationID']

    # Taxis: Import cleaned Dataset
    dftax = pd.read_csv('../data/Data_Taxis_'+str(year)+'_Cleaned.csv', sep=',',
                            #dtype = {"PULocationID" : "object"},
                            parse_dates=['datetime'])

    # Create Multi Index with groupby
    dftax_g = dftax.groupby(['month','day','hour','LocationID']).sum()
    df_index_g = df_index.groupby(['month','day','hour','LocationID']).sum()

    # Perform the JOIN
    taxis_join = dftax_g.join(df_index_g, how='right').reset_index()
    return taxis_join

# FUNCTION TO JOIN TAXIS AND WEATHER DATASETS
def join_taxis_and_weather(year, taxis_join):
    # Import WEATHER DATASET to dataframe.
    dfwea = pd.read_csv('../data/Data_Weather_Cleaned.csv', sep=',',
                            parse_dates=['datetime'])

    # Filter one year data
    dfwea.drop(dfwea[dfwea['datetime'] < pd.Timestamp(date(year,1,1))].index, inplace=True)
    dfwea.drop(dfwea[dfwea['datetime'] >= pd.Timestamp(date(year+1,1,1))].index, inplace=True)

    # I will take the 'datetime' sequence from the Weather data frame
    datetime_col = dfwea.copy()
    datetime_col.drop(columns=['precipitation'], inplace=True)

    # repeat values to have one hour per LocationID (67)
    datetime_col = pd.DataFrame(np.repeat(datetime_col.values,67))
    # rename column
    datetime_col = datetime_col.rename(columns={0:'datetime'})

    taxis_final = pd.concat([datetime_col,taxis_join], axis=1)

    df_merge = pd.merge(taxis_final, dfwea, on='datetime')

    # Manage NaNs
    df_merge['pickups'].fillna(0, inplace=True)
    df_merge['year'] = df_merge['datetime'].dt.year
    df_merge['week'] = df_merge['datetime'].dt.week
    df_merge['dayofweek'] = df_merge['datetime'].dt.dayofweek
    # isweekend
    mask = (df_merge['dayofweek'] == 5) | (df_merge['dayofweek'] == 6)
    df_merge['isweekend'] = np.where(mask, 1, 0)

    # isholiday: Create date time index calendar
    drange = pd.date_range(start=str(year)+'-01-01', end=str(year)+'-12-31')
    cal = calendar()
    holidays = cal.holidays(start=drange.min(), end=drange.max())

    # isholiday: create new column 'date'
    df_merge['date'] = pd.to_datetime(df_merge['datetime'].dt.date)
    df_merge['isholiday'] = df_merge['datetime'].isin(holidays).astype(int)


    # isholiday: drop column 'date'
    df_merge.drop(columns=['date'], inplace=True)
    return df_merge

# FUNCTION TO PROCESS ALL THE ABOVE FOR A SPECIFIC YEAR AND EXPORT TO CSV
def prepare_data_for_models(year):
    filename = 'Data_Cleaned_'+str(year)+'_To_Model.csv'
    print('PROCESSING '+ filename + '...')
    df_fill_locationids = fill_locationids(year)
    df_merged = join_taxis_and_weather(year, df_fill_locationids)
    df_merged.to_csv('../data/'+filename, index = False, header=True)
    print(filename + ' has been SAVED!')
```

### 3_4_2_Run all and export to CSV
```python
import pandas as pd
import numpy as np
import random
from datetime import datetime as dt
from datetime import date
import matplotlib.pyplot as plt
pd.options.display.max_columns = None
pd.options.display.max_rows = None
from pandas.tseries.holiday import USFederalHolidayCalendar as calendar

prepare_data_for_models(2019)
```
```
[OUT]
PROCESSING Data_Cleaned_2019_To_Model.csv...
Data_Cleaned_2019_To_Model.csv has been SAVED!
```
The output would be the file ``Data_Cleaned_2019_To_Model.csv`` that is ready to be used by machine learning models.