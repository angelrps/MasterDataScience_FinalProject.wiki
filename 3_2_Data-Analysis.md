Once the data is cleaned and I have extracted the necessary features, I proceed to do visual analysis to get insights.

* [1_Preliminaries](#1_Preliminaries)


# 1_Preliminaries
**Get cleaned data**
```python
year=2019
df = pd.read_csv('../data/Data_Cleaned_'+str(year)+'_To_Model.csv', sep=',',
                       parse_dates=['datetime'])
df = df.rename(columns={'NoOfPickups':'pickups'})
df.head()
```
![import data](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ImportData.PNG)

**Get Zone Name and attach to data**
```python
# 1. Import Location and Borough columns form NY TAXI ZONES dataset
dfzones = pd.read_csv('../data/NY_taxi_zones.csv', sep=',',
                      usecols=['LocationID', 'borough', 'zone'])

# 2. Filter Manhattan zones
dfzones = dfzones[dfzones['borough']=='Manhattan']\
                .drop(['borough'], axis=1)\
                .sort_values(by='LocationID')\
                .drop_duplicates('LocationID').reset_index(drop=True)
dfzones.head()
´´´
![zone name](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ZoneName.PNG)

```python
df2 = df.merge(dfzones, left_on='LocationID', right_on='LocationID')
df2.head()
```
![attached data](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ZoneNameAttach.PNG)