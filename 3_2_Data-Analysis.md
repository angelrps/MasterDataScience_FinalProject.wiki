Once the data is cleaned and I have extracted the necessary features, I proceed to do visual analysis to get insights.

* [1_Preliminaries](#1_Preliminaries)
* [2_Histogram Comparison Pickups per Zone](#2_Histogram-Comparison-Pickups-per-Zone)
* [3_Map, pickups by zone](#3_Map,-pickups-by-zone)
* [4_Linear Chart: Pickups evolution over time](#4_Linear-Chart,-Pickups-evolution-over-time)
* [5_Scatter Plot, Relation between Precipitation and Pickups](#5_Scatter-Plot,-Relation-between-Precipitation-and-Pickups)
* [6_Pairwise Relationships](#6_Pairwise-Relationships)
* [7_Pickups in Rainy Day vs Not Rainy Days](#7_Pickups-in-Rainy-Day-vs-Not-Rainy-Days)
* [8_Some conclusions](#8_Some-conclusions)


# 1_Preliminaries
**Import libraries**
```python
import pandas as pd
import numpy as np
from datetime import datetime as dt
import matplotlib.pyplot as plt
plt.style.use("seaborn")
plt.rcParams["figure.figsize"] = (15, 5)
import seaborn as sns

pd.options.display.max_columns = None
pd.options.display.max_rows = None
import altair as alt
```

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
```

![zone name](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ZoneName.PNG)

```python
df2 = df.merge(dfzones, left_on='LocationID', right_on='LocationID')
df2.head()
```

![attached data](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ZoneNameAttach.PNG)

# 2_Histogram Comparison Pickups per Zone
```python
df_grouped = df2[['zone', 'pickups']]
df_grouped = df_grouped.groupby('zone').mean().sort_values('pickups', ascending=False).reset_index()

pickups_by_zone = alt.Chart(df_grouped).mark_bar().encode(
    x=alt.X('zone',
            sort=alt.Sort(field='pickups',
                         order='descending')
    ),
    y='pickups',
    tooltip='zone'
).properties(
    width=800
)
pickups_by_zone
```